# Summary

DTK is a standalone application written in Python relying on Salesforce DX. It takes advantage of the powerful commands provided in SFDX to ease the process of retrieving and deploying days and metadata between Salesforce organizations and their sandboxes.

# Salesforce DX

https://developer.salesforce.com/platform/dx

Install SFDX using the installer or using NPM. The recommendation is to use NPM install as it doesn't require admin permissions to install and upgrade SFDX.

NPM installer can be found on: https://nodejs.org/en/

Once installed open a console and run the following commands:

npm install sfdx-cli@7 --global

# DTK

Download the DTK standalone application: [DTK](https://github.com/mitxi21/dtk/blob/master/bin/dtk.exe)

For troubleshooting run DTK with console using this: [DTK with console](https://github.com/mitxi21/dtk/blob/master/bin/dtk_ts.exe)

DTK script example to load CustomSettingsMigration object:

`SOURCE|SOQLQUERY|"select Id, Name from Profile"|ProfileSource.csv`
`TARGET|SOQLQUERY|"select Id, Name from Profile"|ProfileTarget.csv`
`SOURCE|SOQLQUERY|"select Id, Name from Organization"|OrganizationSource.csv`
`TARGET|SOQLQUERY|"select Id, Name from Organization"|OrganizationTarget.csv`
`SOURCE|SOQLQUERY|"select Id, DeveloperName, SobjectType from RecordType"|RecordTypeSource.csv`
`TARGET|SOQLQUERY|"select Id, DeveloperName, SobjectType from RecordType"|RecordTypeTarget.csv`
`TARGET|SOQLQUERY|"select Id from OCE__CustomSettingsMigration__c"|CustomSettingsToDelete.csv`
`TARGET|BULKDELETE|OCE__CustomSettingsMigration__c|CustomSettingsToDelete.csv`
`FILE|REPLACE|CustomsettingsMigration.csv|ProfileSource.csv|ProfileTarget.csv|Id|Name`
`FILE|REPLACE|CustomsettingsMigration.csv|OrganizationSource.csv|OrganizationTarget.csv|Id|Name`
`FILE|REPLACE|CustomsettingsMigration.csv|RecordTypeSource.csv|RecordTypeTarget.csv|Id|DeveloperName+SobjectType`
`TARGET|BULKUPSERT|OCE__CustomSettingsMigration__c|CustomsettingsMigration.csv|Id`

Example of using the script capabilities to load data from the git deployment script:
*Commented out lines with '--' will be ignored processing the script

`SOURCE|SOQLQUERY|"select Id, Name from Profile"|ProfileSource.csv`
`TARGET|SOQLQUERY|"select Id, Name from Profile"|ProfileTarget.csv`
`SOURCE|SOQLQUERY|"select Id, Name from Organization"|OrganizationSource.csv`
`TARGET|SOQLQUERY|"select Id, Name from Organization"|OrganizationTarget.csv`
`SOURCE|SOQLQUERY|"select Id, DeveloperName, SobjectType from RecordType"|RecordTypeSource.csv`
`TARGET|SOQLQUERY|"select Id, DeveloperName, SobjectType from RecordType"|RecordTypeTarget.csv`
`TARGET|SOQLQUERY|"select Id from OCE__CustomSettingsMigration__c"|CustomSettingsToDelete.csv`
`TARGET|BULKDELETE|OCE__CustomSettingsMigration__c|CustomSettingsToDelete.csv`
`FILE|REPLACE|{gitroot}CustomSettingsMigration\CustomsettingsMigration.csv|ProfileSource.csv|ProfileTarget.csv|Id|Name`
`FILE|REPLACE|{gitroot}CustomSettingsMigration\CustomsettingsMigration.csv|OrganizationSource.csv|OrganizationTarget.csv|Id|Name`
`FILE|REPLACE|{gitroot}CustomSettingsMigration\CustomsettingsMigration.csv|RecordTypeSource.csv|RecordTypeTarget.csv|Id|DeveloperName+SobjectType`
`TARGET|BULKUPSERT|OCE__CustomSettingsMigration__c|{gitroot}CustomSettingsMigration\CustomSettingsMigration.csv|Id`
 
`--TARGET|BULKUPSERT|OCE__AccountFilter__c|data\{gitroot}Account Filters\Account_Filters_OCEPFGBL-4183_4184.csv|OCE__UniqueIntegrationID__c`
`--TARGET|BULKUPSERT|OCE__AccountFilterSObject__c|{gitroot}Account Filters\Account_Filter_SObjects_OCEPFGBL-4183_4184.csv|OCE__UniqueIntegrationID__c`
`--TARGET|BULKUPSERT|OCE__AccountFilterCriteria__c|{gitroot}Account Filters\Account_Filter_Criteria_OCEPFGBL-4183_4184.csv|OCE__UniqueIntegrationID__c`
`--TARGET|BULKUPSERT|OCE__AccountFilterColumn__c|{gitroot}Account Filters\Account_Filter_Column_OCEPFGBL-4183_4184.csv|OCE__UniqueIntegrationID__c`
 
`--TARGET|BULKUPSERT|OCE__AccountFilter__c|{gitroot}data\Account Filters\OCEPFGBL-4631-4637_4848-4849\Account_Filters.csv|OCE__UniqueIntegrationID__c`
`--TARGET|BULKUPSERT|OCE__AccountFilterSObject__c|{gitroot}data\Account Filters\OCEPFGBL-4631-4637_4848-4849\Account_Filter_SObjects.csv|OCE__UniqueIntegrationID__c`
`--TARGET|BULKUPSERT|OCE__AccountFilterCriteria__c|{gitroot}data\Account Filters\OCEPFGBL-4631-4637_4848-4849\Account_Filter_Criteria.csv|OCE__UniqueIntegrationID__c`
`--TARGET|BULKUPSERT|OCE__AccountFilterColumn__c|{gitroot}data\Account Filters\OCEPFGBL-4631-4637_4848-4849\Account_Filter_Columns.csv|OCE__UniqueIntegrationID__c`
 
`TARGET|APEXEXECUTE|{gitroot}apexscript\AccountFilterScript.apex`