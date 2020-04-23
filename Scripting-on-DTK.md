DTK is able to execute scripts, this makes it a very powerful tool for the industrialization of processes. DTK interprets its own scripting language.  
  

*   **Each line can contain one instruction.**  
      
    
*   The **SOURCE** and **TARGET** keywords refer to the sandboxes you have selected in the fields in the Retrieve and Deploy windows. There are instructions that are oriented to an environment, if you put SOURCE in the instruction, it will be to the environment that is selected in the Source field.  
      
    
*   All fields <file\_name> or <file> will search in the current workspace. If the file is inside a folder, this field accepts route input: Example: _CustomSettingsMigration\\CustomsettingsMigration.csv_  
      
    
*   If the script is going to be included as Pre Script or Post Script and used in a Deploy from GIT then it can reference the repository root folder with **{gitroot}.** Example: _{gitroot}CustomSettingsMigration\\CustomsettingsMigration.csv_  
      
    
*   Some instrucctions needs keywords along them so they can be identified by DTK this works will be in CAPS. We will name the variables as <variable\_name> so you can distinguish them from keywords.  
      
    
*   Script lines can be commented using "--" and DTK will ignore them

  

  

The available instructions are the following:

**1. File processing:**
-----------------------

  
**REPLACE:**
---------------

The purpose of this instruction is to replace information from column <replace\_column> of <replace\_file> with information from column <replace\_column> of <target\_compare\_file>, but only when <replace column> of <replace\_file> and <source\_compare\_file> match, and <match\_column> of <source\_compare\_file> and <target\_compare\_file> match as well.

  

**Replace structure**

FILE|REPLACE|<replace\_file>|<source\_compare\_file|<target\_compare\_file>|<replace\_column>|<match\_column>

  

  

Tip

This instruction also accepts multiple <match\_column> parameter with "+", for example:

FILE|REPLACE|<replace\_file>|<source\_compare\_file|<target\_compare\_file>|<replace\_column>|**Id+Name**

Being that <match\_column> a concatenation of those 2 columns.

  

It may seem a little complex, but for that we will give an applied example:

  

_The development team has finished and we want to deploy the improvements we have in the Config environment to the QA environment so that the QA team can test them._

_The changes are Custom Settings so we need to export the Custom Settings from Config and Import them into QA._

_We can see that some Custom Settings refer to "Ids" and in Salesforce each environment has its own Ids. For config Custom Settings to work in QA we have to change those Config references to QA references._

<replace\_file>

CustomSettingsMigration.csv

(Custom Setting extraction from Config)

  

<source\_compare\_file>

ProfileSource.csv

(Profile Object extraction from CONFIG)

  

<target\_compare\_file>

ProfileTarget.csv

(Profile Object extraction from QA)

CustomSettingName

ProfileId

Is\_Active

Is\_Editable

  

ProfileName

ProfileId

  

ProfileName

ProfileId

OCE\_\_ActivityHistoryUserObjectSelection\_\_c

**a1N0E000000UxlSUAS**

Yes

No

  

**IQVIA\_REP**

**a1N0E000000UxlSUAR**

  

**IQVIA\_REP**

**0051r000007n44xAAA**

OCE\_\_ActivityHistoryUserObjectSelection\_\_c

**a1N0E000000UxlSUAR**

No

No

  

**IQVIA\_DM**

**a1N0E000000UxlSUAS**

  

**IQVIA\_DM**

**0051r000007n44xAAB**

_If we launch this instrucction:_

**REPLACE Example Scriptline**

FILE|REPLACE|CustomSettingsMigration.csv|ProfileSource.csv|ProfileTarget.csv|ProfileId|ProfileName

_It will replace those QA Ids in the CustomSettingsMigration file:_

<replace\_file>

CustomSettingsMigration.csv

(Custom Settings extraction ready to be imported in QA)

CustomSettingName

ProfileId

Is\_Active

Is\_Editable

OCE\_\_ActivityHistoryUserObjectSelection\_\_c

**0051r000007n44xAAA**

Yes

No

OCE\_\_ActivityHistoryUserObjectSelection\_\_c

**0051r000007n44xAAB**

No

No

  

_The file is now ready for deploy in the QA environment._

  

**COPY:**
---------

The purpose of this instruction is to copy from column <source\_column> of <source\_compare\_file> to column <target\_column> of <result\_file>, but only when <match\_column> of <source\_compare\_file> and <target\_compare\_file> match. <result\_file> will be an "updated" <target\_compare\_file> with the copied data from <source\_compare\_file>

  

**Copy Structure**

FILE|COPY|<result\_file>|<source\_compare\_file>|<target\_compare\_file>|<source\_column>|<target\_column>|<match\_column>

result\_file

<result\_file> **can exist or not**, it will be created as a copy of <target\_compare\_file> with the updated copied values

Tip

This instruction also accepts multiple <match\_column> and <source\_column> parameter with "+", for example:

FILE|COPY|<result\_file>|<source\_compare\_file>|<target\_compare\_file>|**Name+Type**|<target\_column>|**Id+ProfileId**

This will copy the contents of Name & Type concatenated into rows where the Id and the ProfileId matches at the same time.

It may seem a little complex, but for that we will give an applied example:

  

_The development want to update the OCE\_\_Product\_\_C object data with external ids in their environment, so the management of data is easier and cross-environments.  
_

_OCE\_\_UniqueIntegrationId\_\_C is empty and is the field they want to update with some value. They are thinking that it would be nice that this external id is generated based on a concatenation of the Name and the OCE\_\_ProductCode\_\_c  
_

_They extract with this query a csv file containing Product fields. We will call the csv file  
_

  

SELECT Id, Name, OCE\_\_ProductCode\_\_c, OCE\_\_UniqueIntegrationId\_\_c FROM OCE\_\_Product\_\_C

  

_In this example case <**source\_compare\_file**\> and <**target\_compare\_file**\> will be the same, because we can get all the info we need from the same object._

<result\_file> 

  

Product.csv

(can exists, or be created on execution)

  

<source\_compare\_file>

ProductExtract.csv

(Names extraction from CONFIG)

  

<target\_compare\_file>

ProductExtract.csv

(Profile Object extraction from QA)

Name

OCE\_\_ProductCode\_\_c

OCE\_\_UniqueIntegrationId\_\_C

  

Id <match\_field>

Name

<source\_column>

OCE\_\_ProductCode\_\_c

<source\_column>

OCE\_\_UniqueIntegrationId\_\_C

  

Id

<match\_field>

Name

OCE\_\_ProductCode\_\_c

OCE\_\_UniqueIntegrationId\_\_C

<target\_column>  

POLUTIL

P23

  

  

**52342431**

**POLUTIL**

**P23**

  

  

**52342431**

POLUTIL

P23

  

XENOMORPHINE

X17

  

  

**54311234**

**XENOMORPHINE**

**X17**

  

  

**54311234**

XENOMORPHINE

X17

  

_If we launch this script line:_

**COPY Example Scriptline**

FILE|COPY|Product.csv|ProductExtract.csv|ProductExtract.csv|Name+OCE\_\_ProductCode\_\_c|OCE\_\_UniqueIntegrationID\_\_c|Id

_The <result\_file> after execution appears as:_

<result\_file>

Product.csv

(can exists, or be created on execution)

Name

OCE\_\_ProductCode\_\_c

OCE\_\_UniqueIntegrationId\_\_C

POLUTIL

P23

**POLUTIL\_P23**

XENOMORPHINE

X17

**XENOMORPHINE\_X17**

  

_The file is updated with an external Id now._

  

**2\. Data Processing:**
------------------------

**SOQLQUERY:**
--------------

The purpose of this instruction is to query a Salesforce environment and copy that data into a csv file.

This queries have to be in Salesforce SOQL language, and it is susceptible to it's limitations. More information can be found here: [SOQL Documentation](https://developer.salesforce.com/docs/atlas.en-us.soql_sosl.meta/soql_sosl/)

  

Format will be delimited by comma, with double quotes when it is necesary.

  

**SOQLQUERY Structure**

SOURCE/TARGET|SOQLQUERY|<soql\_query>|<file\_name>

  

SOURCE/TARGET will determine the sandbox where the query will be executed.

  

result\_file

<soql\_query> has to be between double quotes.

  

An example would be the following:

_Dev team wants to extract OCE\_\_Rating\_\_c object to compare it to a file they are maintaining with the correct ratings._

  

**SOQLQUERY Example Scriptline**

SOURCE|SOQLQUERY|"select, Name, OCE\_\_FieldName\_\_c, OCE\_\_JsonData\_\_c, OCE\_\_JsonMetadata\_\_c, OCE\_\_Label\_\_c, OCE\_\_UniqueIntegrationID\_\_c from OCE\_\_Rating\_\_c"|Rating.csv

  

_After executing this scriptline a **Rating.csv** file will be created with this query data from SOURCE environment_

**BULKDELETE:**
---------------

ThIs instructions make possible the bulk delete of records in a Salesforce environment.

The file must be a CSV file with only one column: "Id".

**BULKDELETE Structure**

SOURCE/TARGET|BULKDELETE|<sobject\_name>|<file\_name>|<wait\_time>

<sobject\_name> should be filled with the complete sobject name.

<wait\_time> let's the user choose the time in minutes that console is going to wait for the process to finish. As the DTK scripting language is going to execute line by line we recommend introducing a time that would last longer than the estimate execution. As soon as the process is finished the console will unlock regardless of the resting waiting time, and will continue with the next execution.

  

Example BULKDELETE csv file:

Id

lñkfa091u32okjñlka

lkasjdf01po3kj4ñañ

oaksjd02lsldkfjañlk

a09dfjñ1lkdñalksdf

An example execution can be:

**BULKDELETE Example Scriptline**

TARGET|BULKDELETE|OCE\_\_CustomSettingsMigration\_\_c|CustomSettingsToDelete.csv|3

**BULKUPSERT:**
---------------

ThIs instruction make possible the bulk upsert of records in a Salesforce environment.

  

**BULKUPSERT Structure**

SOURCE/TARGET|BULKUPSERT|<sobject\_name>|<file\_name>|<id\_column>|<wait\_time>

<sobject\_name> should be filled with the complete sobject name.

<id\_column> the column name of the external ID.

<wait\_time> let's the user choose the time in minutes that console is going to wait for the process to finish. As the DTK scripting language is going to execute line by line we recommend introducing a time that would last longer than the estimate execution. As soon as the process is finished the console will unlock regardless of the resting waiting time, and will continue with the next execution.

  

Example BULKUPSERT csv file:

Id

Name

Type

OCE\_\_UniqueIntegrationId\_\_c

lñkfa091u32okjñlka

Test 1

A

TEST1

lkasjdf01po3kj4ñañ

Test 2

B

TEST2

oaksjd02lsldkfjañlk

Test 3

C

TEST3

a09dfjñ1lkdñalksdf

Test 4

D

TEST4

An example execution can be:

**BULKUPSERT Example Scriptline**

TARGET|BULKUPSERT|TestObject\_\_c|TestData.csv|OCE\_\_UniqueIntegrationId\_\_c|3

  

**RECORDCREATE / RECORDDELETE / RECORDUPDATE:**
-----------------------------------------------

Coming soon. Meanwhile BULKUPSERT & BULKDELETE can be used instead.

**3\. Other**
-------------

**APEXEXECUTE:**
----------------

ThIs instruction make possible the execution of apex code from a local file.

Apex executions will ocur sequencially.

**APEXEXECUTE Structure**

SOURCE/TARGET|APEXEXECUTE|<file>

An example execution**:  
**

**APEXEXECUTE Example Scriptline**

TARGET|APEXEXECUTE|{gitroot}apexscript\\AccountFilterScript.apex

**DEPLOYZIP:**
--------------

Coming soon.