Welcome to the ASCRSM Standard Software Sustainability Extension wiki!

>Target audience: This document is to be used in the use of Extension made available by the Community of CAST Users "Natural Adabas Extension" by IT professionals experienced in operating CAST AIP platform for Application analysis (for AI Admins that need to analyze applications which use BIRT Report Files).

***

>Warning: Extension described in this document is delivered as-is. This Extension is made available by CAST User Community. This Extension is governed by Open Source License. Please consider all necessary steps to validate and to test this Extension in your environment before using it in production.

# 1. Description
This extension implements the OMG ASCRSM Standard Software Sustainability compliance indexes. The Extension should be used in the following situation:
when an ASCRSM-based software sustainability standard compliance measurement is needed for the application. This is an evolution of standard Green IT index toward a precise standard, that is going to became part of ISO 5055.

## 1.1 Version
* Version 1.2.9
  * Date: September 2026
  * Key notes: Corrected the malformed package

* Version 1.2.8
  * Date: August 2026
  * Key notes: Aligned to ISO 5055-3 and new SQL script core execution rules

* Version 1.2.7
  * Date: April 2025
  * Key notes: DES report generator optimization, tile examples

* Version 1.2.5
  * Date: March 2025
  * Key notes: Include full automatic DES report generator

* Version 1.2.2
  * Date: February 2025
  * Key notes: Includes Digital Energy Score (DES)

* Version 1.2.1
  * Date: June 2024
  * Key notes: Current published version. Debug for AUTO mode.

* Version 1.2.0
  * Date: June 2024
  * Key notes: Automatic effort mode and local parameters.

* Version 1.1.2
  * Date: June 2024
  * Key notes: Current published version. Debug for non-blocking issue.

* Version 1.1.1
  * Date: May 2024
  * Key notes: Debug for non-blocking issue.

* Version 1.1.0
  * Date: May 2024
  * Key notes: Workaround for consolidation issue.

* Version: 1.0.2
  * Date: May 2024.

Previous versions, or unlisted versions, were bugged (do not use them).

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

Furthermore, in order to access DES visualization tile, versions from 2.13.1 of Healt/Health-Engineering dashboards are required.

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
Extension can be installed through these alternative procedures:
* Use Console extension configuration (global and application-specific)
  * Extension can be selected from avaliable resources, as any other extension
* Use Extension Downloader and Server Manager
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

The extension contains template example for tiles, in “Dashboard” subfolder located either in extension package or in extension folder when installed..

Also, extension is provided with a report post-processor and ReportGenerator templates, which permit the automatic generation of Digital Energy Score / ASCRSM Compliance reports. 
The usage strategy starts from a report generated by the CAST Report Generator utility. Please see the documentation here: 

https://doc.castsoftware.com/export/DOCCOM/CAST+Report+Generator

The utility must be run using one of the specific report templates provided with the extension. Then, the result must be post-processed by an utility provided with the extension, in order to complete all the information.

Reports templates are located in the extension package (or in the extension folder, when it is installed), specifically in the following subfolders:

* **\Report\Template_One-Pager.docx** This produces a one-pager report document
* **\Report\Template_Full.docx**     This produces a detailed compliance report

In order to generate final DES reports, the following steps must be followed:


1. Feed CAST Report Generator with one of the two templates above. Please see CAST Report Generator documentation, about how to use report templates.
2. Post process the result with the .NET Core application DESRepGen. This utility can be found in the extension package (or in the extension folder, when installed), in the **\Report\DESRepGen** subfolder. Command line is as follows:


  a. For Windows environments:


     DESRepGen.exe  [--LogPath 'Path to log folder']
                    --LISAPath 'Path to LISA folder'
                    --AppName 'Application name'
                    --InputReportPath 'Full path of report to be post-processed'


   b. For Linux environments (with .NET Core installed):


      dotnet DESRepGen.dll [--LogPath 'Path to log folder']
                           --LISAPath 'Path to LISA folder'
                           --AppName 'Application name'
                           --InputReportPath 'Full path of report to be post-processed'


If LogPath is not specified, then logging will be sent to terminal screen.

Here you can find an example, using Report Generator CLI (ver. ≥ 1.13.0):

-- Generate base report (output_report.docx) using CAST Report Generator and DES One-Pager template:


     "C:\Program Files\Cast\ReportGenerator 1.27.0\CastReporting.Console.Core.exe" -webservice http://localhost:8080/HE/rest -username admin -password admin -application BIOGPT -template "C:\CASTMS\STAGING\Test\Template_One-Pager.docx" -file "C:\CASTMS\STAGING\Test\output_report.docx"

-- Post-Process generated report:


     DESRepGen.exe --LogPath "C:\CASTMS\STAGING\Test" --LISAPath "C:\CASTMS\Storage\LISA" --AppName BIOGPT --InputReportPath "C:\CASTMS\STAGING\Test\output_report.docx"


### Improvement margin
The estimated energy consumption reduction percentage (improvement margin) is computed using the following formula:

**ASCRSM_GEARING * (max-kpi)/max**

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

* ASCRSM_GFC_A1 = 1.0
* ASCRSM_GFC_B1 = 0.0
* ASCRSM_GFC_TH1 = 0.5

**Second linear part**

* ASCRSM_GFC_A2 = 0.6667
* ASCRSM_GFC_B2 = 0.1667
* ASCRSM_GFC_TH2 = 0.8

**Third linear part**

* ASCRSM_GFC_A3 = 1.5
* ASCRSM_GFC_B3 = -0.5

<img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.ASCRSM/master/GraphCompliance.png" alt="Compliance graph">

**Estimated effort**

It is possible to select one out of three different models, to evaluate the estimated effort (in man-days) to get to 100% of ASCRSM index compliance:

1. **Basic model**

Uses the same approach of OMG Technical Debt, that is the effort is the flat sum of each OMG contribution for each violation.

2. **Weighted model**

This is a variant of the basic model, where the effort is evaluated for each artifact with the following formula:

**maxEff + (nViol - 1) * avgEff * avgEff/maxEff**

where **maxEff** is the maximum value of violation OMG Tech Debt effort, considering all violations for the artifact; **nViol** is the total number of violations for the artifact; avgEff is the average value of violation OMG effort, considering all violations for the artifact.
Then, the resulting value is compared with the estimated IFPUG creation effort for that artifact: if it is lower, than such IFPUG effort is used for the effort, overriding the previous. Estimated IFPUG creation effort is evaluated as follows: 

**loc/(IFPUG_GEARING * IFPUG_FPTOEFFORT)**

Where **loc** is the lines of code for the artifact,  **IFPUG_GEARING** is an average LoC-to-AFP gearing factor (default: 80), **IFPUG_FPTOEFFORT** is an average FP-to-Effort (m/days) ratio (default: 0.58). These parameters can be tuned by editing the file _parameters.xml_ (see below).

3. **Balanced model**

This is the default effort evaluation algorithm. The ideas at its core are: 
* not all artifacts have a LoC value, but they might have violations; 
* the overall violation remediation effort for a file must not exceed the effort to re-write such file; 
* If there are N violations of the same type in a file, the overall remediation effort is less than the single violation remediation effort times N. So, the algorithm proceeds detecting all violations for each file, then it evaluates a violation remediation as follows: for each type of violation V, which might occur more than once in the file, the effort contribution will be:

**EFF_OVERLOAD * (violEffort + (nViol - 1) * violEffort * ASCRSM_VIOL_CONTRIB_RATIO)**

Where **violEffort** is the OMG Tech Debt effort for the violation V, **nViol** is the number of violations V in the file, **ASCRSM_VIOL_CONTRIB_RATIO** is a gearing factor (default: 0.8), **EFF_OVERLOAD** is a coefficient taking in consideration the analysis effort (default: 2.0). Parameters can be tuned in _parameters.xml_ (see below) file).
For each file, all effort contribution from each violation type is summed. If the result is bigger than the estimated IFPUG creation effort for the file (see above), then this last value overrides and it’s used as result. 
It is possible to select the algorithm by means of ASCRSM_EFFORT_MODE parameter in parameters.xml (see below) extension file:

* **ASCRSM_EFFORT_MODE_BASIC** (value 1)	Uses the same criteria as OMG tech debt.
* **ASCRSM_EFFORT_MODE_WEIGHTED** (value 2)	Uses the weighted OMG tech debt strategy (this is the default).
* **ASCRSM_EFFORT_MODE_BALANCED** (value 3)	Computes the effort by file, always below the file rewriting effort.
* **ASCRSM_EFFORT_MODE_AUTO** (value 4)	Automatic selection (see below).

All methods 1, 2 and 3 are anyway computed, but only the selected one will affect business criteria. The other values are only listed in log files (post snapshot), for comparison purposes.

**WARNING** : _If the effort computed through WEIGHTED or BALANCED method is zero, then by default the BASIC method is applied_.

The last method **ASCRSM_EFFORT_MODE_AUTO** considers all the 3 values from above methods, then compares results with a threshold computed with the following formula:

**techDebtDays * ASCRSM_RATIO_TO_DEBT**

where **techDebtDays** is the OMG Technical debt measure (ID 1062020) converted in man/days, and **ASCRSM_RATIO_TO_DEBT** is a gearing factor (default 0.05). The algorithm then chooses the method that produce the value which is closest to the threshold.


**Model parameters, local and global configuration**

The above mentioned configuration file _parameters.xml_ sets defaults for evaluation model parameters, namely those parameters are used for all applications using the extension.
As an alternative, local parameters values (stored in central schema) can be used for each application, using a special parameter table which is designed for the purpose. The script **ManageSupportTables.ps1**, located in extension's Tools folder, and described below, can be used to activate that mode: if **setEffortMode** or **setImprovementMode** are used, then the local configuration overrides the configuration file, for a specific central schema.

### Digital Energy Score

<img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.ASCRSM/master/DES.png" alt="Compliance graph">

The extension includes also some features to implement the Digital Energy Score (DES) categorization.
Digital Energy Score is a categorization proposal for the software sustainability ranking of applications. The idea takes inspiration from the "Energy Label", mandatory in Europe since 2021 for all consumer electrical appliances and electrical / electronic equipment, which aims to classify products according to their electricity consumption, in order to orient the market towards increasingly energy-sustainable products.

All related documentation can be found in the following file:

\Doc\DES Details and Usage.pdf

### Templates

The folder

\Dashboards

Contains some templates that helps with showing ASCRSM indexes on Health and Engineering dashboards.

The folder

\Reports

Contains report templates for DES categorization.


## 4.2 Analysis Strategy
Nothing specific

## 4.3 Extension of Technology Coverage, with UA/UI
Nothing specific

## 4.4 Documentation History
Nothing specific

# 5. What results can be expected
The three business criteria values are available in snapshots data, do be treated as any other BC.

# 6. Known Limitations and Issues
Since saving and effort BC are computed after the snapshot, when a consolidation is executed (for instance when a snapshot other than the last is deleted) their values are reset to the default (which is the ASCRSM index value), for all the snapshots.
To avoid this, a KPI backup table in central schema is maintained by the extension ( **ascrsm_metric_register** ), updated at any snapshot with latest values. Also, another table ( **ascrsm_model_parameters** ) stores the algorithms’ configuration values.
So, there is always a way to restore all KPI values for ID 2583002 and ID 2583004 BCs (2583000 has no issues, since it is a standard compliance BC) after a consolidation.

In extension's Tools folder there are some scripts that might help:

**HealthDashboardAlign.ps1**

_Usage_ : `HealthDashboardAlign.ps1 <cast home path> <css address> <css port> <css user> <css pwd> <measure schema> <central schema>`

This must be used after maintenance activities, to re-align central with measure schema. It creates a log in the local folder.


**ManageSupportTables.ps1**

_Usage_: `ManageSupportTables.ps1 <css address> <css port> <css user> <css password> <operation>`

Where `operation` can be:
  * `createTable`:		creates the ascrsm_metric_register table
  * `regenerateTable`:		regenerates the ascrsm_metric_register table
  * `restoreSnapshots`:		restores snapshot values from ascrsm_metric_register table
  * `setEffortMode`:		Sets the effort computation mode for the application (possible values: BASIC, WEIGHTED, BALANCED, AUTO)
  * `setImprovementMode`:	Sets the improvement computation mode for the application (possible values: GRADE, COMPLIANCE)


This **can be used** to initially fill the ascrsm_metric_register if other snapshot with ASCRSM data is present in central. Extension installation (upgrade mode) should automatically do this task, but in case of maintenance it might be useful.

As well, it **can be used** to set local (for an application only) values for effort and/or improvement computation models.

This **must be used** for maintenance purpose and mostly after a consolidation, to restore snapshots’ ASCRSM data. The extension requires psycopg2-binary Python library installed on the system)

The operations **setEffortMode** and **setImprovementMode** are used to activate the application specific algorithm modes (overriding global parameter file).

**WARNING** : _Above scripts require both Powershell (latest) and Python (latest) installed on the system. For Python, you can simply add the path of CAST third-parties version of Python into the system path_.


## 6.1 Constraints

The extension requires the following extensions to work:
* com.castsoftware.omg-ascqm-index version 20221011.0.0-funcrel or above
* com.castsoftware.omg-atdm version 2.0.2-funcrel or above
These constraints are declared in package file descriptor. 

# 7. Components Present in the Package
* _ASCRSM_CustomMetrics.xml_ : this file contains the definition of the three additional business criteria explained above.
* _Dashboards folder_ : this folder contains example of json chunks to show tiles in dashboards for displaying the measures.
* _parameters.xml_ : In utility.py there are the default values for operating modes and computation tuning, but they are overridden if file parameters.xml exists in extension folder home. This can be modified to change default values for flags and gearing factors. Here is the default content:

`<?xml version="1.0"?>`<br>
`   <data>`<br>
`       <parameter name="ASCRSM_EFFORT_MODE">`<br>
`           <value>2</value>`<br>
`       </parameter>`<br>
`       <parameter name="ASCRSM_SAVING_MODE">`<br>
`           <value>2</value>`<br>
`       </parameter>`<br>
`       <parameter name="ASCRSM_GEARING">`<br>
`           <value>1.0</value>`<br>
`       </parameter>`<br>
`       <parameter name="IFPUG_GEARING">`<br>
`           <value>80.0</value>`<br>
`       </parameter>`<br>
`       <parameter name="IFPUG_FPTOEFFORT">`<br>
`           <value>0.58</value>`<br>
`       </parameter>`<br>
`       <parameter name="ASCRSM_VIOL_CONTRIB_RATIO">`<br>
`           <value>0.3</value>`<br>
`       </parameter>`<br>
`       <parameter name="EFF_OVERLOAD">`<br>
`           <value>1.0</value>`<br>
`       </parameter>`<br>
`   </data>`

To avoid introducing issues in extension, it is recommended to use this file instead of modifying the Python code.

# 8. Version of Documentation Used
Version 2.1 of "Extension - Template description page" is used for this document.


