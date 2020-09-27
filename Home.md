Welcome to the com.castsoftware.uc.stripes wiki!
>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        
The extension is published under GNU LGPL v3 open source license


# Table of content
- [Introduction](#introduction)
- [In what situation should you install this extension?](#situation)
- [CAST AIP versions compatibility](#AIPcompatibility)
- [Supported DBMS servers](#SupportedDBMS)
- [Configuration instructions](#Configuration)
- [Operation instructions](#Operation)
   - [Source preparation and analysis configuration instructions](#preparation)
   - [Analysis processing](#Analysis)
   - [Checks to be performed upon analysis](#Checks)
- [What results can you expect?](#expect)
   - [List of quality rules](#rules)
- [Known issues](#KnownIssues)
- [Limitations and potential enhancements](#Limitations)
- [Release Notes](#RNs)

<a name="introduction"></a>
# Introduction 
This extension provides a set of enrichment tools for JEE application using the Stripes Framework.   

<a name="situation"></a>
# In what situation should you install this extension?
When your JEE Analysis uses the Stripes Framework for its MVC GUI.    
This can be detect when a pom.xml contains the following dependency:  
`<dependency>`  
  `<groupId>net.sourceforge.stripes</groupId>`  
  `<artifactId>stripes</artifactId>`  
  `<version>1.5.8</version>`  
`</dependency>`  


<a name="AIPcompatibility"></a>
# CAST AIP versions compatibility

This extension is compatible with all AIP versions from 7.3.6 to 8.3.27, and will be also in future versions.   
It relies on Tools after analysis (in CMS).   

<a name="SupportedDBMS"></a>
# Supported DBMS servers

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS2 and CSS3 | Oracle | Microsoft |
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)  |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/error.png)   |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/error.png)    | 


<a name="Configuration"></a>
# Configuration instructions

This extension is not manageable. A manual configuration is needed.   

<a name="Operation"></a>
# Operation instructions

<a name="preparation"></a>
## Source preparation and analysis configuration instructions

Create Tools after analysis as per manual `Stripes Deployment Steps.docx` in doc folder.   
Normal analysis   
 

<a name="Analysis"></a>
## Analysis processing

Analysis will be conducted as follow:       
Tools after analysis will run after analysis , to allow analysis enrichment (link creation)    

<a name="Checks"></a>
## Checks to be performed upon analysis

As for any analysis, the following checks must be performed in order to ensure correct results:       
* Check the logs described below:
Tools after analysis logs   


<a name="expect"></a>
# What results can you expect?
New links will be created, allowing transaction identification.   

<a name="rules"></a>
## List of quality rules

- none  


<a name="KnownIssues"></a>
# Known issues

- none   

<a name="Limitations"></a>
# Limitations and potential enhancements

- Limited set of annotations supported.  Wider coverage is possible.       
- Annotation management is better addressed by SDK analysis level extension + application level for linking : would provide a plug-and-play extension.   


<a name="RNs"></a>
# Release Notes

## Version 1.5.7 Release Notes  
* May 2014   
* Developed with AIP 7.2.x
* Delivered to specific customer in India

## Version 1.6.0 Release Notes  
* September 2020   
* Packaged as Nuget Package and published for first time  
* Still need manual installation in CMS  
