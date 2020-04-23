DTK : DTK Premade Scripts  

1.  [DTK](index.html)
2.  [Deployment Tool Kit](Deployment-Tool-Kit_309660126.html)
3.  [Scripting on DTK](Scripting-on-DTK_309660166.html)

DTK : DTK Premade Scripts
=========================

/\*<!\[CDATA\[\*/ div.rbtoc1587642560356 {padding: 0px;} div.rbtoc1587642560356 ul {list-style: disc;margin-left: 0px;} div.rbtoc1587642560356 li {margin-left: 0px;padding-left: 0px;} /\*\]\]>\*/

*   [GIT Custom Settings Migration on Deploy:](#DTKPremadeScripts-GITCustomSettingsMigrationonDeploy:)
*   [Standalone Custom Settings Migration:](#DTKPremadeScripts-StandaloneCustomSettingsMigration:)
*   [Standalone Update UniqueIntegrationIds of Ratings:](#DTKPremadeScripts-StandaloneUpdateUniqueIntegrationIdsofRatings:)
*   [Account filters extraction](#DTKPremadeScripts-Accountfiltersextraction)
*   [Account filters integration](#DTKPremadeScripts-Accountfiltersintegration)
*   [Custom Script](#DTKPremadeScripts-CustomScript)
*   [Rename Picklist API/Values](#DTKPremadeScripts-RenamePicklistAPI/Values)

In this section you can find com scripts templates used for automatization of OCE releases tasks.

GIT Custom Settings Migration on Deploy:
----------------------------------------

This script can be added to the _**PostReleaseScript**._ It will deploy the Custom Settings contained in a CustomSettingsMigration.csv file in the GIT repository of the project.

TARGET refers to sandbox selected in dropdown.

SOURCE refers to sandbox written in Source textbox, if it's hidden it defaults to Config.

Before deploying the CustomSettingsMigration.csv file into the TARGET environment, this script will replace the "Ids" in the file searching SOURCE Ids, and replacing them with TARGET Ids.

CustomSettingsMigration.csv must be in csv comma separated format, with double quotes only when needed.

In case the route to the csv file changes, just update those references.

**GIT Custom Settings Migration**

SOURCE|SOQLQUERY|"select Id, Name from Profile"|ProfileSource.csv
TARGET|SOQLQUERY|"select Id, Name from Profile"|ProfileTarget.csv
SOURCE|SOQLQUERY|"select Id, Name from Organization"|OrganizationSource.csv
TARGET|SOQLQUERY|"select Id, Name from Organization"|OrganizationTarget.csv
SOURCE|SOQLQUERY|"select Id, DeveloperName, SobjectType from RecordType"|RecordTypeSource.csv
TARGET|SOQLQUERY|"select Id, DeveloperName, SobjectType from RecordType"|RecordTypeTarget.csv
TARGET|SOQLQUERY|"select Id from OCE\_\_CustomSettingsMigration\_\_c"|CustomSettingsToDelete.csv
TARGET|BULKDELETE|OCE\_\_CustomSettingsMigration\_\_c|CustomSettingsToDelete.csv|3
FILE|REPLACE|{gitroot}CustomSettingsMigration\\CustomsettingsMigration.csv|ProfileSource.csv|ProfileTarget.csv|Id|Name
FILE|REPLACE|{gitroot}CustomSettingsMigration\\CustomsettingsMigration.csv|OrganizationSource.csv|OrganizationTarget.csv|Id|Name
FILE|REPLACE|{gitroot}CustomSettingsMigration\\CustomsettingsMigration.csv|RecordTypeSource.csv|RecordTypeTarget.csv|Id|DeveloperName+SobjectType
TARGET|BULKUPSERT|OCE\_\_CustomSettingsMigration\_\_c|{gitroot}CustomSettingsMigration\\CustomSettingsMigration.csv

Step by step

1.  Query Profile, Organization and RecordType Ids from SOURCE and TARGET environments.
2.  Query TARGET CustomSettingsMigration table.
3.  Delete TARGET CustomSettingsMigration table using the csv file in (2).
4.  Replace SOURCE Ids with TARGET Ids in the CSV File from GIT, using as reference and matching info the one obtained in (1)
5.  Insert the CustomSettingsMigration csv into TARGET environment.

Standalone Custom Settings Migration:
-------------------------------------

This script is prepared to be used in the Script tab in DTK.

This script is just the same as GIT Custom Settings Migration but with a route pointing to the root folder of the workspace where DTK is working.

Before executing it, the file CustomSettingsMigration.csv must be added to the workspace, user can do that with the "File" browse button that is available on the window.

  

**Standalone Custom Settings Migration**

SOURCE|SOQLQUERY|"select Id, Name from Profile"|ProfileSource.csv
TARGET|SOQLQUERY|"select Id, Name from Profile"|ProfileTarget.csv
SOURCE|SOQLQUERY|"select Id, Name from Organization"|OrganizationSource.csv
TARGET|SOQLQUERY|"select Id, Name from Organization"|OrganizationTarget.csv
SOURCE|SOQLQUERY|"select Id, DeveloperName, SobjectType from RecordType"|RecordTypeSource.csv
TARGET|SOQLQUERY|"select Id, DeveloperName, SobjectType from RecordType"|RecordTypeTarget.csv
TARGET|SOQLQUERY|"select Id from OCE\_\_CustomSettingsMigration\_\_c"|CustomSettingsToDelete.csv
TARGET|BULKDELETE|OCE\_\_CustomSettingsMigration\_\_c|CustomSettingsToDelete.csv|3
FILE|REPLACE|CustomsettingsMigration.csv|ProfileSource.csv|ProfileTarget.csv|Id|Name
FILE|REPLACE|CustomsettingsMigration.csv|OrganizationSource.csv|OrganizationTarget.csv|Id|Name
FILE|REPLACE|CustomsettingsMigration.csv|RecordTypeSource.csv|RecordTypeTarget.csv|Id|DeveloperName+SobjectType
TARGET|BULKUPSERT|OCE\_\_CustomSettingsMigration\_\_c|CustomsettingsMigration.csv|Id|3

  

Standalone Update UniqueIntegrationIds of Ratings:
--------------------------------------------------

This script will update the UniqueIntegrationIds of the three rating related objects in OCE: OCE\_\_Rating\_\_c, OCE\_\_RatingLayout\_\_c, and OCE\_\_RatingLayoutSource\_\_c, using as values

OCE\_\_Rating\_\_c → **OCE\_\_FieldName\_\_c or Name (depending which one is filled)  
**

OCE\_\_RatingLayout\_\_c → **OCE\_\_MetadataName\_\_c**

OCE\_\_RatingLayoutItem\_\_c → OCE\_\_Rating\_\_r.**OCE\_\_FieldName\_\_c** (or **Name**) + OCE\_\_RatingLayout\_\_r.**OCE\_\_MetadataName\_\_c**

This script is prepared to be used in the Script tab in DTK.

Prior to executing this script in a environment that has been used for develoment, this environment should be cleaned of old non-used ratings versions, etc.

Save this code in a file called: UpdateUniqueIntegrationIdsOnRatings.apex

List<OCE\_\_Rating\_\_c> ratingList = new List<OCE\_\_Rating\_\_c> (\[select Id, Name, OCE\_\_FieldName\_\_c, OCE\_\_MetadataName\_\_c, OCE\_\_UniqueIntegrationID\_\_c from OCE\_\_Rating\_\_c\]);
for (OCE\_\_Rating\_\_c record : ratingList) {
    if (record.OCE\_\_FieldName\_\_c == null)    {
        record.OCE\_\_UniqueIntegrationID\_\_c = record.OCE\_\_MetadataName\_\_c;
    }
    else {
        string str = record.OCE\_\_FieldName\_\_c + '\_' + record.OCE\_\_MetadataName\_\_c;
        if (str.length() > 99)
        {
            str = str.substring(0, 99);
        }
        record.OCE\_\_UniqueIntegrationID\_\_c = str;
    }
}
upsert ratingList;
  
List<OCE\_\_RatingLayout\_\_c> ratingLayoutList = new List<OCE\_\_RatingLayout\_\_c> (\[select Id, OCE\_\_MetadataName\_\_c, OCE\_\_UniqueIntegrationID\_\_c from OCE\_\_RatingLayout\_\_c\]);
for (OCE\_\_RatingLayout\_\_c record : ratingLayoutList) {
    string str = record.OCE\_\_MetadataName\_\_c;
    if (str.length() > 99)
    {
        str = str.substring(0, 99);
    }
    record.OCE\_\_UniqueIntegrationID\_\_c = str;
}
upsert ratingLayoutList;
  
List<OCE\_\_RatingLayoutItem\_\_c> ratingLayoutItemList = new List<OCE\_\_RatingLayoutItem\_\_c> (\[select Id, OCE\_\_Rating\_\_r.OCE\_\_UniqueIntegrationID\_\_c, OCE\_\_RatingLayout\_\_r.OCE\_\_UniqueIntegrationID\_\_c, OCE\_\_UniqueIntegrationID\_\_c from OCE\_\_RatingLayoutItem\_\_c\]);
for (OCE\_\_RatingLayoutItem\_\_c record : ratingLayoutItemList) {
    string str = record.OCE\_\_Rating\_\_r.OCE\_\_UniqueIntegrationID\_\_c + '\_' + record.OCE\_\_RatingLayout\_\_r.OCE\_\_UniqueIntegrationID\_\_c;
    if (str.length() > 99)
    {
        str = str.substring(0, 99);
    }
    record.OCE\_\_UniqueIntegrationID\_\_c = str;
}
upsert ratingLayoutItemList;

Then run the following script to update the Unique Integration Ids and extract the csv files to be included in the release script:

**Update UniqueIntegrationIds of Ratings**

\--FIRST PROVIDE THE FILE USING THE FILE BROWSE BUTTON: This will copy the apex file into the workspace
SOURCE|APEXEXECUTE|UpdateUniqueIntegrationIdsOnRatings.apex
--EXTRACT
SOURCE|SOQLQUERY|"select Name, OCE\_\_FieldName\_\_c, OCE\_\_MetadataName\_\_c, OCE\_\_JsonData\_\_c, OCE\_\_JsonMetadata\_\_c, OCE\_\_Label\_\_c, OCE\_\_MaxValueField\_\_c, OCE\_\_MetricType\_\_c,  OCE\_\_PotentialField\_\_c, OCE\_\_RatingType\_\_c, OCE\_\_ShowPercentageChange\_\_c, OCE\_\_ShowRelativeDate\_\_c, OCE\_\_UniqueIntegrationID\_\_c from OCE\_\_Rating\_\_c"|Rating.csv
SOURCE|SOQLQUERY|"select Name, OCE\_\_MetadataName\_\_c, OCE\_\_Status\_\_c, OCE\_\_UniqueIntegrationID\_\_c from OCE\_\_RatingLayout\_\_c"|RatingLayout.csv
SOURCE|SOQLQUERY|"select OCE\_\_RatingLayout\_\_r.OCE\_\_UniqueIntegrationID\_\_c, OCE\_\_Column\_\_c, OCE\_\_Height\_\_c, OCE\_\_RatingType\_\_c, OCE\_\_Rating\_\_r.OCE\_\_UniqueIntegrationID\_\_c, OCE\_\_Row\_\_c, OCE\_\_UniqueIntegrationID\_\_c, OCE\_\_Width\_\_c from OCE\_\_RatingLayoutItem\_\_c"|RatingLayoutItem.csv

Step by step

1.  Update Unique Integration Ids using the apex anonymous execution script.
2.  Extract the csv files to be part of the release.

![](attachments/309660167/309660168.png)

Account filters extraction
--------------------------

The script will update the OCE\_\_UniqueIntegrationID\_\_c and then it will export the different object records in the csv files.

Save this code in a file called: UpdateUniqueIntegrationIdsOnAccountFilters.apex

List<OCE\_\_AccountFilter\_\_c> accountFilterList = new List<OCE\_\_AccountFilter\_\_c> (\[select ID,OCE\_\_UniqueIntegrationID\_\_c from OCE\_\_AccountFilter\_\_c where OCE\_\_UniqueIntegrationID\_\_c = ''\]);
for (OCE\_\_AccountFilter\_\_c record : accountFilterList) {
    record.OCE\_\_UniqueIntegrationID\_\_c = record.ID;
}
upsert accountFilterList;

List<OCE\_\_AccountFilterSObject\_\_c> accountFilterSObjectList = new List<OCE\_\_AccountFilterSObject\_\_c> (\[select ID,OCE\_\_ACCOUNTFILTER\_\_R.OCE\_\_UNIQUEINTEGRATIONID\_\_C,OCE\_\_UNIQUEINTEGRATIONID\_\_C from OCE\_\_AccountFilterSObject\_\_c where OCE\_\_ACCOUNTFILTER\_\_R.OCE\_\_UNIQUEINTEGRATIONID\_\_C <> '' and OCE\_\_UNIQUEINTEGRATIONID\_\_C = ''\]);
for (OCE\_\_AccountFilterSObject\_\_c record : accountFilterSObjectList) {
    record.OCE\_\_UniqueIntegrationID\_\_c = record.ID;
}
upsert accountFilterSObjectList;

List<OCE\_\_AccountFilterCriteria\_\_c> accountFilterCriteriaList = new List<OCE\_\_AccountFilterCriteria\_\_c> (\[select ID,OCE\_\_ACCOUNTFILTERSOBJECT\_\_R.OCE\_\_UNIQUEINTEGRATIONID\_\_C,OCE\_\_UNIQUEINTEGRATIONID\_\_C from OCE\_\_AccountFilterCriteria\_\_c where OCE\_\_ACCOUNTFILTERSOBJECT\_\_R.OCE\_\_UNIQUEINTEGRATIONID\_\_C <> '' and OCE\_\_UNIQUEINTEGRATIONID\_\_C = ''\]);
for (OCE\_\_AccountFilterCriteria\_\_c record : accountFilterCriteriaList) {
    record.OCE\_\_UniqueIntegrationID\_\_c = record.ID;
}
upsert accountFilterCriteriaList;

List<OCE\_\_AccountFilterColumn\_\_c> accountFilterColumnList = new List<OCE\_\_AccountFilterColumn\_\_c> (\[select ID,OCE\_\_ACCOUNTFILTERSOBJECT\_\_R.OCE\_\_UNIQUEINTEGRATIONID\_\_C,OCE\_\_UNIQUEINTEGRATIONID\_\_C from OCE\_\_AccountFilterColumn\_\_c where OCE\_\_ACCOUNTFILTERSOBJECT\_\_R.OCE\_\_UNIQUEINTEGRATIONID\_\_C <> '' and OCE\_\_UNIQUEINTEGRATIONID\_\_C = ''\]);
for (OCE\_\_AccountFilterColumn\_\_c record : accountFilterColumnList) {
    record.OCE\_\_UniqueIntegrationID\_\_c = record.ID;
}
upsert accountFilterColumnList;

Then run the following script to update the Unique Integration Ids and extract the csv files to be included in the release script:

\--FIRST PROVIDE THE FILE USING THE FILE BROWSE BUTTON: This will copy the apex file into the workspace
SOURCE|APEXEXECUTE|UpdateUniqueIntegrationIdsOnAccountFilters.apex
--EXTRACT
SOURCE|SOQLQUERY|"select NAME,OCE\_\_ISROUTE\_\_C,OCE\_\_TIMEZONE\_\_C,OCE\_\_UNIQUEINTEGRATIONID\_\_C from OCE\_\_AccountFilter\_\_c where OCE\_\_UniqueIntegrationID\_\_c <> ''"|OCE\_\_AccountFilter\_\_c.csv
SOURCE|SOQLQUERY|"select OCE\_\_ACCOUNTFILTER\_\_R.OCE\_\_UNIQUEINTEGRATIONID\_\_C,OCE\_\_TYPE\_\_C,OCE\_\_UNIQUEINTEGRATIONID\_\_C from OCE\_\_AccountFilterSObject\_\_c where OCE\_\_ACCOUNTFILTER\_\_R.OCE\_\_UNIQUEINTEGRATIONID\_\_C <> ''"|OCE\_\_AccountFilterSObject\_\_c.csv
SOURCE|SOQLQUERY|"select OCE\_\_ACCOUNTFILTERSOBJECT\_\_R.OCE\_\_UNIQUEINTEGRATIONID\_\_C,OCE\_\_COLUMNLABEL\_\_C,OCE\_\_COLUMNNAME\_\_C,OCE\_\_COLUMNTYPE\_\_C,OCE\_\_OPERATOR\_\_C,OCE\_\_POSITION\_\_C,OCE\_\_VALUE\_\_C,OCE\_\_UNIQUEINTEGRATIONID\_\_C from OCE\_\_AccountFilterCriteria\_\_c where OCE\_\_ACCOUNTFILTERSOBJECT\_\_R.OCE\_\_UNIQUEINTEGRATIONID\_\_C <> ''"|OCE\_\_AccountFilterCriteria\_\_c.csv
SOURCE|SOQLQUERY|"select OCE\_\_ACCOUNTFILTERSOBJECT\_\_R.OCE\_\_UNIQUEINTEGRATIONID\_\_C,OCE\_\_COLUMNLABEL\_\_C,OCE\_\_COLUMNNAME\_\_C,OCE\_\_POSITION\_\_C,OCE\_\_UNIQUEINTEGRATIONID\_\_C from OCE\_\_AccountFilterColumn\_\_c where OCE\_\_ACCOUNTFILTERSOBJECT\_\_R.OCE\_\_UNIQUEINTEGRATIONID\_\_C <> ''"|OCE\_\_AccountFilterColumn\_\_c.csv

The filter of the SOQLs can be modified to extract only certain filters. This example is extracting only three account filters and their related data:

\--FIRST PROVIDE THE FILE USING THE FILE BROWSE BUTTON: This will copy the apex file into the workspace
SOURCE|APEXEXECUTE|UpdateUniqueIntegrationIdsOnAccountFilters.apex
--EXTRACT
SOURCE|SOQLQUERY|"select NAME,OCE\_\_ISROUTE\_\_C,OCE\_\_TIMEZONE\_\_C,OCE\_\_UNIQUEINTEGRATIONID\_\_C from OCE\_\_AccountFilter\_\_c where Name in ('Alle PFO DACH','Besuchsplan PFO DACH','Institutionen PFO DACH')"|OCE\_\_AccountFilter\_\_c.csv
SOURCE|SOQLQUERY|"select OCE\_\_ACCOUNTFILTER\_\_R.OCE\_\_UNIQUEINTEGRATIONID\_\_C,OCE\_\_TYPE\_\_C,OCE\_\_UNIQUEINTEGRATIONID\_\_C from OCE\_\_AccountFilterSObject\_\_c where OCE\_\_ACCOUNTFILTER\_\_R.Name in ('Alle PFO DACH','Besuchsplan PFO DACH','Institutionen PFO DACH')"|OCE\_\_AccountFilterSObject\_\_c.csv
SOURCE|SOQLQUERY|"select OCE\_\_ACCOUNTFILTERSOBJECT\_\_R.OCE\_\_UNIQUEINTEGRATIONID\_\_C,OCE\_\_COLUMNLABEL\_\_C,OCE\_\_COLUMNNAME\_\_C,OCE\_\_COLUMNTYPE\_\_C,OCE\_\_OPERATOR\_\_C,OCE\_\_POSITION\_\_C,OCE\_\_VALUE\_\_C,OCE\_\_UNIQUEINTEGRATIONID\_\_C from OCE\_\_AccountFilterCriteria\_\_c where OCE\_\_ACCOUNTFILTERSOBJECT\_\_R.OCE\_\_ACCOUNTFILTER\_\_R.Name in ('Alle PFO DACH','Besuchsplan PFO DACH','Institutionen PFO DACH')"|OCE\_\_AccountFilterCriteria\_\_c.csv
SOURCE|SOQLQUERY|"select OCE\_\_ACCOUNTFILTERSOBJECT\_\_R.OCE\_\_UNIQUEINTEGRATIONID\_\_C,OCE\_\_COLUMNLABEL\_\_C,OCE\_\_COLUMNNAME\_\_C,OCE\_\_POSITION\_\_C,OCE\_\_UNIQUEINTEGRATIONID\_\_C from OCE\_\_AccountFilterColumn\_\_c where OCE\_\_ACCOUNTFILTERSOBJECT\_\_R.OCE\_\_ACCOUNTFILTER\_\_R.Name in ('Alle PFO DACH','Besuchsplan PFO DACH','Institutionen PFO DACH')"|OCE\_\_AccountFilterColumn\_\_c.csv

Step by step

1.  Update Unique Integration Ids using the apex anonymous execution script.
2.  Extract the csv files to be part of the release.

Account filters integration
---------------------------

The following lines can be added to the PostReleaseScript.txt file to upsert the Account Filters:

TARGET|BULKUPSERT|OCE\_\_AccountFilter\_\_c|{gitroot}data\\AccountFilter\\OCE\_\_AccountFilter\_\_c.csv|OCE\_\_UniqueIntegrationID\_\_c|3
TARGET|BULKUPSERT|OCE\_\_AccountFilterSObject\_\_c|{gitroot}data\\AccountFilter\\OCE\_\_AccountFilterSObject\_\_c.csv|OCE\_\_UniqueIntegrationID\_\_c|3
TARGET|BULKUPSERT|OCE\_\_AccountFilterCriteria\_\_c|{gitroot}data\\AccountFilter\\OCE\_\_AccountFilterCriteria\_\_c.csv|OCE\_\_UniqueIntegrationID\_\_c|3
TARGET|BULKUPSERT|OCE\_\_AccountFilterColumn\_\_c|{gitroot}data\\AccountFilter\\OCE\_\_AccountFilterColumn\_\_c.csv|OCE\_\_UniqueIntegrationID\_\_c|35
TARGET|APEXEXECUTE|{gitroot}apexscript\\AccountFilterSharing.apex

The last line of the script is assigning the Account Filters using an anonymous apex execution in the Target Org. This code will assign the account filters to Public Groups (but this can be reused for other Share objects):

List<String> externalIds = new List<String>{
'a1D0E000001yBguUAE',
'a1D0E000001yBhTUAU',
'a1D0E000001yBhYUAU',
'a1D0E000001yC5VUAU',
'a1D0E000001yC5LUAU',
'a1D0E000001yC5BUAU'
};
Map<String, String> groupExternalMap = new Map<String, String>();


List<String> groupNames = new List<String>{'PF AT PFO HO Reports', 'PF CH PFO HO Reports', 'PF DE PFO HO Reports','PF AT PFO Manager Reports', 'PF CH PFO Manager Reports', 'PF DE PFO Manager Reports','PF AT PFO Rep Reports', 'PF CH PFO Rep Reports', 'PF DE PFO Rep Reports'};

groupExternalMap = new Map<String, String>();
groupExternalMap.put('a1D0E000001yBguUAE','PF AT PFO HO Reports');
groupExternalMap.put('a1D0E000001yBhTUAU','PF AT PFO HO Reports');
groupExternalMap.put('a1D0E000001yBhYUAU','PF AT PFO HO Reports');
CreateShareRecords(externalIds, groupNames, groupExternalMap);

groupExternalMap = new Map<String, String>();
groupExternalMap.put('a1D0E000001yBguUAE','PF CH PFO HO Reports');
groupExternalMap.put('a1D0E000001yBhTUAU','PF CH PFO HO Reports');
groupExternalMap.put('a1D0E000001yBhYUAU','PF CH PFO HO Reports');
CreateShareRecords(externalIds, groupNames, groupExternalMap);

groupExternalMap = new Map<String, String>();
groupExternalMap.put('a1D0E000001yBguUAE','PF DE PFO HO Reports');
groupExternalMap.put('a1D0E000001yBhTUAU','PF DE PFO HO Reports');
groupExternalMap.put('a1D0E000001yBhYUAU','PF DE PFO HO Reports');
CreateShareRecords(externalIds, groupNames, groupExternalMap);

groupExternalMap = new Map<String, String>();
groupExternalMap.put('a1D0E000001yBguUAE','PF AT PFO Manager Reports');
groupExternalMap.put('a1D0E000001yBhTUAU','PF AT PFO Manager Reports');
groupExternalMap.put('a1D0E000001yBhYUAU','PF AT PFO Manager Reports');
CreateShareRecords(externalIds, groupNames, groupExternalMap);

groupExternalMap = new Map<String, String>();
groupExternalMap.put('a1D0E000001yBguUAE','PF CH PFO Manager Reports');
groupExternalMap.put('a1D0E000001yBhTUAU','PF CH PFO Manager Reports');
groupExternalMap.put('a1D0E000001yBhYUAU','PF CH PFO Manager Reports');
CreateShareRecords(externalIds, groupNames, groupExternalMap);

groupExternalMap = new Map<String, String>();
groupExternalMap.put('a1D0E000001yBguUAE','PF DE PFO Manager Reports');
groupExternalMap.put('a1D0E000001yBhTUAU','PF DE PFO Manager Reports');
groupExternalMap.put('a1D0E000001yBhYUAU','PF DE PFO Manager Reports');
CreateShareRecords(externalIds, groupNames, groupExternalMap);

groupExternalMap = new Map<String, String>();
groupExternalMap.put('a1D0E000001yBguUAE','PF AT PFO Rep Reports');
groupExternalMap.put('a1D0E000001yBhTUAU','PF AT PFO Rep Reports');
groupExternalMap.put('a1D0E000001yBhYUAU','PF AT PFO Rep Reports');
CreateShareRecords(externalIds, groupNames, groupExternalMap);

groupExternalMap = new Map<String, String>();
groupExternalMap.put('a1D0E000001yBguUAE','PF CH PFO Rep Reports');
groupExternalMap.put('a1D0E000001yBhTUAU','PF CH PFO Rep Reports');
groupExternalMap.put('a1D0E000001yBhYUAU','PF CH PFO Rep Reports');
CreateShareRecords(externalIds, groupNames, groupExternalMap);

groupExternalMap = new Map<String, String>();
groupExternalMap.put('a1D0E000001yBguUAE','PF DE PFO Rep Reports');
groupExternalMap.put('a1D0E000001yBhTUAU','PF DE PFO Rep Reports');
groupExternalMap.put('a1D0E000001yBhYUAU','PF DE PFO Rep Reports');
CreateShareRecords(externalIds, groupNames, groupExternalMap);

groupExternalMap = new Map<String, String>();
groupExternalMap.put('a1D0E000001yC5VUAU','PF AT PFO Rep Reports');
groupExternalMap.put('a1D0E000001yC5LUAU','PF AT PFO Rep Reports');
groupExternalMap.put('a1D0E000001yC5BUAU','PF AT PFO Rep Reports');
CreateShareRecords(externalIds, groupNames, groupExternalMap);

groupExternalMap = new Map<String, String>();
groupExternalMap.put('a1D0E000001yC5VUAU','PF CH PFO Rep Reports');
groupExternalMap.put('a1D0E000001yC5LUAU','PF CH PFO Rep Reports');
groupExternalMap.put('a1D0E000001yC5BUAU','PF CH PFO Rep Reports');
CreateShareRecords(externalIds, groupNames, groupExternalMap);

groupExternalMap = new Map<String, String>();
groupExternalMap.put('a1D0E000001yC5LUAU','PF DE PFO Rep Reports');
groupExternalMap.put('a1D0E000001yC5VUAU','PF DE PFO Rep Reports');
groupExternalMap.put('a1D0E000001yC5BUAU','PF DE PFO Rep Reports');
CreateShareRecords(externalIds, groupNames, groupExternalMap);



void CreateShareRecords(List<String> externalIds, List<String> groupNames, Map<String, String> groupExternalMap)
{
    List<OCE\_\_AccountFilter\_\_c> accountFilterList = new List<OCE\_\_AccountFilter\_\_c> (\[SELECT ID, OCE\_\_UniqueIntegrationID\_\_c FROM OCE\_\_AccountFilter\_\_c WHERE OCE\_\_UniqueIntegrationID\_\_c in :externalIds \]);
    Map<String, ID> accountFilterMap = new Map<String, ID>();

    for(OCE\_\_AccountFilter\_\_c acc : accountFilterList)
    {
        accountFilterMap.put(acc.OCE\_\_UniqueIntegrationID\_\_c, acc.ID);
    }

    List<Group> groupList = new List<Group>(\[SELECT ID, Name FROM Group WHERE Name in :groupNames \]);
    Map<String, ID> groupMap = new Map<String, ID>();

    for(Group grp : groupList)
    {
        groupMap.put(grp.Name, grp.ID);
    }

    List<OCE\_\_AccountFilter\_\_Share> sharesToInsert = new List<OCE\_\_AccountFilter\_\_Share>();

    for(String external : externalIds)
    {
        if(groupExternalMap.containsKey(external))
        {
            // Create new sharing object
            OCE\_\_AccountFilter\_\_Share newShare = new OCE\_\_AccountFilter\_\_Share();

            // Set the Id of record being shared
            newShare.ParentId = accountFilterMap.get(external);

            // Set the Id of user or group being granted access
            newShare.UserOrGroupId = groupMap.get(groupExternalMap.get(external));

            // Set the access level
            newShare.AccessLevel = 'Read';

            // Set RowCause to Manual (enables automatic deletion/refresh)
            newShare.RowCause = 'Manual';

            sharesToInsert.add(newShare);
        }
    }

    Database.SaveResult\[\] saveResultList = Database.insert(sharesToInsert, false);
}

In order to know exactly the manual sharing done on account filters the following SOQL could be used:

select parent.OCE\_\_UniqueIntegrationID\_\_c, UserOrGroup.Name, RowCause from OCE\_\_AccountFilter\_\_Share where Parent.Name in ('Alle PFO DACH','Besuchsplan PFO DACH','Institutionen PFO DACH') and RowCause = 'Manual

Custom Script
-------------

Store in the source control the custom script to be maintained:

TARGET|SOQLQUERY|"select Name, OCE\_\_IsActive\_\_c, OCE\_\_Type\_\_c, OCE\_\_UniqueIntegrationID\_\_c, OCE\_\_code\_\_c from OCE\_\_CustomScript\_\_c "|CustomScript.csv

This script will delete the custom script in the Target Org and insert the csv stored in the source control to the Target Org:

TARGET|SOQLQUERY|"SELECT id from OCE\_\_CustomScript\_\_c"|CustomScriptToDelete.csv
TARGET|BULKDELETE|{gitroot}data\\CustomScript\\OCE\_\_CustomScript\_\_c|CustomScriptToDelete.csv
TARGET|BULKUPSERT|{gitroot}data\\CustomScript\\OCE\_\_CustomScript\_\_c|CustomScript.csv|Id

Rename Picklist API/Values
--------------------------

Save the apex script and provide it to DTK:

**RenamePickListValues.apex**

//Anonymous apex to rename picklist values and api names to be disabled when importing the correct ones.
String picklistapiname = 'Account.OCE\_\_Specialty\_\_c';
MetadataService.MetadataPort service = new MetadataService.MetadataPort();   
service.SessionHeader = new MetadataService.SessionHeader\_element();
service.SessionHeader.sessionId = UserInfo.getSessionId();
service.timeout\_x = 120000;


MetadataService.CustomField customField = (MetadataService.CustomField) service.readMetadata('CustomField', new String\[\] { picklistapiname}).getRecords()\[0\];

// For each on: customField > Get valueset > Get valueSetDefinition > get values
Integer i = 0;
for(MetadataService.CustomValue objCustomValue : customField.valueSet.valueSetDefinition.value){
    objCustomValue.fullName = 'ZZ' + String.valueOf(i) + objCustomValue.fullName;
    objCustomValue.label = 'ZZ' + String.valueOf(i) + objCustomValue.label;
    objCustomValue.default\_x = false;
    objCustomValue.isActive = true;
    i++;
}
// Update 
List<MetadataService.Metadata> batchFields = new List<MetadataService.Metadata>();
batchFields.add(customField);
List<MetadataService.SaveResult> lstResults = service.updateMetadata(batchFields);

for (MetadataService.SaveResult objResult : lstResults) {
    if (objResult.success) {
        System.debug('Successfully updated');
    }
    else {                       
        if(objResult.errors.size() > 0){
        System.debug('eror : ' + objResult.errors\[0\].message);
        }
    }
}

This script will update the picklist api names and values of the desired field:

TARGET|APEXEXECUTE|RenamePickListValues.apex
