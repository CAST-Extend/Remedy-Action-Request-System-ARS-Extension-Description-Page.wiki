Welcome to the Remedy-Action-Request-System-ARS-Extension-Description-Page wiki!

>Target audience: This document is to be used in the use of Extension made available by the Community of CAST Users "Remedy ARS Extension" by IT professionals experienced in operating CAST AIP platform for Application analysis.

***
>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.

# 1. Description
This extension analyzes Remedy Action Request System (ARS) definition files. The application boundary has Remedy Action Request System (ARS) definition files and that should be covered for Function point computation.

## 1.1 Version
The table below indicates the current version of the Extension and history of versions.
 
* Version: 1.2
* Date: 15 Sep 2016 
* Key notes: Current Version

## 1.2 Use Cases

* Technology: Remedy ARS
* Techno type: COTS****
* KD: Yes
* FP count: No
* Sizing: Yes
* Quality: Yes

# 2. Compatibility

## 2.1 CAST AIP Compatibility
The following table gives the list of CAST AIP configurations where the Extension has been implemented: 

|CAST AIP Release       | Has previously worked |  In version of Extension  |
| --------------------- | --------------------- |  ------------------------ |
| 7.3.x Where X>=7.3.6  | Yes   | v1.2.0                                |
| 8.0.x to **8.2.3**    | Yes   | v1.2.1                                |
| 8.3.6                 | Yes   | Need to upgrade to v1.2.3 for 8.3.x   |
| 8.3.x, till 8.3.37    | Yes   | Same as 8.3.6                         |
| Quality Rules         | Yes (for CastStorageService or PG on Linux)      | v1.2.x   |



## 2.2 Other Technology Compatibility    
BMC Remedy Action Request System, also known as Remedy, AR System and ARS has a long history:

| Remedy ARS Version   | Has previously worked |  Comment |
| ------------- | ----------------- |  ------------------ | 
| Remedy ARS 20.02, 20.08             | not tested   |   |
| Remedy ARS 19.02, 19.08, 19.11      | not tested   |   |
| Remedy ARS 18.05, 18.08             | not tested   |   |
| Remedy ARS 9.1                      | not tested   |   |
| Remedy ARS 8.1                      | not tested   |   |
| Remedy ARS 7.6                      | Yes          | ARS 7.6.04 : client application regularly analyzed |
| Remedy ARS 7.5                      | not tested   |   |
| Remedy ARS 7.0, 7.1                 | not tested   |  |
| Remedy ARS 6.0                      | not tested   |  |
| Remedy ARS 5.x                      | Yes          | UA developped and tested with V 5.1.2   |
| Remedy ARS 4.5                      | not tested   |  |
| Remedy ARS 4.0.x                    | not tested   | introduces the object "Guide" (Container)   |
| Remedy ARS 3.2                      | not tested   |  |
| All versions < 3.2                  | likely not   |  |

# 3. Prerequisites and Installation

# 3.1 Prerequisites
The following table gives the complete list of technical prerequisites to be met before installing the Extension: 
* An installation of any compatible release of CAST AIP (see table above)

## 3.2. Installation Instructions
* Download the extension from CAST Extension Downloader
  * The CAST Extension Downloader is provided along with the CAST Installation
* Install with CAST Server Manager
  * Installing an extension with new CAST Schemas
    * Launch CAST Server Manager from windows start menu and connect to the CAST Storage Service or commercial RDBMS that   is hosting your existing CAST schemas.
    * Click Schema Installation or Database Installation on the toolbar
    * Select either Application Analytics platform installation or Additional Analysis platform as per your requirements, then click Next.
    * If you have downloaded any extensions with the CAST Extension Downloader (i.e. you have extensions located in %PROGRAMDATA%\CAST\CAST\Extensions), you will see Select Extension to Install view
    * You now need to choose the Version you would like to install with CAST Server Manager. To do so use the drop down list in the Version column
    * Once extension is selected for installation, click the Next button to continue.
    * The CAST schema installation options will now be displayed.
    * Click to Proceed to start the installation.
    * On completion of the CAST schema installation process, your chosen extensions will also have been installed
* Installing an extension with existing CAST schemas
  * Launch CAST Server Manager from the Windows Start menu and connect to the CAST Storage Service or commercial RDBMS that is hosting your existing CAST schemas.
  * Existing CAST schemas are listed in the CAST Server Manager window - if they have been installed as a "combined" installation (i.e. all at the same time) then they will be grouped together. Schemas that have been installed separately, will be listed separately.
  * You must install the extensions to all the schemas used by your target Application
Simply right click the "combined group" schema and then select Manage Extensions, you will see Select Extension to Install view
  * You now need to choose the Version you would like to install with CAST Server Manager. To do so use the drop down list in the Version column
  * Once extension is selected for installation, click the Next button to continue
  * The CAST schema installation options will now be displayed
  * Click to Proceed to start the installation
  * On completion of the CAST schema installation process, your chosen extensions will also have been installed

# 4. How to Use

## 4.1 Features and Environment
* If your application contains Remedy ARS source code and you want to view these object types and their links with other objects then use this extension
* The Extension will analyze Remedy ARS objects and the links between them
* You can create a user defined universal analyzer job 

## 4.2 Analysis Strategy
Nothing specific

## 4.3 Extension of Technology Coverage, with UA/UI
In case of UA/UI, the Extension is extending technology coverage for CAST operations. The specifics below indicate how to operate such Extension.

### Packaging and delivering source code of specific technology
The following points indicate how to extract source code, give instructions for source code delivery, all elements that are to be given to a technology Subject Matter Expert who has access and authorizations to source code repositories:

The source code for Remedy need to be delivered with the following file extensions:

| Source code type  | Required extension |  Mandatory/Optional | Comments   |
| ------------- | ----------------- |  ------------------ | ----------|
| Remedy definition files   | *.def   | Mandatory   | this file contain the metadata   |
| Remedy metadata export   | *.txt   | Mandatory   | this file contain the metadata   |

At typical source code delivery would look like the following :

| Sample file received  | Typical size      |  Description        | 
| -------------         | ----------------- |  ------------------ | 
| UpdateServer.def      | 34 MB    | Export of all objects definition and code. Text format   |
| FilterGuides.def      | 0.3 MB   | Export of Filters definition and Filter to Guide links   |
| WebService.def        | 0.2 MB   | Export of WebServices definition and code   |
| ActiveLinkGuides.def  | 0.1 MB   | Export of Active Links definition and Active Links to Guide links   |
| (...)                 |          | some additional exports may be required to get full picture (like links)   |

### Pre-processors for UAs/UIs
 
Pre-processing : Several steps are required to pre-process the source code for a correct analysis. Following are the steps:
* Go To Tools -> Preprocessor folder
* Copy *.def files inside input (location of files to be processed) folder
* Double click on launch.bat, batch file and look for correct execution in Windows Console
* It will create an Output folder. Check for output results, it mainly consists of object definitions
* Check for the Pre-processing report in Reports folder, whether Pre-Processing is successful or not
* Copy whole Output folder to Source folder for Packaging

### Analyzing source code of specific technology.
No additional information available

## 4.4 Documentation History
No additional information is available

# 5. What results can be expected
Once the Extension has been used in the CAST AIP analysis/snapshot process, this sections describes the typical outputs, results that can be expected, depending on the extension type. It present, the typical outputs, objects and links in case of extension of technology coverage that can be displayed in CAST Enlighten.

## 5.1 Outputs
The following objects, links will be available in CAST Enlighten/TCC.

## 5.2 Objects
* Remedy Form
* Remedy View
* Remedy Field
* Remedy Char Menu
* Remedy Active Link
* Remedy Action
* Remedy Guide
* Remedy Distributed Mapping
* Remedy Distributed Pool
* Remedy Escalation
* Remedy Filter

## 5.3 Links
* Access link from Remedy Action, Remedy Guide to Remedy Form
* Access link from Remedy Active Link, Remedy Escalation, Remedy Filter to Remedy Form
* Refer link from Remedy Action to Remedy View.
* Call Link from Remedy Filter, Remedy Action to Remedy Guide
* Refer link from Remedy Guide to Remedy Escalation, Remedy Filter, Remedy Active Link

## 5.4 Quality Rules
### List of quality rules - per technical criteria

| 61006       | Documentation - Style Conformity                                                              | Critical |
| ------------|:----------------------------------------------------------------------------------------------|:--------:|
| 2352480     | Remedy: Avoid Workflow with no associated help text                                           | Yes      |
| 2352482     | Remedy: Avoid Fields in Forms with no associated help text                                    |          |

| 61007       | Documentation - Bad Comments                                                                  | Critical |
| ------------|:----------------------------------------------------------------------------------------------|:--------:|
| 2352420     | Remedy: Avoid disabled Workflows                                                              |          |
| 2352422     | Remedy: Avoid disabled Workflows referenced by a Guide                                        | Yes      |

| 61017       | Documentation - Naming Convention Conformity                                                  | Critical |
| ------------|:----------------------------------------------------------------------------------------------|:--------:|
| 2352440     | Remedy: Naming convention on Forms - prefix                                                   |          |
| 2352442     | Remedy: Naming convention on Char Menus - prefix                                              |          |
| 2352444     | Remedy: Naming convention on Active Links - prefix                                            |          |
| 2352446     | Remedy: Naming convention on Filters - prefix                                                 |          |
| 2352448     | Remedy: Naming convention on Escalations - prefix                                             |          |
| 2352450     | Remedy: Naming convention on Guides - prefix                                                  |          |
| 2352452     | Remedy: Naming convention on Distributed Mappings - prefix                                    |          |
| 2352454     | Remedy: Naming convention on Distributed Pools - prefix                                       |          |
| 2352456     | Remedy: Avoid Workflow with more than 120 character                                           | Yes      |
| 2352458     | Remedy: Avoid Form with more than 30 characters                                               | Yes      |
| 2352460     | Remedy: Message number in Active Link Actions must start with 1                               |          |
| 2352462     | Remedy: Message number in Filter Actions must start with 2                                    |          |
| 2352464     | Remedy: Message postfix (3 char) must match the filter order of the workflow                  |          |

| 61019       | Efficiency - SQL and Data Handling Performance                                                | Critical |
| ------------|:----------------------------------------------------------------------------------------------|:--------:|
| 2352600     | Remedy: Avoid Workflows with COUNT(*) statement                                               |          |
| 2352602     | Remedy: Avoid Workflows With Queries using JOINS  on more than 4 Tables                       | Yes      |
| 2352604     | Remedy: Avoid Workflows With Queries using GROUP BY                                           |          |
| 2352606     | Remedy: Avoid Workflows with SELECT * statement                                               |          |
| 2352608     | Remedy: Avoid Workflows with Subqueries                                                       |          |
| 2352610     | Remedy: Avoid Workflows With Queries using NOT EXISTS                                         |          |
| 2352612     | Remedy: Avoid Workflows With Queries using UNION ALL                                          |          |

| 61022       | Volume - Number of Components                                                                 | Critical |
| ------------|:----------------------------------------------------------------------------------------------|:--------:|
| 2352940     | Remedy: Avoid Workflows with more than X Actions                                              | Yes      |
| 2352942     | Remedy: Avoid Guides with more than X Filters                                                 | Yes      |
| 2352944     | Remedy: Avoid Guides with more than X Active Links                                            | Yes      |
| 2352946     | Remedy: Avoid Forms with more than X Workflows                                                | Yes      |
| 2352948     | Remedy: Avoid Filters with more than X Actions                                                | Yes      |
| 2352950     | Remedy: Avoid Active Links with more than X Actions                                           | Yes      |
| 2352952     | Remedy: Avoid Escalations with more than X Actions                                            | Yes      |

| 61024       | Programming Practices - Structuredness                                                        | Critical |
| ------------|:----------------------------------------------------------------------------------------------|:--------:|
| 2352800     | Remedy anti-pattern: Avoid more than X Filters without a Guide for one Form                   | Yes      |

# 6. Known Limitations
Nothing specific

## 6.2 Possible Evolutions
Nothing specific.

# 7. Components Present in the Package
The following list indicates all the elements/components of the technical package.
* RemedyMetaModel.xml: This file contains information that the Universal Analyzer uses when analyzing the source code of your language - this includes:
  * Object definition (what objects will be identified, will they be stored in the CAST Analysis Service, can they be displayed in CAST Enlighten…)
  * Link definition (what links will be identified, will they be stored in the CAST Analysis Service, can they be displayed in CAST Enlighten…)
* RemedyLanguagePattern.xml: This file contains the information about how to actually analyze the language. To define how to analyze a language, you need to define the following elements in the file:
  * Where the language starts/stops in a file; useful when several languages are mixed together in a file
  * How comments are defined
  * How strings are defined
  * All the reserved keywords
  * All types of objects and the patterns used to find these objects in the source code
  * Embedded SQL (if it exists) start and end tags
* RemedyInformationTracking.xml: This file is used to reduce the number of incorrect links that may be detected when you run the CAST Universal Analyzer on your newly defined language. i.e. it allows you to refine the link search scope 

# 8. Version of Documentation Used
Version 2.1 of "Extension - Template description page" is used for this document.

# 9. Release Notes

## Version 1.2.0 Release Notes
* Initial publication on CAST Extend

## Version 1.2.1 Release Notes
* Bug fix - TBD

## Version 1.2.2 Release Notes
* Update of LanguagePattern.xml needed to cope with AIP 8.3.6 UA engine requirements related to end of object for the following object types : RemedyForm, RemedyView and RemedyField.     
As a result of this change, the analysis is more accurate (removing previous warning for not finding end for RemedyForm ) , and quicker (less that 1 hour for a single file, compared multiple hours or days).     
  
## Version 1.2.3 Release Notes
* Fix several issues in pl/pgsql functions, giving SQL error in the snapshot (column L_OBJECT_TYPE does not exist (in technical size functions), missing bitand() , ...) 

## Version 1.2.4 Release Notes
* TBD, short after 1.2.3.    

## Version 1.2.5 Release Notes
* Fix several issues in the quality model:    
   * 6 detail procedure having incorrect names in the metric tree, for 6 of the 7 QRs contributing to "Efficiency - SQL and Data Handling Performance")    
   * 1 total procedure having incorrect name for the QR "Remedy: Message postfix (3 char) must match the filter order of the workflow"  
* Fix missing CastMetrics.xml defining the patterns for QRs based on MAv2. This file was missing since first publication of the extension.   
As a result of these fixes, the results of these QRs will be available in Dashboard.   

## Version 1.2.6 Release Notes
* Permanent fix for https://jira.castsoftware.com/browse/PSFLDEXT-994 (False+ for QR "Remedy: Avoid Workflow with more than 120 character")   

## Version 1.2.7 Release Notes
* AIPCORE-3426: Workaround for SQL error for detail procedure REMEDY_WORKFLOW_BEST003 of QR "Remedy: Message postfix (3 char) must match the filter order of the workflow"  : deliver the QR 2352464 as desactivated : the stored procedure won't be called.    