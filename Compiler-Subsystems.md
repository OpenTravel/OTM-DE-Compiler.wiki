The following sections describe the various functional subsystems of the OTM compiler.  For more information, readers can refer to the inline documentation in the compiler’s source code.

![Figure 3: OTM Compiler Subsystems & Dependencies](https://github.com/OpenTravel/OTM-DE-Docs/blob/master/wiki-images/otm-de-compiler/dg-figure3.png)

### Inversion of Control (IoC) Subsystem
The Inversion of Control (IoC) subsystem provides an abstraction layer between the major component interfaces of the OTM compiler and the implementations of those interfaces.  This subsystem includes a number of Spring application context files where each component implementation is registered for use with the factory classes provided in a number of other compiler subsystems.

In addition to simply providing a Spring application context framework, the IoC subsystem provides the fundamental framework for extending the OTM compiler.  Under this scheme, externally packaged code can specify additional application context entries that either enhance or override the entries provided by the generic open-source implementation of the OTM compiler.  Chapter 6 of this document provides additional information on the various ways of extending the OTM compiler.

### Transformation Subsystem
Since the OTM compiler is essentially a transformation engine, the transformation subsystem can be thought of as its heart.  ObjectTransformer classes are registered in the IoC application context file(s) and instantiated by the TransformerFactory.  During processing of an object graph, transformers can access a shared information set in the form of an ObjectTransformerContext.

![Figure 4: Object Transformer Class Design](https://github.com/OpenTravel/OTM-DE-Docs/blob/master/wiki-images/otm-de-compiler/dg-figure4.png)

In addition to any transformation-specific data that is required, the context provides access to the factory instance that originally created the object transformer.  This allows transformers to delegate the processing of sub-objects to other transformers, thus defining a recursive transformation hierarchy.

### Event Subsystem
In addition to its purpose of providing code generation support for OTM models, the OTM compiler also provides a number of synchronization utilities used to maintain, manipulate, and protect the integrity of an OTM model within an editor application.  In order to more efficiently support these mechanisms, all OTM meta-model components (see chapter 3.1) emit events when any aspect of that component has been modified.  Listeners for these events can be registered with the TLModel instance that owns the components being modified.

### Visitor Subsystem
In numerous places throughout the OTM compiler it is necessary to traverse and process all or part of the OTM model’s object graph.  For this reason, the visitor subsystem provides two principle methods for navigating the model, as well as a generic Visitor interface that defines callback methods that are invoked when the various OTM elements are encountered.

![Figure 5: Navigation & Visitor Class Design](https://github.com/OpenTravel/OTM-DE-Docs/blob/master/wiki-images/otm-de-compiler/dg-figure5.png)

The two principle methods of supported navigation styles are:
* **Model Navigation** – The elements of the OTM model are traversed in a top-down fashion starting with the top-level TLModel instance, and iterating through each member library (with the exception of the built-ins) and its members.
* **Dependency Navigation** – All member elements of a single TLLibrary are navigated.  Each time a reference to another OTM entity is encountered (e.g. the simple type assigned to an attribute or an OTM business object extension) that dependency is recursively navigated.  The navigator maintains a collection of all visited items to ensure that no single element is traversed more than once.

### Validation Subsystem
The validation subsystem provides a mechanism for ensuring that a TLModel instance conforms to the business rule specifications that are required for all valid OTM models.  Like the transformation subsystem, implementations of the generic Validator class are registered with the application context of the IoC subsystem and access via a ValidatorFactory.  Validators also have access to a ValidationContext that provides access to shared data as well as the ValidationFactory that created the instance.  This allows validation processing to be handled recursively, with each validator focused on checking conformance of a particular OTM model component.

![Figure 6: Validation Subsystem Class Design](https://github.com/OpenTravel/OTM-DE-Docs/blob/master/wiki-images/otm-de-compiler/dg-figure6.png)

In addition to the Validators themselves, the validator subsystem provides a ValidationFindings class for reporting errors and warnings.  This simple component maintains a complete list of all errors and warnings that have been detected during validation.  This allows the OTM compiler to report a comprehensive list of all findings, rather than simply abandoning the validation checks when the first error is detected.
As a convenience, this subsystem also provides a ValidationBuilder that simplifies the process of constructing individual ValidationFinding instances.  It also provides a large number of common validation checks that can be leveraged by Validator implementations that inspect the details of OTM model components.

###Loader Subsystem
The loader subsystem is responsible for loading the contents of one or more OTM data files into memory as an OTM meta-model instance.  Libraries can be loaded into a new TLModel instance or appended to the contents of an existing model.  The loading process consists of the following steps:

1. **JAXB Content Loading** - Load the contents of a single OTM library or legacy XML schema into memory as a collection of JAXB objects.  If an OTM project (.otp) file is specified, each of the project’s libraries (and/or legacy schemas) is loaded during this step.  In some cases, libraries may need to be downloaded from a remote OTM repository prior to loading the file contents into memory.
1. **Resolution of Imports and Includes** – For each OTM library and legacy XML schema that was loaded during the previous step, the import and include declarations are examined.  Any dependent libraries that are identified are also loaded.  This cycle continues until all dependencies have been identified.
1. **Transformation to OTM Meta-Model Components** – Once the contents of all OTM libraries and/or XML schemas have been loaded into memory, they are transformed into their corresponding OTM meta-model components.
1. **Resolution of OTM Component References** – After the transformation of the OTM meta-model, all named references to other OTM entities are resolved.  For example, an attribute whose type is specified as ‘xsd:string’ is updated to include an actual Java object reference to the built-in library member whose qualified name is ‘xsd:string’.
1. **Validation** – After all other loading tasks have been completed, the final model is validated so that the loader can report any errors and warnings that exist within the newly-loaded model.

There are two principle loader components that are responsible for performing the steps described above:
* **Model Loader** – The model loader is responsible for orchestrating the steps of the loading process as described above.
* **Module Loaders** – The ModuleLoader interface defines the set of methods required to load a specific type of library into the OTM model.  Module loader implementations have been developed for the various versions of supported OTM file formats, as well as legacy XML schemas and built-in libraries.

### Saver Subsystem
The saver subsystem is similar to that of the loader except that OTM models are transformed back into the raw file contents and saved to the local file system.  Unlike the loader subsystem, however, support for built-in libraries and legacy XML schemas is not required since those OTM components are considered to be read-only.
The steps of the library saving process are as follows:

1. **Validation** – Prior to saving, the OTM library is validated.  Unlike the loader validation, however, save validations are much less comprehensive and are primarily concerned with protecting the integrity of the data that will be saved.  Consequently, it is possible to save libraries that contain errors and warnings that will be reported during subsequent loads.
1. **Backup Previous File** – If a copy of the OTM library to be saved already exists on the local file system, that original file is renamed to serve as a backup file in case of a failure during the save process.
1. **Transform OTM Meta-Model to JAXB** – During this step, the contents of the OTM meta-model are transformed to the JAXB objects that will be used to marshal the information into the required file format.
1. **Save OTM File Contents** – The contents of the JAXB objects created during the previous steps are marshalled to the specified output file on the local file system.
1. **Cleanup** – If an error occurs during either of the two previous steps, the target output file is deleted and the backup file (assuming one was created during step #2) is renamed to its original filename.  If the save operation was successful, the backup file may be deleted (this is an optional configuration setting for the saver).
