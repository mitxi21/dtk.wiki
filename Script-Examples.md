<div id="page">

<div id="main" class="aui-page-panel">

<div id="main-header">

<div id="breadcrumb-section">

1.  <span>[DTK](index.html)</span>
2.  <span>[Deployment Tool Kit](Deployment-Tool-Kit_309660126.html)</span>
3.  <span>[Scripting on DTK](Scripting-on-DTK_309660166.html)</span>

</div>

# <span id="title-text">DTK : DTK Premade Scripts</span>

</div>

<div id="content" class="view">

<div id="main-content" class="wiki-content group">

<style type="text/css">/*<![CDATA[*/ div.rbtoc1587642560356 {padding: 0px;} div.rbtoc1587642560356 ul {list-style: disc;margin-left: 0px;} div.rbtoc1587642560356 li {margin-left: 0px;padding-left: 0px;} /*]]>*/</style>

<div class="toc-macro rbtoc1587642560356">

*   [GIT Custom Settings Migration on Deploy:](#DTKPremadeScripts-GITCustomSettingsMigrationonDeploy:)
*   [Standalone Custom Settings Migration:](#DTKPremadeScripts-StandaloneCustomSettingsMigration:)
*   [Standalone Update UniqueIntegrationIds of Ratings:](#DTKPremadeScripts-StandaloneUpdateUniqueIntegrationIdsofRatings:)
*   [Account filters extraction](#DTKPremadeScripts-Accountfiltersextraction)
*   [Account filters integration](#DTKPremadeScripts-Accountfiltersintegration)
*   [Custom Script](#DTKPremadeScripts-CustomScript)
*   [Rename Picklist API/Values](#DTKPremadeScripts-RenamePicklistAPI/Values)

</div>

In this section you can find com scripts templates used for automatization of OCE releases tasks.

## GIT Custom Settings Migration on Deploy:

This script can be added to the _**PostReleaseScript**._ It will deploy the Custom Settings contained in a CustomSettingsMigration.csv file in the GIT repository of the project.

TARGET refers to sandbox selected in dropdown.

SOURCE refers to sandbox written in Source textbox, if it's hidden it defaults to Config.

Before deploying the CustomSettingsMigration.csv file into the TARGET environment, this script will replace the "Ids" in the file searching SOURCE Ids, and replacing them with TARGET Ids.

CustomSettingsMigration.csv must be in csv comma separated format, with double quotes only when needed.

In case the route to the csv file changes, just update those references.

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;">**GIT Custom Settings Migration**</div>

<div class="codeContent panelContent pdl">

<pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence">SOURCE|SOQLQUERY|"select Id, Name from Profile"|ProfileSource.csv
TARGET|SOQLQUERY|"select Id, Name from Profile"|ProfileTarget.csv
SOURCE|SOQLQUERY|"select Id, Name from Organization"|OrganizationSource.csv
TARGET|SOQLQUERY|"select Id, Name from Organization"|OrganizationTarget.csv
SOURCE|SOQLQUERY|"select Id, DeveloperName, SobjectType from RecordType"|RecordTypeSource.csv
TARGET|SOQLQUERY|"select Id, DeveloperName, SobjectType from RecordType"|RecordTypeTarget.csv
TARGET|SOQLQUERY|"select Id from OCE__CustomSettingsMigration__c"|CustomSettingsToDelete.csv
TARGET|BULKDELETE|OCE__CustomSettingsMigration__c|CustomSettingsToDelete.csv|3
FILE|REPLACE|{gitroot}CustomSettingsMigration\CustomsettingsMigration.csv|ProfileSource.csv|ProfileTarget.csv|Id|Name
FILE|REPLACE|{gitroot}CustomSettingsMigration\CustomsettingsMigration.csv|OrganizationSource.csv|OrganizationTarget.csv|Id|Name
FILE|REPLACE|{gitroot}CustomSettingsMigration\CustomsettingsMigration.csv|RecordTypeSource.csv|RecordTypeTarget.csv|Id|DeveloperName+SobjectType
TARGET|BULKUPSERT|OCE__CustomSettingsMigration__c|{gitroot}CustomSettingsMigration\CustomSettingsMigration.csv</pre>

</div>

</div>

<div class="confluence-information-macro confluence-information-macro-information">

Step by step

<span class="aui-icon aui-icon-small aui-iconfont-info confluence-information-macro-icon"></span>

<div class="confluence-information-macro-body">

1.  Query Profile, Organization and RecordType Ids from SOURCE and TARGET environments.
2.  Query TARGET CustomSettingsMigration table.
3.  Delete TARGET CustomSettingsMigration table using the csv file in (2).
4.  Replace SOURCE Ids with TARGET Ids in the CSV File from GIT, using as reference and matching info the one obtained in (1)
5.  Insert the CustomSettingsMigration csv into TARGET environment.

</div>

</div>

## Standalone Custom Settings Migration:

This script is prepared to be used in the Script tab in DTK.

This script is just the same as GIT Custom Settings Migration but with a route pointing to the root folder of the workspace where DTK is working.

Before executing it, the file CustomSettingsMigration.csv must be added to the workspace, user can do that with the "File" browse button that is available on the window.

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;">**Standalone Custom Settings Migration**</div>

<div class="codeContent panelContent pdl">

<pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence">SOURCE|SOQLQUERY|"select Id, Name from Profile"|ProfileSource.csv
TARGET|SOQLQUERY|"select Id, Name from Profile"|ProfileTarget.csv
SOURCE|SOQLQUERY|"select Id, Name from Organization"|OrganizationSource.csv
TARGET|SOQLQUERY|"select Id, Name from Organization"|OrganizationTarget.csv
SOURCE|SOQLQUERY|"select Id, DeveloperName, SobjectType from RecordType"|RecordTypeSource.csv
TARGET|SOQLQUERY|"select Id, DeveloperName, SobjectType from RecordType"|RecordTypeTarget.csv
TARGET|SOQLQUERY|"select Id from OCE__CustomSettingsMigration__c"|CustomSettingsToDelete.csv
TARGET|BULKDELETE|OCE__CustomSettingsMigration__c|CustomSettingsToDelete.csv|3
FILE|REPLACE|CustomsettingsMigration.csv|ProfileSource.csv|ProfileTarget.csv|Id|Name
FILE|REPLACE|CustomsettingsMigration.csv|OrganizationSource.csv|OrganizationTarget.csv|Id|Name
FILE|REPLACE|CustomsettingsMigration.csv|RecordTypeSource.csv|RecordTypeTarget.csv|Id|DeveloperName+SobjectType
TARGET|BULKUPSERT|OCE__CustomSettingsMigration__c|CustomsettingsMigration.csv|Id|3</pre>

</div>

</div>

## Standalone Update UniqueIntegrationIds of Ratings:

This script will update the UniqueIntegrationIds of the three rating related objects in OCE: OCE__Rating__c, OCE__RatingLayout__c, and OCE__RatingLayoutSource__c, using as values

OCE__Rating__c → **OCE__FieldName__c or Name (depending which one is filled)  
**

OCE__RatingLayout__c → **OCE__MetadataName__c**

OCE__RatingLayoutItem__c → OCE__Rating__r.**OCE__FieldName__c** (or **Name**) + OCE__RatingLayout__r.**OCE__MetadataName__c**

This script is prepared to be used in the Script tab in DTK.

Prior to executing this script in a environment that has been used for develoment, this environment should be cleaned of old non-used ratings versions, etc.

Save this code in a file called: UpdateUniqueIntegrationIdsOnRatings.apex

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

<pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence">List<OCE__Rating__c> ratingList = new List<OCE__Rating__c> ([select Id, Name, OCE__FieldName__c, OCE__MetadataName__c, OCE__UniqueIntegrationID__c from OCE__Rating__c]);
for (OCE__Rating__c record : ratingList) {
    if (record.OCE__FieldName__c == null)    {
        record.OCE__UniqueIntegrationID__c = record.OCE__MetadataName__c;
    }
    else {
        string str = record.OCE__FieldName__c + '_' + record.OCE__MetadataName__c;
        if (str.length() > 99)
        {
            str = str.substring(0, 99);
        }
        record.OCE__UniqueIntegrationID__c = str;
    }
}
upsert ratingList;

List<OCE__RatingLayout__c> ratingLayoutList = new List<OCE__RatingLayout__c> ([select Id, OCE__MetadataName__c, OCE__UniqueIntegrationID__c from OCE__RatingLayout__c]);
for (OCE__RatingLayout__c record : ratingLayoutList) {
    string str = record.OCE__MetadataName__c;
    if (str.length() > 99)
    {
        str = str.substring(0, 99);
    }
    record.OCE__UniqueIntegrationID__c = str;
}
upsert ratingLayoutList;

List<OCE__RatingLayoutItem__c> ratingLayoutItemList = new List<OCE__RatingLayoutItem__c> ([select Id, OCE__Rating__r.OCE__UniqueIntegrationID__c, OCE__RatingLayout__r.OCE__UniqueIntegrationID__c, OCE__UniqueIntegrationID__c from OCE__RatingLayoutItem__c]);
for (OCE__RatingLayoutItem__c record : ratingLayoutItemList) {
    string str = record.OCE__Rating__r.OCE__UniqueIntegrationID__c + '_' + record.OCE__RatingLayout__r.OCE__UniqueIntegrationID__c;
    if (str.length() > 99)
    {
        str = str.substring(0, 99);
    }
    record.OCE__UniqueIntegrationID__c = str;
}
upsert ratingLayoutItemList;</pre>

</div>

</div>

Then run the following script to update the Unique Integration Ids and extract the csv files to be included in the release script:

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;">**Update UniqueIntegrationIds of Ratings**</div>

<div class="codeContent panelContent pdl">

<pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence">--FIRST PROVIDE THE FILE USING THE FILE BROWSE BUTTON: This will copy the apex file into the workspace
SOURCE|APEXEXECUTE|UpdateUniqueIntegrationIdsOnRatings.apex
--EXTRACT
SOURCE|SOQLQUERY|"select Name, OCE__FieldName__c, OCE__MetadataName__c, OCE__JsonData__c, OCE__JsonMetadata__c, OCE__Label__c, OCE__MaxValueField__c, OCE__MetricType__c,  OCE__PotentialField__c, OCE__RatingType__c, OCE__ShowPercentageChange__c, OCE__ShowRelativeDate__c, OCE__UniqueIntegrationID__c from OCE__Rating__c"|Rating.csv
SOURCE|SOQLQUERY|"select Name, OCE__MetadataName__c, OCE__Status__c, OCE__UniqueIntegrationID__c from OCE__RatingLayout__c"|RatingLayout.csv
SOURCE|SOQLQUERY|"select OCE__RatingLayout__r.OCE__UniqueIntegrationID__c, OCE__Column__c, OCE__Height__c, OCE__RatingType__c, OCE__Rating__r.OCE__UniqueIntegrationID__c, OCE__Row__c, OCE__UniqueIntegrationID__c, OCE__Width__c from OCE__RatingLayoutItem__c"|RatingLayoutItem.csv</pre>

</div>

</div>

<div class="confluence-information-macro confluence-information-macro-information">

Step by step

<span class="aui-icon aui-icon-small aui-iconfont-info confluence-information-macro-icon"></span>

<div class="confluence-information-macro-body">

1.  Update Unique Integration Ids using the apex anonymous execution script.
2.  Extract the csv files to be part of the release.

</div>

</div>

<span class="confluence-embedded-file-wrapper">![](attachments/309660167/309660168.png)</span>

## Account filters extraction

The script will update the OCE__UniqueIntegrationID__c and then it will export the different object records in the csv files.

Save this code in a file called: UpdateUniqueIntegrationIdsOnAccountFilters.apex

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

<pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence">List<OCE__AccountFilter__c> accountFilterList = new List<OCE__AccountFilter__c> ([select ID,OCE__UniqueIntegrationID__c from OCE__AccountFilter__c where OCE__UniqueIntegrationID__c = '']);
for (OCE__AccountFilter__c record : accountFilterList) {
    record.OCE__UniqueIntegrationID__c = record.ID;
}
upsert accountFilterList;

List<OCE__AccountFilterSObject__c> accountFilterSObjectList = new List<OCE__AccountFilterSObject__c> ([select ID,OCE__ACCOUNTFILTER__R.OCE__UNIQUEINTEGRATIONID__C,OCE__UNIQUEINTEGRATIONID__C from OCE__AccountFilterSObject__c where OCE__ACCOUNTFILTER__R.OCE__UNIQUEINTEGRATIONID__C <> '' and OCE__UNIQUEINTEGRATIONID__C = '']);
for (OCE__AccountFilterSObject__c record : accountFilterSObjectList) {
    record.OCE__UniqueIntegrationID__c = record.ID;
}
upsert accountFilterSObjectList;

List<OCE__AccountFilterCriteria__c> accountFilterCriteriaList = new List<OCE__AccountFilterCriteria__c> ([select ID,OCE__ACCOUNTFILTERSOBJECT__R.OCE__UNIQUEINTEGRATIONID__C,OCE__UNIQUEINTEGRATIONID__C from OCE__AccountFilterCriteria__c where OCE__ACCOUNTFILTERSOBJECT__R.OCE__UNIQUEINTEGRATIONID__C <> '' and OCE__UNIQUEINTEGRATIONID__C = '']);
for (OCE__AccountFilterCriteria__c record : accountFilterCriteriaList) {
    record.OCE__UniqueIntegrationID__c = record.ID;
}
upsert accountFilterCriteriaList;

List<OCE__AccountFilterColumn__c> accountFilterColumnList = new List<OCE__AccountFilterColumn__c> ([select ID,OCE__ACCOUNTFILTERSOBJECT__R.OCE__UNIQUEINTEGRATIONID__C,OCE__UNIQUEINTEGRATIONID__C from OCE__AccountFilterColumn__c where OCE__ACCOUNTFILTERSOBJECT__R.OCE__UNIQUEINTEGRATIONID__C <> '' and OCE__UNIQUEINTEGRATIONID__C = '']);
for (OCE__AccountFilterColumn__c record : accountFilterColumnList) {
    record.OCE__UniqueIntegrationID__c = record.ID;
}
upsert accountFilterColumnList;</pre>

</div>

</div>

Then run the following script to update the Unique Integration Ids and extract the csv files to be included in the release script:

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

<pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence">--FIRST PROVIDE THE FILE USING THE FILE BROWSE BUTTON: This will copy the apex file into the workspace
SOURCE|APEXEXECUTE|UpdateUniqueIntegrationIdsOnAccountFilters.apex
--EXTRACT
SOURCE|SOQLQUERY|"select NAME,OCE__ISROUTE__C,OCE__TIMEZONE__C,OCE__UNIQUEINTEGRATIONID__C from OCE__AccountFilter__c where OCE__UniqueIntegrationID__c <> ''"|OCE__AccountFilter__c.csv
SOURCE|SOQLQUERY|"select OCE__ACCOUNTFILTER__R.OCE__UNIQUEINTEGRATIONID__C,OCE__TYPE__C,OCE__UNIQUEINTEGRATIONID__C from OCE__AccountFilterSObject__c where OCE__ACCOUNTFILTER__R.OCE__UNIQUEINTEGRATIONID__C <> ''"|OCE__AccountFilterSObject__c.csv
SOURCE|SOQLQUERY|"select OCE__ACCOUNTFILTERSOBJECT__R.OCE__UNIQUEINTEGRATIONID__C,OCE__COLUMNLABEL__C,OCE__COLUMNNAME__C,OCE__COLUMNTYPE__C,OCE__OPERATOR__C,OCE__POSITION__C,OCE__VALUE__C,OCE__UNIQUEINTEGRATIONID__C from OCE__AccountFilterCriteria__c where OCE__ACCOUNTFILTERSOBJECT__R.OCE__UNIQUEINTEGRATIONID__C <> ''"|OCE__AccountFilterCriteria__c.csv
SOURCE|SOQLQUERY|"select OCE__ACCOUNTFILTERSOBJECT__R.OCE__UNIQUEINTEGRATIONID__C,OCE__COLUMNLABEL__C,OCE__COLUMNNAME__C,OCE__POSITION__C,OCE__UNIQUEINTEGRATIONID__C from OCE__AccountFilterColumn__c where OCE__ACCOUNTFILTERSOBJECT__R.OCE__UNIQUEINTEGRATIONID__C <> ''"|OCE__AccountFilterColumn__c.csv</pre>

</div>

</div>

The filter of the SOQLs can be modified to extract only certain filters. This example is extracting only three account filters and their related data:

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

<pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence">--FIRST PROVIDE THE FILE USING THE FILE BROWSE BUTTON: This will copy the apex file into the workspace
SOURCE|APEXEXECUTE|UpdateUniqueIntegrationIdsOnAccountFilters.apex
--EXTRACT
SOURCE|SOQLQUERY|"select NAME,OCE__ISROUTE__C,OCE__TIMEZONE__C,OCE__UNIQUEINTEGRATIONID__C from OCE__AccountFilter__c where Name in ('Alle PFO DACH','Besuchsplan PFO DACH','Institutionen PFO DACH')"|OCE__AccountFilter__c.csv
SOURCE|SOQLQUERY|"select OCE__ACCOUNTFILTER__R.OCE__UNIQUEINTEGRATIONID__C,OCE__TYPE__C,OCE__UNIQUEINTEGRATIONID__C from OCE__AccountFilterSObject__c where OCE__ACCOUNTFILTER__R.Name in ('Alle PFO DACH','Besuchsplan PFO DACH','Institutionen PFO DACH')"|OCE__AccountFilterSObject__c.csv
SOURCE|SOQLQUERY|"select OCE__ACCOUNTFILTERSOBJECT__R.OCE__UNIQUEINTEGRATIONID__C,OCE__COLUMNLABEL__C,OCE__COLUMNNAME__C,OCE__COLUMNTYPE__C,OCE__OPERATOR__C,OCE__POSITION__C,OCE__VALUE__C,OCE__UNIQUEINTEGRATIONID__C from OCE__AccountFilterCriteria__c where OCE__ACCOUNTFILTERSOBJECT__R.OCE__ACCOUNTFILTER__R.Name in ('Alle PFO DACH','Besuchsplan PFO DACH','Institutionen PFO DACH')"|OCE__AccountFilterCriteria__c.csv
SOURCE|SOQLQUERY|"select OCE__ACCOUNTFILTERSOBJECT__R.OCE__UNIQUEINTEGRATIONID__C,OCE__COLUMNLABEL__C,OCE__COLUMNNAME__C,OCE__POSITION__C,OCE__UNIQUEINTEGRATIONID__C from OCE__AccountFilterColumn__c where OCE__ACCOUNTFILTERSOBJECT__R.OCE__ACCOUNTFILTER__R.Name in ('Alle PFO DACH','Besuchsplan PFO DACH','Institutionen PFO DACH')"|OCE__AccountFilterColumn__c.csv</pre>

</div>

</div>

<div class="confluence-information-macro confluence-information-macro-information">

Step by step

<span class="aui-icon aui-icon-small aui-iconfont-info confluence-information-macro-icon"></span>

<div class="confluence-information-macro-body">

1.  Update Unique Integration Ids using the apex anonymous execution script.
2.  Extract the csv files to be part of the release.

</div>

</div>

## Account filters integration

The following lines can be added to the PostReleaseScript.txt file to upsert the Account Filters:

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

<pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence">TARGET|BULKUPSERT|OCE__AccountFilter__c|{gitroot}data\AccountFilter\OCE__AccountFilter__c.csv|OCE__UniqueIntegrationID__c|3
TARGET|BULKUPSERT|OCE__AccountFilterSObject__c|{gitroot}data\AccountFilter\OCE__AccountFilterSObject__c.csv|OCE__UniqueIntegrationID__c|3
TARGET|BULKUPSERT|OCE__AccountFilterCriteria__c|{gitroot}data\AccountFilter\OCE__AccountFilterCriteria__c.csv|OCE__UniqueIntegrationID__c|3
TARGET|BULKUPSERT|OCE__AccountFilterColumn__c|{gitroot}data\AccountFilter\OCE__AccountFilterColumn__c.csv|OCE__UniqueIntegrationID__c|35
TARGET|APEXEXECUTE|{gitroot}apexscript\AccountFilterSharing.apex</pre>

</div>

</div>

The last line of the script is assigning the Account Filters using an anonymous apex execution in the Target Org. This code will assign the account filters to Public Groups (but this can be reused for other Share objects):

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

<pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence">List<String> externalIds = new List<String>{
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
    List<OCE__AccountFilter__c> accountFilterList = new List<OCE__AccountFilter__c> ([SELECT ID, OCE__UniqueIntegrationID__c FROM OCE__AccountFilter__c WHERE OCE__UniqueIntegrationID__c in :externalIds ]);
    Map<String, ID> accountFilterMap = new Map<String, ID>();

    for(OCE__AccountFilter__c acc : accountFilterList)
    {
        accountFilterMap.put(acc.OCE__UniqueIntegrationID__c, acc.ID);
    }

    List<Group> groupList = new List<Group>([SELECT ID, Name FROM Group WHERE Name in :groupNames ]);
    Map<String, ID> groupMap = new Map<String, ID>();

    for(Group grp : groupList)
    {
        groupMap.put(grp.Name, grp.ID);
    }

    List<OCE__AccountFilter__Share> sharesToInsert = new List<OCE__AccountFilter__Share>();

    for(String external : externalIds)
    {
        if(groupExternalMap.containsKey(external))
        {
            // Create new sharing object
            OCE__AccountFilter__Share newShare = new OCE__AccountFilter__Share();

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

    Database.SaveResult[] saveResultList = Database.insert(sharesToInsert, false);
}</pre>

</div>

</div>

In order to know exactly the manual sharing done on account filters the following SOQL could be used:

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

<pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence">select parent.OCE__UniqueIntegrationID__c, UserOrGroup.Name, RowCause from OCE__AccountFilter__Share where Parent.Name in ('Alle PFO DACH','Besuchsplan PFO DACH','Institutionen PFO DACH') and RowCause = 'Manual</pre>

</div>

</div>

## Custom Script

Store in the source control the custom script to be maintained:

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

<pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence">TARGET|SOQLQUERY|"select Name, OCE__IsActive__c, OCE__Type__c, OCE__UniqueIntegrationID__c, OCE__code__c from OCE__CustomScript__c "|CustomScript.csv</pre>

</div>

</div>

This script will delete the custom script in the Target Org and insert the csv stored in the source control to the Target Org:

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

<pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence">TARGET|SOQLQUERY|"SELECT id from OCE__CustomScript__c"|CustomScriptToDelete.csv
TARGET|BULKDELETE|{gitroot}data\CustomScript\OCE__CustomScript__c|CustomScriptToDelete.csv
TARGET|BULKUPSERT|{gitroot}data\CustomScript\OCE__CustomScript__c|CustomScript.csv|Id</pre>

</div>

</div>

## Rename Picklist API/Values

Save the apex script and provide it to DTK:

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;">**RenamePickListValues.apex**</div>

<div class="codeContent panelContent pdl">

<pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence">//Anonymous apex to rename picklist values and api names to be disabled when importing the correct ones.
String picklistapiname = 'Account.OCE__Specialty__c';
MetadataService.MetadataPort service = new MetadataService.MetadataPort();   
service.SessionHeader = new MetadataService.SessionHeader_element();
service.SessionHeader.sessionId = UserInfo.getSessionId();
service.timeout_x = 120000;

MetadataService.CustomField customField = (MetadataService.CustomField) service.readMetadata('CustomField', new String[] { picklistapiname}).getRecords()[0];

// For each on: customField > Get valueset > Get valueSetDefinition > get values
Integer i = 0;
for(MetadataService.CustomValue objCustomValue : customField.valueSet.valueSetDefinition.value){
    objCustomValue.fullName = 'ZZ' + String.valueOf(i) + objCustomValue.fullName;
    objCustomValue.label = 'ZZ' + String.valueOf(i) + objCustomValue.label;
    objCustomValue.default_x = false;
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
        System.debug('eror : ' + objResult.errors[0].message);
        }
    }
}

</pre>

</div>

</div>

This script will update the picklist api names and values of the desired field:

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

<pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence">TARGET|APEXEXECUTE|RenamePickListValues.apex</pre>

</div>

</div>

</div>

<div class="pageSection group">

<div class="pageSectionHeader">

## Attachments:

</div>

<div class="greybox" align="left">![](images/icons/bullet_blue.gif) [image2019-9-12_17-29-24.png](attachments/309660167/309660168.png) (image/png)  
</div>

</div>

</div>

</div>

</div>