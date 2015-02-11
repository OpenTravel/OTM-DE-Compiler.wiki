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

