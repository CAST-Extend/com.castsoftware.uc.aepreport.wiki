Welcome to the com.castsoftware.uc.aepreport wiki!
>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        

The extension is published under GNU LGPL v3 open source license

# Table of content
- [Introduction](#introduction)
- [In what situation should you install this extension?](#situation)
- [CAST AIP versions compatibility](#aipcompatibility)
- [Supported DBMS servers](#supporteddbms)
- [Configuration instructions](#configuration)
- [Operation instructions](#Operation)
   - [Source preparation and analysis configuration instructions](#preparation)
   - [Analysis processing](#analysis)
   - [Checks to be performed upon analysis](#checks)
- [What results can you expect?](#expect)
   - [List of custom objects](#objects)
   - [List of links between custom objects](#links)
   - [Sample graphical view in Enlighten](#graphical)
   - [List of quality rules](#rules)
- [Known issues](#KnownIssues)
- [Limitations and potential enhancements](#limitations)
- [Release Notes](#rn)

<a name="introduction"></a>
# Introduction 
This extension provides a set of Excel reports on quality rules and metrics extracted from the AIP Rest API 

<a name="situation"></a>
# In what situation should you install this extension?
When you want to generate an Excel report that is providing the details of function points AEP metrics (Functional, Technical, Added, Modified or Deleted), per application and snapshot, for CSS/posgresql central schema(s)

<a name="aipcompatibility"></a>
# CAST AIP versions compatibility

This extension is compatible with all AIP versions from 8.2 and 8.3.  
It has been tested with 8.2.5 and 8.3.6

<a name="supporteddbms"></a>
# Supported DBMS servers

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS2 | CSS3|
| -----------------------|:----:|:------:|
| All supported releases |   ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)  |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)   |

<a name="configuration"></a>
# Configuration instructions

Once registered, you need to configure the batch file with your connection parameters CSS / Postgresql central schema(s).

<a name="operation"></a>
# Operation instructions
Requires a Java runtime 8

Edit start_aepreport.bat file :
If  you don't have JAVA_HOME env variable already defined, define the JAVA_HOME    
- Configure below variables :    
   * CSSHOST : IP/DNS name of the CSS/Postgresql server
   * CSSPORT : CSS/Postgresql Port
   * CSSDB : CSS/Postgresql database name
   * CSSUSER : CSS/Postgresql user
   * CSSPWD : CSS/Postgresql password
   * CENTRALSCHEMAS : name of the central schema (if several, list the schema names with a comma "," separator)
   * PROCESSAPPLICATION_FILTER : (optional) if several application are in the same central schema or in the central schemas list, we can filter only a subset by using this parameter
Example SET PROCESSAPPLICATION_FILTER =-processApplicationFilter "Webgoat"
   * VERSION_FILTER : 3 possible options : the last snapshot only (-versionFilter VERSIONS_LASTONE), the two last snapshots (-versionFilter VERSIONS_LASTTWO), or all snapshots (-versionFilter VERSIONS_ALL)
   * ENVIRONMENT : (optional) name of the environmment (example DEMO/DEV/PROD). Will be used in the name of the Excel file generated if not empty
   * OUTPUTFILEPREFIX : (optional) output file name prefix (default="AEPReport") 
   * OUTPUTFOLDER : (optional) output folder path (if empty=current folder)
    
- Run the batch file and open the Excel file generated

<a name="expect"></a>
# What results can you expect?
1 Excel file generated per application, containing 6 Tabs (1 summary Tab with subtotals, and 5 detail Tabs Functional, Technical, Added, Modified, Deleted)    
For all the snapshots selected with the VERSION_FILTER parameter (All, Last Two, or Last One)    
Only for the applications listed in the parameter PROCESSAPPLICATION_FILTER value, if defined. For all applications otherwise.    
Only for the central schemas listed in the parameter CENTRALSCHEMAS value.    

0 Function point lines are filtered from the detail Tabs.    

<a name="links"></a>
## Links
N/A
<a name="rules"></a>
## List of quality rules
N/A

<a name="knownIssues"></a>
# Known issues
- none

<a name="limitations"></a>
# Limitations and potential enhancements
- none

<a name="rn"></a>
# Release Notes
## Version 1.0.6
* Initial version published
