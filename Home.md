# Welcome to the OTM-DE-Compiler wiki!

* [Introduction](#introduction)
* [Project Goals](#project-goals)

## Introduction
The OpenTravel Model Development Environment (OTM-DE) was originally developed as an open-source tool that would automate and standardize a number of patterns for XML schemas that were defined by the [OpenTravel Alliance](http://www.opentravel.org) Architecture Working Group (AWG) as part of the OTA2.0 project.  Rather than focusing on patterns that were friendly to schema designers, the OTA2.0 standards chose to look at how those patterns manifested themselves to Java and .NET developers though data bindings such as JAXB.  The OTM-DE application and source code were released by OpenTravel in early 2014 under an open source license.  

The two principle components of the OTM-DE are an RCP application used to define and edit OTM models, and an extensible compiler used to transform those models into XML schemas and web service interfaces (WSDL’s).  This repository contains the source code for the OTM compiler.

## Project Goals
The primary goal of the OTM-DE-Compiler project is to provide all of the capabilities required for an integrated OTM development environment with the exception of any user interface components that may be required.  In addition to the core capabilities of loading, validating, and generating XML schemas from an OTM model, the compiler also provides a repository web application that can be used to store, share, and manage models.  Automated build support for XML schema and WSDL generation is provided through a Maven plugin, as well as a command-line interface.