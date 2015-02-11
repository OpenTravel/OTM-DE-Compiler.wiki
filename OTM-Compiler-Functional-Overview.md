## Functional Overview
The OTM compiler, at its heart, is a transformation and validation engine.  When loading models, the raw file content of each library is transformed into components of the OTM meta-model (see next section).  Once a model has been loaded, it is validated to check for warnings and/or errors.  Finally, the model is again transformed into the desired output content and format during code generation.

![Figure 1: Basic Flow for Loading, Validation, and Code Generation of OTM Models](https://github.com/OpenTravel/OTM-DE-Docs/blob/master/wiki-images/otm-de-compiler/dg-figure1.png)

In addition to these basic functions, the compiler’s functionality includes a number of helper capabilities designed to ensure the consistency of a model during editing within the OTM-DE application (or any other editor that may be constructed in the future).  Some of these functions include the management of library imports, interactions with remote and/or local repositories, and automation of complex tasks required by the OTM versioning scheme.

*Next Topic: [The OTM Meta-Model](The-OTM-Meta-Model)*