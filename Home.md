# Welcome to the OTM-DE-Compiler wiki!

* **[Introduction](#introduction)**
    * [Project Goals](#project-goals)
    * [Organization](#organization)
* **[License](License)**

## Introduction
The OpenTravel Model Development Environment (OTM-DE) was originally developed as an open-source tool that would automate and standardize a number of patterns for XML schemas that were defined by the [OpenTravel Alliance](http://www.opentravel.org) Architecture Working Group (AWG) as part of the OTA2.0 project.  Rather than focusing on patterns that were friendly to schema designers, the OTA2.0 standards chose to look at how those patterns manifested themselves to Java and .NET developers though data bindings such as JAXB.  The OTM-DE application and source code were released by OpenTravel in early 2014 under an open source license.  

The two principle components of the OTM-DE are an RCP application used to define and edit OTM models, and an extensible compiler used to transform those models into XML schemas and web service interfaces (WSDL’s).  This repository contains the source code for the OTM compiler.

### Project Goals
The primary goal of the OTM-DE-Compiler project is to provide all of the capabilities required for an integrated OTM development environment with the exception of any user interface components that may be required.  In addition to the core capabilities of loading, validating, and generating XML schemas from an OTM model, the compiler also provides a repository web application that can be used to store, share, and manage models.  Automated build support for XML schema and WSDL generation is provided through a Maven plugin, as well as a command-line interface.

### Organization
The OTM-DE-Compiler project is composed of technical contributors from throughout the travel industry.  Technical design guidance is provided by the OpenTravel AWG and administered by the project's contribution managers.  The official project roles are as follows:

* **OpenTravel AWG** - The Architecture Working Group (AWG) is responsible for approving all changes and enhancements to the OTM-DE compiler.  It is also the source for all technical standards that define the validation rules and code generation specifications that are implemented by the compiler.
* **Contribution Managers** - Contribution managers oversee the day-to-day activities of the project.  They are also responsible for assigning approved work to contributors, maintaining automated build tools, integrating new contributions into the master (i.e. development) branch of the repository, and publishing all releases for the compiler.
* **Contributors** - Contributors implement changes to the compiler in the form of bug fixes and enhancements and submit those changes in the form of pull requests to the contribution managers for review and integration.  In addition to the functional code of the compiler itself, contributors are responsible for implementing functional J-Unit tests for all code submissions.