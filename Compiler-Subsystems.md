The following sections describe the various functional subsystems of the OTM compiler.  For more information, readers can refer to the inline documentation in the compiler’s source code.

![Figure 3: OTM Compiler Subsystems & Dependencies](https://github.com/OpenTravel/OTM-DE-Docs/blob/master/wiki-images/otm-de-compiler/dg-figure3.png)

* [Inversion of Control \(IoC\) Subsystem](Compiler-Subsystems#inversion-of-control-ioc-subsystem)
* [Transformation Subsystem](Compiler-Subsystems#transformation-subsystem)
* [Event Subsystem](Compiler-Subsystems#event-subsystem)
* [Visitor Subsystem](Compiler-Subsystems#visitor-subsystem)
* [Validation Subsystem](Compiler-Subsystems#validation-subsystem)
* [Loader Subsystem](Compiler-Subsystems#loader-subsystem)
* [Saver Subsystem](Compiler-Subsystems#saver-subsystem)
* [Repository Subsystem](Compiler-Subsystems#repository-subsystem)
* [Integrity-Checker \(IC\) Subsystem](Compiler-Subsystems#integrity-checker-ic-subsystem)
* [Code Generation Subsystem](Compiler-Subsystems#code-generation-subsystem)
* [Task Subsystem](Compiler-Subsystems#task-subsystem)
* [Version Subsystem](Compiler-Subsystems#version-subsystem)

### Inversion of Control (IoC) Subsystem
The Inversion of Control (IoC) subsystem provides an abstraction layer between the major component interfaces of the OTM compiler and the implementations of those interfaces.  This subsystem includes a number of Spring application context files where each component implementation is registered for use with the factory classes provided in a number of other compiler subsystems.

In addition to simply providing a Spring application context framework, the IoC subsystem provides the fundamental framework for extending the OTM compiler.  Under this scheme, externally packaged code can specify additional application context entries that either enhance or override the entries provided by the generic open-source implementation of the OTM compiler.  Chapter 6 of this document provides additional information on the various ways of extending the OTM compiler.

*[Back To Top](#)*

### Transformation Subsystem
Since the OTM compiler is essentially a transformation engine, the transformation subsystem can be thought of as its heart.  `ObjectTransformer` classes are registered in the IoC application context file(s) and instantiated by the `TransformerFactory`.  During processing of an object graph, transformers can access a shared information set in the form of an `ObjectTransformerContext`.

![Figure 4: Object Transformer Class Design](https://github.com/OpenTravel/OTM-DE-Docs/blob/master/wiki-images/otm-de-compiler/dg-figure4.png)

In addition to any transformation-specific data that is required, the context provides access to the factory instance that originally created the object transformer.  This allows transformers to delegate the processing of sub-objects to other transformers, thus defining a recursive transformation hierarchy.

*[Back To Top](#)*

### Event Subsystem
In addition to its purpose of providing code generation support for OTM models, the OTM compiler also provides a number of synchronization utilities used to maintain, manipulate, and protect the integrity of an OTM model within an editor application.  In order to more efficiently support these mechanisms, all OTM meta-model components (see chapter 3.1) emit events when any aspect of that component has been modified.  Listeners for these events can be registered with the `TLModel` instance that owns the components being modified.

*[Back To Top](#)*

### Visitor Subsystem
In numerous places throughout the OTM compiler it is necessary to traverse and process all or part of the OTM model’s object graph.  For this reason, the visitor subsystem provides two principle methods for navigating the model, as well as a generic Visitor interface that defines callback methods that are invoked when the various OTM elements are encountered.

![Figure 5: Navigation & Visitor Class Design](https://github.com/OpenTravel/OTM-DE-Docs/blob/master/wiki-images/otm-de-compiler/dg-figure5.png)

The two principle methods of supported navigation styles are:
* **Model Navigation** – The elements of the OTM model are traversed in a top-down fashion starting with the top-level `TLModel` instance, and iterating through each member library (with the exception of the built-ins) and its members.
* **Dependency Navigation** – All member elements of a single `TLLibrary` are navigated.  Each time a reference to another OTM entity is encountered (e.g. the simple type assigned to an attribute or an OTM business object extension) that dependency is recursively navigated.  The navigator maintains a collection of all visited items to ensure that no single element is traversed more than once.

*[Back To Top](#)*

### Validation Subsystem
The validation subsystem provides a mechanism for ensuring that a `TLModel` instance conforms to the business rule specifications that are required for all valid OTM models.  Like the transformation subsystem, implementations of the generic `Validator` class are registered with the application context of the IoC subsystem and access via a `ValidatorFactory`.  `Validators` also have access to a ValidationContext that provides access to shared data as well as the `ValidationFactory` that created the instance.  This allows validation processing to be handled recursively, with each validator focused on checking conformance of a particular OTM model component.

![Figure 6: Validation Subsystem Class Design](https://github.com/OpenTravel/OTM-DE-Docs/blob/master/wiki-images/otm-de-compiler/dg-figure6.png)

In addition to the `Validators` themselves, the validator subsystem provides a `ValidationFindings` class for reporting errors and warnings.  This simple component maintains a complete list of all errors and warnings that have been detected during validation.  This allows the OTM compiler to report a comprehensive list of all findings, rather than simply abandoning the validation checks when the first error is detected.
As a convenience, this subsystem also provides a `ValidationBuilder` that simplifies the process of constructing individual `ValidationFinding` instances.  It also provides a large number of common validation checks that can be leveraged by `Validator` implementations that inspect the details of OTM model components.

*[Back To Top](#)*

###Loader Subsystem
The loader subsystem is responsible for loading the contents of one or more OTM data files into memory as an OTM meta-model instance.  Libraries can be loaded into a new `TLModel` instance or appended to the contents of an existing model.  The loading process consists of the following steps:

1. **JAXB Content Loading** - Load the contents of a single OTM library or legacy XML schema into memory as a collection of JAXB objects.  If an OTM project (.otp) file is specified, each of the project’s libraries (and/or legacy schemas) is loaded during this step.  In some cases, libraries may need to be downloaded from a remote OTM repository prior to loading the file contents into memory.
1. **Resolution of Imports and Includes** – For each OTM library and legacy XML schema that was loaded during the previous step, the import and include declarations are examined.  Any dependent libraries that are identified are also loaded.  This cycle continues until all dependencies have been identified.
1. **Transformation to OTM Meta-Model Components** – Once the contents of all OTM libraries and/or XML schemas have been loaded into memory, they are transformed into their corresponding OTM meta-model components.
1. **Resolution of OTM Component References** – After the transformation of the OTM meta-model, all named references to other OTM entities are resolved.  For example, an attribute whose type is specified as `xsd:string` is updated to include an actual Java object reference to the built-in library member whose qualified name is `xsd:string`.
1. **Validation** – After all other loading tasks have been completed, the final model is validated so that the loader can report any errors and warnings that exist within the newly-loaded model.

There are two principle loader components that are responsible for performing the steps described above:
* **Model Loader** – The model loader is responsible for orchestrating the steps of the loading process as described above.
* **Module Loaders** – The `ModuleLoader` interface defines the set of methods required to load a specific type of library into the OTM model.  Module loader implementations have been developed for the various versions of supported OTM file formats, as well as legacy XML schemas and built-in libraries.

*[Back To Top](#)*

### Saver Subsystem
The saver subsystem is similar to that of the loader except that OTM models are transformed back into the raw file contents and saved to the local file system.  Unlike the loader subsystem, however, support for built-in libraries and legacy XML schemas is not required since those OTM components are considered to be read-only.
The steps of the library saving process are as follows:

1. **Validation** – Prior to saving, the OTM library is validated.  Unlike the loader validation, however, save validations are much less comprehensive and are primarily concerned with protecting the integrity of the data that will be saved.  Consequently, it is possible to save libraries that contain errors and warnings that will be reported during subsequent loads.
1. **Backup Previous File** – If a copy of the OTM library to be saved already exists on the local file system, that original file is renamed to serve as a backup file in case of a failure during the save process.
1. **Transform OTM Meta-Model to JAXB** – During this step, the contents of the OTM meta-model are transformed to the JAXB objects that will be used to marshal the information into the required file format.
1. **Save OTM File Contents** – The contents of the JAXB objects created during the previous steps are marshalled to the specified output file on the local file system.
1. **Cleanup** – If an error occurs during either of the two previous steps, the target output file is deleted and the backup file (assuming one was created during step #2) is renamed to its original filename.  If the save operation was successful, the backup file may be deleted (this is an optional configuration setting for the saver).

*[Back To Top](#)*

### Repository Subsystem
The repository subsystem allows the compiler to interact with local and remote OTM repositories.  Each OTM compiler run-time environment maintains a local repository where local copies of remotely accessible OTM libraries are stored.  Local repositories are also capable of maintaining managed copies of libraries.

![Figure 7: OTM Repository Subsystem Class Model](https://github.com/OpenTravel/OTM-DE-Docs/blob/master/wiki-images/otm-de-compiler/dg-figure7.png)

The principle component classes of the repository subsystem are:
* **Project Manager** – The project manage is the principle component used to load, save, and manage OTM projects and their associated project item contents.
* **Project** – A project is a collection of project items that are grouped together for working purposes.  Projects should be considered windows or filters onto an OTM `TLModel`; they are not members of the OTM model per-se, but they can specify groupings of related libraries even if those libraries do not contain any formal dependencies.
* **Project Item** – Project items are wrappers for OTM libraries (and XSD libraries) that provide an indication of where the item is stored.  Additionally, project items contain a state that indicates how the item is managed within the OTM environment.  The valid project item states are:
    * *Unmanaged* – The library is not managed in an OTM repository, but is stored directly on the local file system.
    * *Managed Unlocked* – The library is managed by a remote OTM repository and is not locked for editing.
    * *Managed Locked* – The library is managed by a remote OTM repository and is locked for editing (typically by another user).
    * *Managed Work-In-Process* – The library is managed by a remote OTM repository and is locked for editing by the current user in the local work environment.
* **Repository Item** – Repository items are project items that are managed by a remote OTM repository.  Repository items cannot, by definition, be assigned the *Unmanaged* project item state.
* **Repository** – Provides access to OTM libraries that are managed in the local OTM repository or a remote repository.  The operations that are supported for OTM repositories include:
    * *List Namespaces* – A number of methods exist for returning the namespaces that are known and managed by the repository.
    * *List Items* – Lists all repository items assigned to a particular namespace
    * *Search* – Performs a free-text search of the repository and returns matching items
    * *Get Item* – Returns a specific repository item
    * *Get Version History* – Returns all versions of a particular repository item
    * *Get User Authorization* – Returns the current user’s access to a specified namespace in the repository
    * *Create/Delete Root Namespace* – Administrator function to create or delete root (top-level) namespaces in the repository
    * *Create/Delete Namespace* – Creates or deletes a namespace in the repository; new namespaces must be under an existing root namespace
    * *Publish* – Publishes a new item (library) to the repository
    * *Lock* – Locks a repository item for editing
    * *Commit* – Commits local edits to the repository (only applies to locked items)
    * *Unlock* – Unlocks a repository item after edits are complete; includes an option to commit or abandon recent edits
    * *Promote* – Changes the status of a repository item from DRAFT to FINAL
    * *Demote* – Administrator function that changes the status of a repository item from FINAL to DRAFT
    * *Recalculate CRC* – Administrator function that recalculates the CRC for a FINAL repository item (typically needed if any manual edits were performed on a library)
    * *Delete* – Administrator function that deletes an item from the repository
* **Remote Repository** – Remote repositories provide standard access to OTM repositories with addition functions that enable remote access.
* **Repository Manager** – The repository manager is the principle component that should be utilized to access OTM libraries that are managed in a local or remote OTM repository.  It also provides a number of functions that manage the list of know remote repositories and the login credentials used to access them.  When locally owned and managed libraries are loaded or modified, the repository manager accesses those items on the local file system.  When a remotely-managed library is accessed, the requested action is dispatched to the remote OTM repository via a RESTful web service call.

*[Back To Top](#)*

### Integrity-Checker (IC) Subsystem
The integrity-checker (IC) subsystem is an optional set of routines intended to protect the integrity of an OTM model during editing in an interactive application environment.  The IC routines are implemented as event listeners that respond to model events, making updates to the model when necessary.  In usage scenarios where the OTM model is not being edited (e.g. command-line or maven build invocations), the IC functions can be omitted by simply not registering the listener with the `TLModel` instance.

The integrity-checker listeners include the following functions:
* **Context Management Functions**
    * *Context Changed/Deleted* – When a `TLContext` is modified or deleted from a library, the contents of that library are scanned for referenced to that context.  If any are found, the references are modified or deleted as required.
    * *Library Member Added* – When a new member is added to a library, its examples and equivalents are scanned.  If they refer to a context that does not yet exist in the library, a new context is added automatically.
    * *Context Referrer Added/Changed* – Same as the ‘Library Member Added’ function, but focused on lower-level model components (e.g. examples and equivalents).
* **Entity Removal** – When a library or individual named entity is removed from the model, references to that entity (or all contained entities, in the case of al library) are deleted from the remainder of the model.
* **Name Changes** – When the name of an entity is modified, the model is scanned and any named referenced to that entity are updated.
* **Prefix Changes** – When the prefix used to reference an imported namespace is modified, all references to that namespace within the library are updated accordingly.
* **Import/Include Management** – As new references are defined (or deleted) between objects within an OTM model, the list of imports and includes for the owning library are scanned to ensure that all dependencies can be properly resolved during subsequent loads of the model.

*[Back To Top](#)*

### Code Generation Subsystem
The code generation subsystem is easily the largest and most complex of any of the compiler’s subsystems.  Its primary function is to convert valid OTM models into some other form of useful output.  By default, the OTM compiler is capable of generating three principle types of output (although it can be extended to generate more):
* **XML Schemas** – Most of the named entity components available in the OTM model have direct representations in the XML schema language.
* **WSDL** – OTM services and operations are used to construct web service descriptor (WSDL) documents.
* **Example XML** – Example values defined in the OTM model are used to generate example XML documents for most of the named entity components available in the OTM model.
Despite the breadth of functionality available in this subsystem, the basic design of OTM code generators is relatively straightforward:

![Figure 8: OTM Code Generation Class Design](https://github.com/OpenTravel/OTM-DE-Docs/blob/master/wiki-images/otm-de-compiler/dg-figure8.png)

The main components of the code generation subsystem are:
* **Code Generator Factory** – Used to instantiate individual code generators that will render an OTM component into a particular output file format
* **Code Generator** – Interface used to specify the API contract required for all OTM code generators.  Each code generator is responsible for rendering a specific type of OTM model component into a particular output file format.
* **Code Generation Context** – Encapsulates all compilation options and any other shared data that is required during the code generation process
* **Code Generation Filter** – In many compilation scenarios, not all OTM artifacts will require code generation (e.g. trimmed XML schemas).  The code generation filter is an optional component that can specify which artifacts should be included and omitted from the build.  The absence of a filter indicates that the entire OTM model should be processed.
* **Code Generation Filename Builder** – A number of compilation tasks require the same contents for generated output files, but with different naming conventions for the files themselves.  The filename builder is responsible for assigning the name of the output file created by a code generator.  Most code generators implement a default filename builder, but that default can be overridden if required.
* **Abstract CodeGen Transformer** – It is common for OTM code generators to leverage the transformation subsystem to convert OTM model entities into an object format that is more compatible with the target output file format (e.g. JAXB objects).  To assist with the transformer development, this abstract base class was created for all code generation transformers.

*[Back To Top](#)*

### Task Subsystem
As mentioned in the previous section, each code generator that is implemented for the OTM compiler is responsible for generating exactly one type of output file.  In many cases, however, it is necessary to generate multiple different file types during a single compilation cycle.  It is the responsibility of the task subsystem to collate all of the available compilation options and to orchestrate the generation of each individual file type.

![Figure 9: Task Subsystem Class Design](https://github.com/OpenTravel/OTM-DE-Docs/blob/master/wiki-images/otm-de-compiler/dg-figure9.png)

As shown in Figure 9 above, the class design of the task subsystem is relatively straightforward.  The task options interface(s) provide information about the various compiler options that are available, and the task itself orchestrates the execution of the required code generator(s).  To assist with standardizing the loading and validation of the OTM model, the `AbstractCompilerTask` class has been provided.

*[Back To Top](#)*

### Version Subsystem
The purpose of the compiler’s version subsystem is to implement and enforce the rules and specifications of OTM versioning scheme.  Although most versioning components are not part of the core OTM meta-model model, they do provide a number of helper functions that application developers can use to automate many tasks related to version management.

The primary components of the version subsystem are:
* **Version Scheme** – Provides a number of string manipulation functions related to version numbering schemes, including the ability to encode and decode version numbers in a namespace URI.  The OTM compiler comes with a default “OTA2” versioning scheme, although it is extensible to support other numbering methods.
* **Version Comparator** – Provides a useful comparison function for version identifier strings, allowing versioned model components to be compared and/or sorted.
* **Version Helpers** – Helper classes are provided to assist with complex tasks related to major, minor, and patch versions.  Some of these tasks include:
    * *New Library Version* – Construction of a new version of an OTM library from an existing version
    * *Version Roll-Ups* – When a new major or minor version is created, any changes made in previous revisions are rolled-up an incorporated into the new version.  For minor versions, only patch versions are rolled up.  For new major versions, both minors and patches from the previous major version are rolled up.
    * *Version Chain Retrieval* – For any given library or library member, all previous versions of the item can be retrieved in sorted order according to their version identifiers.

*[Back To Top](#)*
