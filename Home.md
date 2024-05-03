Welcome to the Natural-Adabas Extension wiki!

>Target audience: This document is to be used in the use of Extension made available by the Community of CAST Users "Natural Adabas Extension" by IT professionals experienced in operating CAST AIP platform for Application analysis (for AI Admins that need to analyze applications which use BIRT Report Files).

***

>Warning: Extension described in this document is delivered as-is. This Extension is made available by CAST User Community. This Extension is governed by Open Source License. Please consider all necessary steps to validate and to test this Extension in your environment before using it in production.

# 1. Description
This extension implements the OMG ASCRSM Standard Software Sustainability compliance indexes. The Extension should be used in the following situation:
when an ASCRSM-based software sustainability standard compliance measurement is needed for the application. This is an evolution of standard Green IT index toward a precise standard, that is going to became part of ISO 5055.

## 1.1 Version

* Version: 1.2.4
  * Date: May 2024
  * Key notes: Current published version.

* Version: 1.2.3 to 1.0.0
  * Date: From November 2011
  * Key notes: Not published, only field use for model tuning

<a name="usecases"></a>
## 1.2 Use cases

This extension provides the following support:
* **Knowledge Discovery** : a green tick indicates that Knowledge Discovery with CAST Imaging is supported, as far as links accuracy permits
* **Function Points (transactions)**: a green tick indicates that OMG Function Point counting and Transaction Risk Index are supported
* **Sizing**: a green tick indicates that the quality model can measure technical sizes
* **Quality**: a green tick indicates that a minimum set of Quality Rules exists

| Knowledge Discovery | FP count  | Sizing | Quality |
|:-------------------:|:---------:|:------:|:-------:|
|  |  |  | ![](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)| 

# 2. Compatibility

## 2.1 CAST AIP Compatibility
The following table gives list of CAST AIP configuration where Extension has been implemented:

| CAST AIP Release | has previously worked  | in version of extension|
|:-----------------------:|:------------------------------:|:-----------------------------:|
| 8.3.x | ![](https://github.com/CAST-Extend/resourceALT/blob/master/check.png) | 3.0.0 to 4.0.0 | 
| 7.3.x to 8.2.x |   | 3.0.0 to 3.0.3 |
| 7.0.x |   | V2.1.1 |
| 6.0.x to 6.3.x |    | 1.0 to 2.0.6 |

## 2.2 Other Technology Compatibility
### 2.2.1 CSS/Postgres Compatibility
| RDBMS | RDBMS version| has previously worked | in version of extension|
|:-----------------------:|:------------------------------:|:-----------------------------:|:-----------------------------:|
| CSS | 1 to 4 | ![](https://github.com/CAST-Extend/resourceALT/blob/master/check.png) | 3.0.0 to 4.0.0 | 
| CSS | 1 |   | 1.0 to 2.0.6 |
| PostgreSQL | 9.2.x to 10+  |   | 3.0.0 to 3.1.0 |
| PostgreSQL | 9.2.x  |   | 1.0 to 2.0.6 |

# 3. Prerequisites and Installation

# 3.1 Prerequisites
The following table gives the complete list of technical prerequisites to be met before installing the Extension: 
* An installation of any compatible release of CAST AIP (see table above)

## 3.2. Installation Instructions
* Use Console autoconfiguration features
  * Console can detect Natural/ADABAS technology, automatically download the latest extension and automatically create the corresponding analysis unit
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
The extension is based on ISO 5055 (for CWEs TC) and OMG ADTM (for standard OMG efforts) extensions. It implements the following Business Criteria:

| ID   | Description |
| ------------- | ----------------- | 
|2583000|ASCRSM index: used for compliance to OMG ASCRSM standard v. 1.0 (compliance and grade)|
|2583002|Computed after snapshot, used to store the improvement margin (as 0-1 compliance)|
|2583004|Computed after snapshot, used to store the estimated effort to get to full ASCRSM compliance (as m/d value)|

ASCRSM index is a flat average of the following ISO 5055 CWE Technical Criteria:

|Description|TC ID
| ------------- | ----------------- | 
|CWE-248 - Uncaught Exception	|1061034
|CWE-252 - Unchecked Return Value	|1061035
|CWE-390 - Detection of Error Condition Without Action	|1061040
|CWE-391 - Unchecked Error Condition	|1061041
|CWE-392 - Missing Report of Error Condition	|1061042
|CWE-394 - Unexpected Status Code or Return Value	|1061043
|CWE-401 - Missing Release of Memory after Effective Lifetime	|1061044
|CWE-404 - Improper Resource Shutdown or Release	|1061045
|CWE-424 - Improper Protection of Alternate Path	|1061049
|CWE-459 - Incomplete Cleanup	|1061053
|CWE-703 - Improper Check or Handling of Exceptional Conditions	|1061080
|CWE-772 - Missing Release of Resource after Effective Lifetime	|1061085
|CWE-775 - Missing Release of File Descriptor or Handle after Effective Lifetime	|1061086
|CWE-833 - Deadlock	|1061101
|CWE-835 - Loop with Unreachable Exit Condition ('Infinite Loop')	|1061102
|CWE-1043 - Data Element Aggregating an Excessively Large Number of Non-Primitive Elements	|1061107
|CWE-1046 - Creation of Immutable Text Using String Concatenation	|1061109
|CWE-1049 - Excessive Data Query Operations in a Large Data Table	|1061112
|CWE-1050 - Excessive Platform Resource Consumption within a Loop	|1061113
|CWE-1051 - Initialization with Hard-Coded Network Resource Configuration Data	|1061114
|CWE-1057 - Data Access Operations Outside of Expected Data Manager Component	|1061118
|CWE-1060 - Excessive Number of Inefficient Server-Side Data Accesses	|1061120
|CWE-1067 - Excessive Execution of Sequential Searches of Data Resource	|1061124
|CWE-1072 - Data Resource Access without Use of Connection Pooling	|1061126
|CWE-1073 - Non-SQL Invokable Control Element with Excessive Number of Data Resource Accesses	|1061127
|CWE-1083 - Data Access from Outside Expected Data Manager Component	|1061134
|CWE-1088 - Synchronous Access of Remote Resource without Timeout	|1061139
|CWE-1089 - Large Data Table with Excessive Number of Indices	|1061140
|CWE-1091 - Use of Object without Invoking Destructor Method	|1061142
|CWE-1094 - Excessive Index Range Scan for a Data Resource	|1061144

Business Criteria can be displayed in Management Dashboard tiles as **qualityIndicators**:  

* 2583000 can be visualized both as grade and compliance in tiles, even if the second mode is more appropriate. Anyway, they refer to the same quality model.
* 2583002 must be visualized as compliance in tiles.
* 2583004 must be visualized as grade in tiles.

The extension contains template example for tiles, in “Dashboard” folder.

### Improvement margin
The estimated energy consumption reduction percentage (improvement margin) is computed using the following formula:

**ASCRSM_GEARING*(max-kpi)/max**

Where **kpi** is the value of ASCRSM and max is the maximum of the range (4 if OMG grade is used for **kpi**, 1 if a compliance is used for **kpi** ).  **ASCRSM_GEARING** is a gearing factor, default is 1.0.
**ASCRSM_GEARING** can be tuned modifying file _parameters.xml_ (see below) in extension.
It is possible to select whether to use grade or compliance by means of **ASCRSM_SAVING_MODE** parameter in _parameters.xml_ (see below) extension file:
* **ASCRSM_SAVING_MODE_GRADE** (value 1)		Uses the ASCRSM grade (this is the default).
* **ASCRSM_SAVING_MODE_COMPLIANCE** (value 2)	Uses the ASCRSM compliance.

Since the relationship between grade and compliance is complex and nonlinear, in mode 2 (compliance) the compliance is not directly used in the formula, but it is corrected with a threshold-based polyline, with the same approach used in quality model. The polyline used is as follows:

    if compliance <= ASCRSM_GFC_TH1: 
        res = float(compliance * ASCRSM_GFC_A1 + ASCRSM_GFC_B1)
    elif compliance <= ASCRSM_GFC_TH2:
        res = float(compliance * ASCRSM_GFC_A2 + ASCRSM_GFC_B2)
    else:
        res = float(compliance * ASCRSM_GFC_A3 + ASCRSM_GFC_B3)

where:

**First linear part**

ASCRSM_GFC_A1 = 1.0

ASCRSM_GFC_B1 = 0.0

ASCRSM_GFC_TH1 = 0.5

**Second linear part**

ASCRSM_GFC_A2 = 0.6667

ASCRSM_GFC_B2 = 0.1667

ASCRSM_GFC_TH2 = 0.8

**Third linear part**

ASCRSM_GFC_A3 = 1.5

ASCRSM_GFC_B3 = -0.5



## 4.2 Analysis Strategy
Nothing specific

## 4.3 Extension of Technology Coverage, with UA/UI
In case of UA/UI, the Extension is extending technology coverage for CAST operations. The specifics below indicate how to operate such Extension.

### Packaging and delivering source code of specific technology
The following points indicate how to extract source code, give instructions for source code delivery, all elements that are to be given to a technology Subject Matter Expert who has access and authorizations to source code repositories:

Important to mention here is the Adabas files needed are to be provided using a Natural mainframe specific technology called SYSTRANS tool. Check the extensions in the metamodel to see how these different source types are to be provided, or check the table below.

| Source type   | Required Extension | Comments |
| ------------- | ----------------- |  ------------------ |
| Natural Programs   | *.NSP   |
| Natural Batch Programs   | *.NSB   |
| Natural Sub Programs   | *.NSN   |
| Natural Local Data Area   | *.NSL   |
| Natural Global Data Area   | *.NSG   |
| Natural Parameter Data Area   | *.NSA   |
| Natural Maps   | *.NSM   |
| Natural Copy Source   | *.NSC   |
| Natural Help Routines   | *.NSH_NATURAL   |
| Natural External Subroutines   | *.NSS   |
| Natural DDM (Data Definition Module)   | *.NSD   | This is the logical file definition. See Software AG guide on how to Generate DDM from an SQL Table :http://documentation.softwareag.com/natural/nat426mf2/dbms/nsq-ddm.htm#nsq-ddm-sqlserv-gen   |
| Adabas Files (Mainframe only)   | *.adabas   | In case of Adabas, the physical file definition resides on Adabas FDT, a logical definition i.e. DDM can be created and maintained through PREDICT (data dictionary). On Mainframe, Adabas files must be extracted using the following procedure: The unload of PREDICT data is done with these commands ://CMSYNIN DD *  SYSDIC  MENU  CHILD FILE ALL  FIN  /*   |


### Pre-processors for UAs/UIs
In case of the presence of a pre-processor for the UA/UI, please provide details on how to use:
* Go To  Preprocessor folder
* Copy files inside input (location of files to be processed) folder
* Double click on launch.bat, batch file and look for correct execution in Windows Console
* Pre-processed files will be generated in Output folder. Check for output results, it mainly consists of object definitions
* Copy the entire Output folder to Source folder for Packaging

The ‘go.bat’ file contains some parameters that are listed below:

| Parameter   | Description   | Comment |
| ------------- | ----------------- |  ------------------ |
| Input directory   | Location of files to be processed   | Suggested to   leave as is and put the to be processed files here   |
| Output directory   | Location of   processed files   | Suggested to leave as is and copy/paste the processed file to the Cast source code directory   |
| Report file   | Name of the report file   | Always located in the pre-processor directory. One can change the name of the report   |
| Source code type   | Type of source code to be processed   | Can be either ADABAS or NATURAL   |
| Source code   origin    | Origin of source code; potential values can be MAINFRAME, WINDOWS or UNIX   | To describe   where the source code originates from   |

### Note for version 3.0.3 on
It is no more needed to run the preprocessor separately, since it is called by CAST-MS before any UA analysis.
The existing preprocessor executable has been removed and replaced by a Powershell script that prepares the Natural/ADABAS sources for UA code scan.

### Analyzing source code of specific technology
No additional information is available

## 4.4 Documentation History
No additional information is available

# 5. What results can be expected
Once the analysis/snapshot generation has completed. The following objects, links will be available in CAST Enlighten/TCC.

## 5.1 Outputs
Once the analysis/snapshot generation has completed, you can view the results in the normal manner. After analysis, you should get the list of all object types in module section. The following objects will be displayed in CAST Enlighten and CAST Imaging:

<a name="objects"></a>
### List of custom objects

| ID          | icon     | Custom object type    | 
| ------------|:--------:|:----------------------|
| 1100019 |  <img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.natural.adabas/master/AdabasFile.ico" alt="Program" width="32" height="32">   | Adabas File     |
| 1100018 |  <img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.natural.adabas/master/AdabasView.ICO" alt="Program" width="32" height="32">   | Adabas View     |
| 1100024 |  <img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.natural.adabas/master/AdabasConceptualFile.ICO" alt="Program" width="32" height="32">   | Adabas ConceptualFile     |
| 1100025 |  <img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.natural.adabas/master/NaturalDDM.ICO" alt="Program" width="32" height="32">   | Natural DDM    |
| 1100006 |  <img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.natural.adabas/master/NaturalCopyBook.ICO" alt="Program" width="32" height="32">   | Natural CopyBook   |
| 1100007 |  <img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.natural.adabas/master/NaturalExternalSubroutine.ICO" alt="Program" width="32" height="32">   | Natural External Subroutine   |
| 1100008 |  <img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.natural.adabas/master/NaturalHelperSubroutine.ICO" alt="Program" width="32" height="32">   | Natural Helper Subroutine   |
| 1100012 |  <img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.natural.adabas/master/NaturalMap.ICO" alt="Program" width="32" height="32">   | Natural Map   |
| 1100009 |  <img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.natural.adabas/master/NaturalGlobalDataArea.ICO" alt="Program" width="32" height="32">   | Natural Global DataArea   |
| 1100010 |  <img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.natural.adabas/master/NaturalLocalDataArea.ICO" alt="Program" width="32" height="32">   | Natural Local DataArea   |
| 1100011 |  <img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.natural.adabas/master/NaturalParameterDataArea.ICO" alt="Program" width="32" height="32">   | Natural Parameter DataArea   |
| 1100021 |  <img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.natural.adabas/master/NaturalBatchProgram.ICO" alt="Program" width="32" height="32">   | Natural Batch Program    |
| 1100004 |  <img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.natural.adabas/master/NaturalProgram.ICO" alt="Program" width="32" height="32">   | Natural Program   |
| 1100005 |  <img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.natural.adabas/master/NaturalSubProgram.ICO" alt="Program" width="32" height="32">   | Natural SubProgram   |
| 1100016 |  <img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.natural.adabas/master/NaturalSubroutine.ICO" alt="Program" width="32" height="32">   | Natural Subroutine   |
| 1100017 |  <img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.natural.adabas/master/NaturalView.ICO" alt="Program" width="32" height="32">   | Natural View   |
| 1100022 |  <img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.natural.adabas/master/NaturalErrorRoutine.ICO" alt="Program" width="32" height="32">   | Natural Error Routine   |


This translates to the following in CAST Enlighten:

## 5.3 Links

![Visio diagram (caution : old release of the metamodel)](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.natural.adabas/master/Natural%20-%20Adabas%20Visio%20diagram%20v1.3.png)

## 5.4 Quality Rules

| XXX   | 61001: Architecture - Multi-Layers and Data Access   |
| ------------- | ----------------- |  
| 6000100   | Natural: Avoid Natural View in Program directly referencing Adabas File   |
| 6000102   | Natural: Avoid Programs using a MAP while access Adabas via a Natural View   |
| 6000104   | Natural: Avoid Nested Programs using a MAP while access Adabas via a Natural View   |

| XXX   | 61013: Architecture - Object-level Dependencies   |
| ------------- | ----------------- |  
| 6000120   | Natural: Avoid Programs with a high Fan-out   |
| 6000122   | Natural: Avoid Programs with a high Fan-in   |
| 6000124   | Natural: Avoid Nested Programs with a high Fan-out   |
| 6000126   | Natural: Avoid Nested Programs with a high Fan-in   |
| 6000128   | Natural: Avoid Nested Programs referring to a Parameter Data Area not in the same application based on naming convention   |
| 6000130   | Natural: Avoid Nested Programs referring to a Parameter Data Area not using the PARAMETER USING statement   | 6000132   | Natural: Avoid Nested Programs referring to a Local Data Area not in the same application based on naming convention   |

| XXX   | 61009: Complexity - Algorithmic and Control Structure Complexity   |
| ------------- | ----------------- |  
| 6000180   | Natural: Avoid Programs with High Cyclomatic Complexity   |
| 6000182   | Natural: Avoid Nested Programs with High Cyclomatic Complexity   |
| 6000184   | Natural: Avoid Batch Programs with High Cyclomatic Complexity   |
| 6000190   | Natural: Avoid Programs using Parameter Data Areas with too many parameters   |
| 6000192   | Natural: Avoid Nested Programs using Parameter Data Areas with too many parameters   |

| XXX   | 61027: Dead code (static)   |
| ------------- | ----------------- |  
| 6000320   | Natural: Avoid unreferenced Programs   |
| 6000322   | Natural: Avoid unreferenced Nested Programs   |
| 6000324   | Natural: Avoid unreferenced Local Data Areas   |
| 6000326   | Natural: Avoid unreferenced Parameter Data Areas   |
| 6000328   | Natural: Avoid unreferenced Global Data Areas   |
| 6000330   | Natural: Avoid unreferenced Maps   |
| 6000332   | Natural: Avoid unreferenced Helper Routines   |
| 6000334   | Natural: Avoid unreferenced Copybooks   |
| 6000336   | Natural: Avoid unreferenced Natural Views   |
| 6000338   | Natural: Avoid unreferenced Adabas Views   |
| 6000340   | Natural: Avoid unreferenced Adabas Files   |
| 6000342   | Natural: Avoid unreferenced Batch Programs   |
| 6000344   | Natural: Avoid Programs with unreferenced Subroutines   |
| 6000346   | Natural: Avoid Nested Programs with unreferenced Subroutines   |

| XXX   | 61017: Documentation - Naming Convention Conformity   |
| ------------- | ----------------- | 
| 6000360   | Natural: Program name must be XXXPSSSS and no longer than 8 characters   |
| 6000362   | Natural: Nested Program name must be XXXNSSSS and no longer than 8 characters   |
| 6000364   | Natural: Copy code name must be XXXCSSSS and no longer than 8 characters   |
| 6000366   | Natural: Global Data Area name must be XXXGSSSS and no longer than 8 characters   |
| 6000368   | Natural: Local Data Area name must be XXXLSSSS and no longer than 8 characters   |
| 6000370   | Natural: Parameter Data Area name must be XXXASSSS and no longer than 8 characters   |
| 6000372   | Natural: Batch Program name must be XXXBSSSS and no longer than 8 characters   |
| 6000374   | Natural: Map name must be XXXMSSSS and no longer than 8 characters   |
| 6000376   | Natural: External Subroutine name must be XXXSSSSS and no longer than 8 characters   |
| 6000378   | Natural: Helper Routine name must be XXXHSSSS and no longer than 8 characters   |

| XXX   | 61006: Documentation - Style Conformity   |
| ------------- | ----------------- | 
| 6000460   | Natural: Avoid code lines longer than 80 characters in Programs   |
| 6000462   | Natural: Avoid code lines longer than 80 characters in Nested Programs   |
| 6000464   | Natural: Avoid code lines longer than 80 characters in Batch Programs   |

|    | 61028: Documentation - Volume of Comments   |
| ------------- | ----------------- | 
| 6000510   | Natural: Avoid undocumented Programs   |
| 6000512   | Natural: Avoid Programs with a low comment/code ratio   |
| 6000514   | Natural: Avoid undocumented Nested Programs   |
| 6000516   | Natural: Avoid Nested Programs with a low comment/code ratio   |
| 6000522   | Natural: Avoid undocumented Batch Programs   |
| 6000524   | Natural: Avoid Batch Programs with a low comment/code ratio   |

|    | 61018: Efficiency - Memory, Network and Disk Space Management   |
| ------------- | ----------------- | 
| 6000540   | Natural: Avoid Programs using WHERE statement in Read operation   |
| 6000542   | Natural: Avoid Nested Programs using WHERE statement in Read operation   |
| 6000544   | Natural: Avoid Batch Programs using WHERE statement in Read operation   |
| 6000548   | Natural: Avoid using WITH LIMIT(xx) in Programs   |
| 6000550   | Natural: Avoid using WITH LIMIT(xx) in Nested Programs   |
| 6000552   | Natural: Avoid using WITH LIMIT(xx) in Batch Programs   |
| 6000554   | Natural: Prefer Programs using Select operations on Natural view using a limit   |
| 6000556   | Natural: Prefer Nested Programs using Select operations on Natural view using a limit   |
| 6000558   | Natural: Prefer Batch Programs using Select operations on Natural view using a limit   |
| 6000560   | Natural: Avoid Programs using plain UPDATE statement   |
| 6000562   | Natural: Avoid Nested Programs using plain UPDATE statement   |
| 6000564   | Natural: Avoid Batch Programs using plain UPDATE statement   |

|    | 61014: Programming Practices - Error and Exception Handling   |
| ------------- | ----------------- | 
| 6000580   | Natural: Avoid Programs not declaring the ON ERROR clause   |
| 6000584   | Natural: Avoid Batch Programs not declaring the ON ERROR clause   |
| 6000586   | Natural: Avoid not processing the default handling in a Switch Statement in Programs   |
| 6000588   | Natural: Avoid not processing the default handling in a Switch Statement in Nested Programs   |
| 6000590   | Natural: Avoid not processing the default handling in a Switch Statement in Batch Programs   |
| 6000592   | Natural: Avoid empty ON ERROR clauses in Programs   |
| 6000596   | Natural: Avoid empty ON ERROR clauses in Batch Programs   |
| 6000598   | Natural: Avoid Programs using STOP and TERMINATE   |
| 6000600   | Natural: Avoid Nested Programs using STOP and TERMINATE   |
| 6000602   | Natural: Avoid Batch Programs using STOP and TERMINATE   |

|    | 61024: Programming Practices - Structuredness   |
| ------------- | ----------------- | 
| 6000720   | Natural: Avoid Programs in REPORTING mode   |
| 6000722   | Natural: Avoid Nested Programs in REPORTING mode   |
| 6000724   | Natural: Avoid Batch Programs in REPORTING mode   |
| 6000726   | Natural: Avoid Programs using IGNORE statement   |
| 6000728   | Natural: Avoid Nested Programs using IGNORE statement   |
| 6000730   | Natural: Avoid Batch Programs using IGNORE statement   |
| 6000732   | Natural: Avoid Programs using MOVE BY NAME   |
| 6000734   | Natural: Avoid Nested Programs using MOVE BY NAME   |
| 6000736   | Natural: Avoid Batch Programs using MOVE BY NAME   |
| 6000738   | Natural: Avoid Programs using SORT   |
| 6000740   | Natural: Avoid Nested Programs using SORT   |
| 6000742   | Natural: Avoid Batch Programs using SORT   |

|    | 61022: Volume - Number of Components   |
| ------------- | ----------------- | 
| 6000860   | Natural: Avoid Program with too many Subroutines   |
| 6000862   | Natural: Avoid Nested Program with too many Subroutines   |
| 6000864   | Natural: Avoid Batch Program with too many Subroutines   |
| 6000866   | Natural: Avoid Parameter Data Areas with more than two level 1 structures   |
| 6000868   | Natural: Avoid Parameter Data Areas with too many parameters   |

|    | 61023: Volume - Number of LOC   |
| ------------- | ----------------- | 
| 6000880   | Natural: Avoid Programs with too many Lines of Code   |
| 6000882   | Natural: Avoid Nested Programs with too many Lines of Code   |
| 6000884   | Natural: Avoid Batch Programs with too many Lines of Code   |

# 6. Known Limitations
Nothing Specific

## 6.1 Limitations

## 6.1.1 Integration with AIP Console

Console automatically creates analysis Unit for Natural technology. No manual action is requried.

## 6.2 Possible Evolutions
Please list below the next features expected in the next version of the Extension.

|    |    |
| ------------- | ----------------- | 
| 6000100   | Natural: Avoid Natural View in Program directly referencing Adabas File   |
| 6000102   | Natural: Avoid Programs using a MAP while access Adabas via a Natural View   |
| 6000104   | Natural: Avoid Nested Programs using a MAP while access Adabas via a Natural View   |

# 7. Components Present in the Package
The following list indicates all the elements/components of the technical package.
* NaturalMetaModel.xml: This file contains information that the Universal Analyzer uses when analyzing the source code of your language - this includes:
  * Object definition (what objects will be identified, will they be stored in the CAST Analysis Service, can they be displayed in CAST Enlighten…)
  * Link definition (what links will be identified, will they be stored in the CAST Analysis Service, can they be displayed in CAST Enlighten…)
* NatrualLanguagePattern.xml: This file contains the information about how to actually analyze the language. To define how to analyze a language, you need to define the following elements in the file:
  * Where the language starts/stops in a file; useful when several languages are mixed together in a file
  * How comments are defined
  * How strings are defined
  * All the reserved keywords
  * All types of objects and the patterns used to find these objects in the source code
  * Embedded SQL (if it exists) start and end tags
  * NaturalInformationTracking.xml: This file is used to reduce the number of incorrect links that may be detected when you run the CAST Universal Analyzer on your newly defined language. i.e. it allows you to refine the link search scope 

# 8. Version of Documentation Used
Version 2.1 of "Extension - Template description page" is used for this document.

