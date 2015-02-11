The OTM meta-model is an information model for all data and relationships that may be defined for an OTM model.  Figure 2 provides a high-level view of each major component and its relationships.

![Figure 2:  Structure of the OTM Meta-Model](https://github.com/OpenTravel/OTM-DE-Docs/blob/master/wiki-images/otm-de-compiler/dg-figure2.png)

* [OTM Model Entities](The-OTM-Meta-Model#otm-model-entities)
* [Cross-Cutting Behaviors](The-OTM-Meta-Model#cross-cutting-behaviors)

## OTM Model Entities
The following items provide a brief description of each model component depicted in the above figure:
* **TLModel** – Container that encapsulates all namespaces and libraries within a single self-contained OTM universe.  Cross-library references are common (and encouraged) within an OTM model, but references between objects contained in separate model instances are not allowed.  Every new model instance is pre-populated with the available built-in libraries.
* **AbstractLibrary** – Base class for the various types of libraries that can be managed within a `TLModel` instance.
* **TLLibrary** – Container used to manage the various types of OTM entities and services.  Each library instance maps to a separate OTM file on the local file system or in an OTM repository.  Each library is assigned to a specific namespace, as is each member entity contained within the library.
* **TLContext** – Defines a category within an OTM library with which examples and equivalent definitions can be associated.  The creation of multiple contexts within a library allows the definition of multiple examples and/or equivalents for a single attribute, element, or simple type.
* **BuiltInLibrary** – Built-in libraries are read-only components defined as part of the compiler’s codebase and are loaded automatically when a new `TLModel` instance is created.  The contents of a built-in library may be defined from either a standard `TLLibrary` or a legacy XSD library.
* **XSDLibrary** – An XSD library is a simple meta-model representation of a legacy (non-OTM) XML schema.  XSD libraries and their members are read-only do not provide much detail about the XSD entities which they represent.  Instead, they primarily exist to allow standard OTM entities (`TLLibrary` members) to define references to non-OTM types defined in legacy schemas.
* **XSDSimpleType** – The OTM model representation of a simple type defined in a legacy XML schema.
* **XSDComplexType** – The OTM model representation of a complex type defined in a legacy XML schema. 
* **XSDElement** – The OTM model representation of a global element defined in a legacy XML schema.
* **LibraryMember** – Model components that are defined as top-level members of a `TLLibrary`.
* **TLSimple** – Defines a simple data type.  The structure and contents of an OTM simple type roughly mirrors that of XML simple types with the exception that simple base types can only be defined by extension (not restriction).
* **TLValueWithAttributes** – Complex data type that associates a simple data type (`TLSimple`, `TLClosedEnumeration`, or `XSDSimpleType`) with zero or more associated attribute and/or indicator values.  Values with attributes (`VWA`s) can extend other `VWA`s by specifying them as the simple data type of the inheriting `VWA`.
* **TLAbstractEnumeration – Abstract base class for the open and closed enumeration types.
* **TLClosedEnumeration** – Simple type that defines a collection of enumerated values that comprise a closed set (e.g. days of the week).  Any value that is not defined within the set of allowable values is considered illegal.
* **TLOpenEnumeration** – Defines a collection of enumerated values that comprise an open set.  Every open enumeration contains an implied “other” value that can be used to represent values that do not exist within the original set of pre-defined values.  When an “other” value is indicated, the non-standard value is stored in a free-text “extension” attribute.  Since open enumerations encapsulate both the enumeration value and the extension attribute, they are considered to be complex types.
* **TLEnumValue** – Defines a single enumeration value, along with any relevant documentation, for an open or closed enumeration type.
* **TLComplexBaseType** – Abstract base class that provides the common fields for complex object types such as Cores and Business Objects.
* **TLCoreObject** – Core objects define complex types that do not possess a unique identity (e.g. address, phone number, etc.).  Each core object may define a simple facet (see `TLSimpleFacet`), as well as summary and detail facets (see `TLFacet`).  Detail facets should be interpreted as extending the content of the summary facet.  Additionally, each core object may define a number of roles (see `TLRole`).  These roles work in conjunction with the summary and/or detail facets to define implied lists of the core objects that are represented as list facets (see `TLListFacet`) of the core.
* **TLBusinessObject** – Business objects define complex types with unique identities.  Each business object is required to define an ID facet to describe the object’s identity.  Additionally, business objects may declare a summary facet, a detail facet, zero or more custom facets, and zero or more query facets.  The summary facet should be interpreted as extending the content of the ID facet, while both the detail and custom facets extend the content of the summary.  Query facets are standalone and do not extend the content of any other facet.
* **TLRole** – Defines a particular role or usage for a core object.  The list of roles for a particular core object can be thought of as a closed enumeration.
* **TLSimpleFacet** – Denotes the simple type form of a core object.  For example, addresses and phone numbers may be characterized as string values in addition to their complex type representations.
* **TLFacet** – Standard facet that acts as a container for attributes (see `TLAttribute`), indicators (see TLIndicator), and elements (see `TLProperty`) that belong to the defining entity that owns the facet.
* **TLListFacet** – List facets are implicitly defined for core objects and are based on the definition of an associated standard facet (see `TLFacet`).  The maximum number of elements in a list facet is implied by the number of roles defined for the core object that owns the facet.  List facets should be considered read-only components within an OTM model.
* **TLExtensionPointFacet** – Extension point facets define additional attributes, indicators, and elements for an entity without modifying the entity itself.  This is particularly useful when defining patch versions of an entity which are fully compatible with the final (non-modifiable) version of an entity.  An extension point facet must be assigned to a different namespace (and, hence a different library) than the entity it modifies.
* **TLAlias** – Aliases define alternative global names for cores and business objects, as well as their underlying facets.  Facet aliases, however, should be considered read-only since they are derived from the aliases of the owning core or business object.  All aliases can be referenced as element types by `TLProperty` definitions.
* **TLAttribute** – Attributes define named instances of simple types for standard facets (see `TLFacet`) and VWAs (see `TLValueWithAttributes`).
* **TLIndicator** – Indicators declare a named boolean (true/false) value for standard facets (see `TLFacet`) and VWAs (see `TLValueWithAttributes`).
* **TLProperty** – Properties (a.k.a. elements) declare named instances of an OTM type.  In the case of simple types or `VWA`s, properties can freely define any legal name for the value.  For cores, business objects, standard facets, or list facets, the assigned global name of the assigned entity will define the name of the property.
* **TLService** – A service is a container for operations (see `TLOperation`).  Only one of a service can be created within a single `TLLibrary` instance.
* **TLOperation** – Operations define the individual functions that are exposed by a service.  Each operation can declare a request, response, and notification facet.  None of the operation facets should be interpreted as inheriting from one another.

*[Back to Top](#)*

## Cross-Cutting Behaviors
In addition to the components already described, a number of interfaces in the OTM meta-model define cross-cutting behaviors for various model entities.  These behaviors include:
* **NamedEntity** – Named entities are OTM objects that are uniquely identified by a namespace and a local name within that namespace.
* **DocumentationOwner** – Documentation owners allow the definition of various forms of documentation for an item.
* **ExtensionOwner** – Extension owners can extend other OTM entities of the same type.
* **Versioned** – Versioned entities can operate within the versioning subsystem to define major, minor, and patch versions of the entity.
* **ExampleOwner** – Example owners can define one or more context-sensitive examples for the item.
* **EquivalentOwner** – Equivalent owners can define one or more context-sensitive equivalencies for the item.  Equivalents are typically used to describe the relationship of the item to definitions contained in other models and/or external standards (e.g. the name of a database column where an attribute is stored).

The following table describes which of the above behaviors are assigned to each of the OTM model entities:

![Table 1: Cross-Cutting Behaviors of OTM Model Entities](https://github.com/OpenTravel/OTM-DE-Docs/blob/master/wiki-images/otm-de-compiler/dg-table1.png)

*[Back to Top](#)*  
*Next Topic: [Compiler Subsystems](Compiler-Subsystems)*
