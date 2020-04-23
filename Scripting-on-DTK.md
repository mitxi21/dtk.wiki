<div id="page">

<div id="main" class="aui-page-panel">

<div id="main-header">

<div id="breadcrumb-section">1\. <span>[DTK](index.html)</span> 2\. <span>[Deployment Tool Kit](Deployment-Tool-Kit_309660126.html)</span></div>

# <span id="title-text">DTK : Scripting on DTK</span></div>

<div id="content" class="view">

<div id="main-content" class="wiki-content group">DTK is able to execute scripts, this makes it a very powerful tool for the industrialization of processes. DTK interprets its own scripting language. * **Each line can contain one instruction.** * The **SOURCE** and **TARGET** keywords refer to the sandboxes you have selected in the fields in the Retrieve and Deploy windows. There are instructions that are oriented to an environment, if you put SOURCE in the instruction, it will be to the environment that is selected in the Source field. * All fields <file_name>or <file>will search in the current workspace. If the file is inside a folder, this field accepts route input: Example: _CustomSettingsMigration\CustomsettingsMigration.csv_ * If the script is going to be included as Pre Script or Post Script and used in a Deploy from GIT then it can reference the repository root folder with **{gitroot}.** Example: _{gitroot}CustomSettingsMigration\CustomsettingsMigration.csv_ * Some instrucctions needs keywords along them so they can be identified by DTK this works will be in CAPS. We will name the variables as <variable_name>so you can distinguish them from keywords. * Script lines can be commented using "--" and DTK will ignore them The available instructions are the following: ## **1. File processing:** ## **REPLACE:** The purpose of this instruction is to replace information from column <replace_column>of <replace_file>with information from column <replace_column>of <target_compare_file>, but only when <replace column="">of <replace_file>and <source_compare_file>match, and <match_column>of <source_compare_file>and <target_compare_file>match as well.

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;">**Replace structure**</div>

<div class="codeContent panelContent pdl">

<pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence">FILE|REPLACE|<replace_file>|<source_compare_file|<target_compare_file>|<replace_column>|<match_column></match_column></replace_column></source_compare_file|<target_compare_file></replace_file></pre>

</div>

</div>

<div class="confluence-information-macro confluence-information-macro-information">Tip<span class="aui-icon aui-icon-small aui-iconfont-info confluence-information-macro-icon"></span>

<div class="confluence-information-macro-body">This instruction also accepts multiple <match_column>parameter with "+", for example:

<div class="table-wrap">

<table class="wrapped confluenceTable"><colgroup><col></colgroup>

<tbody>

<tr>

<td class="confluenceTd">FILE|REPLACE|<replace_file>|<source_compare_file|<target_compare_file>|<replace_column>|**<span style="color: rgb(255,0,0);">Id+Name</span>**</replace_column></source_compare_file|<target_compare_file></replace_file></td>

</tr>

</tbody>

</table>

</div>

Being that <match_column>a concatenation of those 2 columns.</match_column></match_column></div>

</div>

It may seem a little complex, but for that we will give an applied example: _The development team has finished and we want to deploy the improvements we have in the Config environment to the QA environment so that the QA team can test them._ _The changes are Custom Settings so we need to export the Custom Settings from Config and Import them into QA._ _We can see that some Custom Settings refer to "Ids" and in Salesforce each environment has its own Ids. For config Custom Settings to work in QA we have to change those Config references to QA references._

<div class="table-wrap">

<table class="relative-table wrapped confluenceTable" style="width: 60.8256%;"><colgroup><col style="width: 24.0681%;"><col style="width: 13.3776%;"><col style="width: 6.46018%;"><col style="width: 7.56235%;"><col style="width: 2.34245%;"><col style="width: 8.61625%;"><col style="width: 13.3776%;"><col style="width: 2.34245%;"><col style="width: 8.61625%;"><col style="width: 13.218%;"></colgroup>

<tbody>

<tr>

<td class="highlight-red confluenceTd" colspan="4" data-highlight-colour="red" style="text-align: center;"><replace_file>CustomSettingsMigration.csv (Custom Setting extraction from Config)</replace_file></td>

<td colspan="1" style="text-align: center;" class="confluenceTd"></td>

<td class="highlight-blue confluenceTd" colspan="2" data-highlight-colour="blue" style="text-align: center;"><source_compare_file>ProfileSource.csv (Profile Object extraction from CONFIG)</source_compare_file></td>

<td colspan="1" style="text-align: center;" class="confluenceTd"></td>

<td class="highlight-yellow confluenceTd" colspan="2" data-highlight-colour="yellow" style="text-align: center;"><target_compare_file>ProfileTarget.csv (Profile Object extraction from QA)</target_compare_file></td>

</tr>

<tr>

<th class="highlight-red confluenceTh" data-highlight-colour="red" style="text-align: center;">CustomSettingName</th>

<th class="highlight-red confluenceTh" data-highlight-colour="red" style="text-align: center;">ProfileId</th>

<th class="highlight-red confluenceTh" data-highlight-colour="red" style="text-align: center;">Is_Active</th>

<th class="highlight-red confluenceTh" data-highlight-colour="red" style="text-align: center;">Is_Editable</th>

<th colspan="1" style="text-align: center;" class="confluenceTh"></th>

<th class="highlight-blue confluenceTh" colspan="1" data-highlight-colour="blue" style="text-align: center;">ProfileName</th>

<th class="highlight-blue confluenceTh" colspan="1" data-highlight-colour="blue" style="text-align: center;">ProfileId</th>

<th colspan="1" style="text-align: center;" class="confluenceTh"></th>

<th class="highlight-yellow confluenceTh" colspan="1" data-highlight-colour="yellow" style="text-align: center;">ProfileName</th>

<th class="highlight-yellow confluenceTh" colspan="1" data-highlight-colour="yellow" style="text-align: center;">ProfileId</th>

</tr>

<tr>

<td class="highlight-red confluenceTd" data-highlight-colour="red" style="text-align: center;">OCE__ActivityHistoryUserObjectSelection__c</td>

<td class="highlight-red confluenceTd" data-highlight-colour="red" style="text-align: center;"><span style="color: rgb(153,51,102);" title="">**a1N0E000000UxlSUAS**</span></td>

<td class="highlight-red confluenceTd" data-highlight-colour="red" style="text-align: center;">Yes</td>

<td class="highlight-red confluenceTd" data-highlight-colour="red" style="text-align: center;">No</td>

<td colspan="1" style="text-align: center;" class="confluenceTd"></td>

<td class="highlight-blue confluenceTd" colspan="1" data-highlight-colour="blue" style="text-align: center;"><span style="color: rgb(51,153,102);">**IQVIA_REP**</span></td>

<td class="highlight-blue confluenceTd" colspan="1" data-highlight-colour="blue" style="text-align: center;"><span style="color: rgb(255,102,0);">**a1N0E000000UxlSUAR**</span></td>

<td colspan="1" style="text-align: center;" class="confluenceTd"></td>

<td class="highlight-yellow confluenceTd" colspan="1" data-highlight-colour="yellow" style="text-align: center;">**<span style="color: rgb(51,153,102);">IQVIA_REP</span>**</td>

<td class="highlight-yellow confluenceTd" colspan="1" data-highlight-colour="yellow" style="text-align: center;">**<span style="color: rgb(255,0,255);">0051r000007n44xAAA</span>**</td>

</tr>

<tr>

<td class="highlight-red confluenceTd" data-highlight-colour="red" style="text-align: center;">OCE__ActivityHistoryUserObjectSelection__c</td>

<td class="highlight-red confluenceTd" data-highlight-colour="red" style="text-align: center;"><span style="color: rgb(255,102,0);" title="">**a1N0E000000UxlSUAR**</span></td>

<td class="highlight-red confluenceTd" data-highlight-colour="red" style="text-align: center;">No</td>

<td class="highlight-red confluenceTd" data-highlight-colour="red" style="text-align: center;">No</td>

<td colspan="1" style="text-align: center;" class="confluenceTd"></td>

<td class="highlight-blue confluenceTd" colspan="1" data-highlight-colour="blue" style="text-align: center;">**<span style="color: rgb(0,0,255);">IQVIA_DM</span>**</td>

<td class="highlight-blue confluenceTd" colspan="1" data-highlight-colour="blue" style="text-align: center;"><span style="color: rgb(153,51,102);">**a1N0E000000UxlSUAS**</span></td>

<td colspan="1" style="text-align: center;" class="confluenceTd"></td>

<td class="highlight-yellow confluenceTd" colspan="1" data-highlight-colour="yellow" style="text-align: center;"><span style="color: rgb(0,0,255);">**IQVIA_DM**</span></td>

<td class="highlight-yellow confluenceTd" colspan="1" data-highlight-colour="yellow" style="text-align: center;"><span style="color: rgb(255,0,255);">**0051r000007n44xAAB**</span></td>

</tr>

</tbody>

</table>

</div>

_If we launch this instrucction:_

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;">**REPLACE Example Scriptline**</div>

<div class="codeContent panelContent pdl">

<pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence">FILE|REPLACE|CustomSettingsMigration.csv|ProfileSource.csv|ProfileTarget.csv|ProfileId|ProfileName</pre>

</div>

</div>

_It will replace those QA Ids in the CustomSettingsMigration file:_

<div class="table-wrap">

<table class="wrapped confluenceTable"><colgroup><col><col><col><col></colgroup>

<tbody>

<tr>

<td class="highlight-green confluenceTd" colspan="4" data-highlight-colour="green" style="text-align: center;"><replace_file>CustomSettingsMigration.csv (Custom Settings extraction ready to be imported in QA)</replace_file></td>

</tr>

<tr>

<th class="highlight-green confluenceTh" data-highlight-colour="green" style="text-align: center;">CustomSettingName</th>

<th class="highlight-green confluenceTh" data-highlight-colour="green" style="text-align: center;">ProfileId</th>

<th class="highlight-green confluenceTh" data-highlight-colour="green" style="text-align: center;">Is_Active</th>

<th class="highlight-green confluenceTh" data-highlight-colour="green" style="text-align: center;">Is_Editable</th>

</tr>

<tr>

<td class="highlight-green confluenceTd" data-highlight-colour="green" style="text-align: center;">OCE__ActivityHistoryUserObjectSelection__c</td>

<td class="highlight-green confluenceTd" data-highlight-colour="green" style="text-align: center;"><span style="color: rgb(255,0,255);">**<span title="">0051r000007n44xAAA</span>**</span></td>

<td class="highlight-green confluenceTd" data-highlight-colour="green" style="text-align: center;">Yes</td>

<td class="highlight-green confluenceTd" data-highlight-colour="green" style="text-align: center;">No</td>

</tr>

<tr>

<td class="highlight-green confluenceTd" data-highlight-colour="green" style="text-align: center;">OCE__ActivityHistoryUserObjectSelection__c</td>

<td class="highlight-green confluenceTd" data-highlight-colour="green" style="text-align: center;"><span style="color: rgb(255,0,255);">**<span title="">0051r000007n44xAAB</span>**</span></td>

<td class="highlight-green confluenceTd" data-highlight-colour="green" style="text-align: center;">No</td>

<td class="highlight-green confluenceTd" data-highlight-colour="green" style="text-align: center;">No</td>

</tr>

</tbody>

</table>

</div>

_The file is now ready for deploy in the QA environment._ ## **COPY:** The purpose of this instruction is to copy from column <source_column>of <source_compare_file>to column <target_column>of <result_file>, but only when <match_column>of <source_compare_file>and <target_compare_file>match. <result_file>will be an "updated" <target_compare_file>with the copied data from<source_compare_file>

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;">**Copy Structure**</div>

<div class="codeContent panelContent pdl">

<pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence">FILE|COPY|<result_file>|<source_compare_file>|<target_compare_file>|<source_column>|<target_column>|<match_column></match_column></target_column></source_column></target_compare_file></source_compare_file></result_file></pre>

</div>

</div>

<div class="confluence-information-macro confluence-information-macro-information">result_file<span class="aui-icon aui-icon-small aui-iconfont-info confluence-information-macro-icon"></span>

<div class="confluence-information-macro-body"><result_file>**can exist or not**, it will be created as a copy of <target_compare_file>with the updated copied values</target_compare_file></result_file></div>

</div>

<div class="confluence-information-macro confluence-information-macro-information">Tip<span class="aui-icon aui-icon-small aui-iconfont-info confluence-information-macro-icon"></span>

<div class="confluence-information-macro-body">This instruction also accepts multiple <match_column>and <source_column>parameter with "+", for example:

<div class="table-wrap">

<table class="wrapped confluenceTable"><colgroup><col></colgroup>

<tbody>

<tr>

<td class="confluenceTd">FILE|COPY|<result_file>|<source_compare_file>|<target_compare_file>|<span style="color: rgb(255,0,0);">**Name+Type**</span>|<target_column>|<span style="color: rgb(255,0,0);">**Id+ProfileId**</span></target_column></target_compare_file></source_compare_file></result_file></td>

</tr>

</tbody>

</table>

</div>

This will copy the contents of Name & Type concatenated into rows where the Id and the ProfileId matches at the same time.</source_column></match_column></div>

</div>

It may seem a little complex, but for that we will give an applied example: _The development want to update the OCE__Product__C object data with external ids in their environment, so the management of data is easier and cross-environments. _ _OCE__UniqueIntegrationId__C is empty and is the field they want to update with some value. They are thinking that it would be nice that this external id is generated based on a concatenation of the Name and the OCE__ProductCode__c _ _They extract with this query a csv file containing Product fields. We will call the csv file _

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

<pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: sql; gutter: false; theme: Confluence" data-theme="Confluence">SELECT Id, Name, OCE__ProductCode__c, OCE__UniqueIntegrationId__c FROM OCE__Product__C</pre>

</div>

</div>

_In this example case <**source_compare_file**> and <**target_compare_file**> will be the same, because we can get all the info we need from the same object._

<div class="table-wrap">

<table class="relative-table wrapped confluenceTable" style="width: 91.4857%;"><colgroup><col style="width: 7.1631%;"><col style="width: 8.89216%;"><col style="width: 11.762%;"><col style="width: 1.58378%;"><col style="width: 6.459%;"><col style="width: 7.64349%;"><col style="width: 8.89216%;"><col style="width: 11.762%;"><col style="width: 1.55704%;"><col style="width: 6.459%;"><col style="width: 7.1631%;"><col style="width: 8.89216%;"><col style="width: 11.7585%;"></colgroup>

<tbody>

<tr>

<td class="highlight-red confluenceTd" colspan="3" data-highlight-colour="red" style="text-align: center;"><result_file>  Product.csv (can exists, or be created on execution)</result_file></td>

<td colspan="1" style="text-align: center;" class="confluenceTd"></td>

<td class="highlight-blue confluenceTd" colspan="4" data-highlight-colour="blue" style="text-align: center;"><source_compare_file>ProductExtract.csv (Names extraction from CONFIG)</source_compare_file></td>

<td colspan="1" style="text-align: center;" class="confluenceTd"></td>

<td class="highlight-yellow confluenceTd" colspan="4" data-highlight-colour="yellow" style="text-align: center;"><target_compare_file>ProductExtract.csv (Profile Object extraction from QA)</target_compare_file></td>

</tr>

<tr>

<th class="highlight-red confluenceTh" data-highlight-colour="red" style="text-align: center;">Name</th>

<th class="highlight-red confluenceTh" data-highlight-colour="red" style="text-align: center;">OCE__ProductCode__c</th>

<th class="highlight-red confluenceTh" colspan="1" data-highlight-colour="red" style="text-align: center;">OCE__UniqueIntegrationId__C</th>

<th colspan="1" style="text-align: center;" class="confluenceTh"></th>

<th class="highlight-blue confluenceTh" colspan="1" data-highlight-colour="blue" style="text-align: center;">Id<match_field></match_field></th>

<th class="highlight-blue confluenceTh" colspan="1" data-highlight-colour="blue" style="text-align: center;"><span style="color: rgb(255,102,0);">Name</span><span style="color: rgb(255,102,0);"></span></th>

<th class="highlight-blue confluenceTh" colspan="1" data-highlight-colour="blue" style="text-align: center;"><span style="color: rgb(255,102,0);">OCE__ProductCode__c</span><span style="color: rgb(255,102,0);"></span></th>

<th class="highlight-blue confluenceTh" colspan="1" data-highlight-colour="blue" style="text-align: center;">OCE__UniqueIntegrationId__C</th>

<th colspan="1" style="text-align: center;" class="confluenceTh"></th>

<th class="highlight-yellow confluenceTh" colspan="1" data-highlight-colour="yellow" style="text-align: center;">Id<match_field></match_field></th>

<th class="highlight-yellow confluenceTh" colspan="1" data-highlight-colour="yellow" style="text-align: center;">Name</th>

<th class="highlight-yellow confluenceTh" colspan="1" data-highlight-colour="yellow" style="text-align: center;">OCE__ProductCode__c</th>

<th class="highlight-yellow confluenceTh" colspan="1" data-highlight-colour="yellow" style="text-align: center;"><span style="color: rgb(255,0,0);">OCE__UniqueIntegrationId__C</span><span style="color: rgb(255,0,0);"><target_column></target_column></span></th>

</tr>

<tr>

<td class="highlight-red confluenceTd" data-highlight-colour="red" style="text-align: center;"><span style="color: rgb(0,51,102);" title="">POLUTIL</span></td>

<td class="highlight-red confluenceTd" data-highlight-colour="red" style="text-align: center;">P23</td>

<td class="highlight-red confluenceTd" colspan="1" data-highlight-colour="red" style="text-align: center;"></td>

<td colspan="1" style="text-align: center;" class="confluenceTd"></td>

<td class="highlight-blue confluenceTd" colspan="1" data-highlight-colour="blue" style="text-align: center;"><span style="color: rgb(51,153,102);">**52342431**</span></td>

<td class="highlight-blue confluenceTd" colspan="1" data-highlight-colour="blue" style="text-align: center;"><span style="color: rgb(255,102,0);">**POLUTIL**</span></td>

<td class="highlight-blue confluenceTd" colspan="1" data-highlight-colour="blue" style="text-align: center;"><span style="color: rgb(255,102,0);">**P23**</span></td>

<td class="highlight-blue confluenceTd" colspan="1" data-highlight-colour="blue" style="text-align: center;"></td>

<td colspan="1" style="text-align: center;" class="confluenceTd"></td>

<td class="highlight-yellow confluenceTd" colspan="1" data-highlight-colour="yellow" style="text-align: center;">**<span style="color: rgb(51,153,102);"><span style="color: rgb(51,153,102);">52342431</span></span>**</td>

<td class="highlight-yellow confluenceTd" colspan="1" data-highlight-colour="yellow" style="text-align: center;"><span style="color: rgb(0,51,102);">POLUTIL</span></td>

<td class="highlight-yellow confluenceTd" colspan="1" data-highlight-colour="yellow" style="text-align: center;">P23</td>

<td class="highlight-yellow confluenceTd" colspan="1" data-highlight-colour="yellow" style="text-align: center;"></td>

</tr>

<tr>

<td class="highlight-red confluenceTd" data-highlight-colour="red" style="text-align: center;"><span style="color: rgb(0,51,102);" title="">XENOMORPHINE</span></td>

<td class="highlight-red confluenceTd" data-highlight-colour="red" style="text-align: center;">X17</td>

<td class="highlight-red confluenceTd" colspan="1" data-highlight-colour="red" style="text-align: center;"></td>

<td colspan="1" style="text-align: center;" class="confluenceTd"></td>

<td class="highlight-blue confluenceTd" colspan="1" data-highlight-colour="blue" style="text-align: center;">**<span style="color: rgb(0,0,255);">54311234</span>**</td>

<td class="highlight-blue confluenceTd" colspan="1" data-highlight-colour="blue" style="text-align: center;"><span style="color: rgb(255,102,0);">**XENOMORPHINE**</span></td>

<td class="highlight-blue confluenceTd" colspan="1" data-highlight-colour="blue" style="text-align: center;"><span style="color: rgb(255,102,0);">**X17**</span></td>

<td class="highlight-blue confluenceTd" colspan="1" data-highlight-colour="blue" style="text-align: center;"></td>

<td colspan="1" style="text-align: center;" class="confluenceTd"></td>

<td class="highlight-yellow confluenceTd" colspan="1" data-highlight-colour="yellow" style="text-align: center;">**<span style="color: rgb(0,0,255);"><span style="color: rgb(0,0,255);">54311234</span></span>**</td>

<td class="highlight-yellow confluenceTd" colspan="1" data-highlight-colour="yellow" style="text-align: center;"><span style="color: rgb(0,51,102);">XENOMORPHINE</span></td>

<td class="highlight-yellow confluenceTd" colspan="1" data-highlight-colour="yellow" style="text-align: center;">X17</td>

<td class="highlight-yellow confluenceTd" colspan="1" data-highlight-colour="yellow" style="text-align: center;"></td>

</tr>

</tbody>

</table>

</div>

_If we launch this script line:_

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;">**COPY Example Scriptline**</div>

<div class="codeContent panelContent pdl">

<pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence">FILE|COPY|Product.csv|ProductExtract.csv|ProductExtract.csv|Name+OCE__ProductCode__c|OCE__UniqueIntegrationID__c|Id</pre>

</div>

</div>

_The <result_file>after execution appears as:_

<div class="table-wrap">

<table class="relative-table wrapped confluenceTable" style="width: 25.4222%;"><colgroup><col style="width: 25.75%;"><col style="width: 31.9776%;"><col style="width: 42.2853%;"></colgroup>

<tbody>

<tr>

<td class="highlight-green confluenceTd" colspan="3" data-highlight-colour="green" style="text-align: center;" title="Color de fondo: Verde"><result_file>Product.csv (can exists, or be created on execution)</result_file></td>

</tr>

<tr>

<th class="highlight-green confluenceTh" data-highlight-colour="green" style="text-align: center;" title="Color de fondo: Verde">Name</th>

<th class="highlight-green confluenceTh" data-highlight-colour="green" style="text-align: center;" title="Color de fondo: Verde">OCE__ProductCode__c</th>

<th class="highlight-green confluenceTh" colspan="1" data-highlight-colour="green" style="text-align: center;" title="Color de fondo: Verde">OCE__UniqueIntegrationId__C</th>

</tr>

<tr>

<td class="highlight-green confluenceTd" data-highlight-colour="green" style="text-align: center;" title="Color de fondo: Verde"><span style="color: rgb(0,51,102);" title="">POLUTIL</span></td>

<td class="highlight-green confluenceTd" data-highlight-colour="green" style="text-align: center;" title="Color de fondo: Verde">P23</td>

<td class="highlight-green confluenceTd" colspan="1" data-highlight-colour="green" style="text-align: center;" title="Color de fondo: Verde"><span style="color: rgb(255,0,255);">**POLUTIL_P23**</span></td>

</tr>

<tr>

<td class="highlight-green confluenceTd" data-highlight-colour="green" style="text-align: center;" title="Color de fondo: Verde"><span style="color: rgb(0,51,102);" title="">XENOMORPHINE</span></td>

<td class="highlight-green confluenceTd" data-highlight-colour="green" style="text-align: center;" title="Color de fondo: Verde">X17</td>

<td class="highlight-green confluenceTd" colspan="1" data-highlight-colour="green" style="text-align: center;" title="Color de fondo: Verde"><span style="color: rgb(255,0,255);">**XENOMORPHINE_X17**</span></td>

</tr>

</tbody>

</table>

</div>

_The file is updated with an external Id now._ ## **2\. Data Processing:** ## **SOQLQUERY:** The purpose of this instruction is to query a Salesforce environment and copy that data into a csv file. This queries have to be in Salesforce SOQL language, and it is susceptible to it's limitations. More information can be found here: [SOQL Documentation](https://developer.salesforce.com/docs/atlas.en-us.soql_sosl.meta/soql_sosl/) Format will be delimited by comma, with double quotes when it is necesary.

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;">**SOQLQUERY Structure**</div>

<div class="codeContent panelContent pdl">

<pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence">SOURCE/TARGET|SOQLQUERY|<soql_query>|<file_name></file_name></soql_query></pre>

</div>

</div>

SOURCE/TARGET will determine the sandbox where the query will be executed.

<div class="confluence-information-macro confluence-information-macro-information">result_file<span class="aui-icon aui-icon-small aui-iconfont-info confluence-information-macro-icon"></span>

<div class="confluence-information-macro-body"><soql_query>has to be between double quotes.</soql_query></div>

</div>

An example would be the following: _Dev team wants to extract OCE__Rating__c object to compare it to a file they are maintaining with the correct ratings._

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;">**SOQLQUERY Example Scriptline**</div>

<div class="codeContent panelContent pdl">

<pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence">SOURCE|SOQLQUERY|"select, Name, OCE__FieldName__c, OCE__JsonData__c, OCE__JsonMetadata__c, OCE__Label__c, OCE__UniqueIntegrationID__c from OCE__Rating__c"|Rating.csv</pre>

</div>

</div>

_After executing this scriptline a **Rating.csv** file will be created with this query data from SOURCE environment_ ## **BULKDELETE:** ThIs instructions make possible the bulk delete of records in a Salesforce environment. The file must be a CSV file with only one column: "Id".

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;">**BULKDELETE Structure**</div>

<div class="codeContent panelContent pdl">

<pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence">SOURCE/TARGET|BULKDELETE|<sobject_name>|<file_name>|<wait_time></wait_time></file_name></sobject_name></pre>

</div>

</div>

<sobject_name>should be filled with the complete sobject name. <wait_time>let's the user choose the time in minutes that console is going to wait for the process to finish. As the DTK scripting language is going to execute line by line we recommend introducing a time that would last longer than the estimate execution. As soon as the process is finished the console will unlock regardless of the resting waiting time, and will continue with the next execution. Example BULKDELETE csv file:

<div class="table-wrap">

<table class="wrapped confluenceTable"><colgroup><col></colgroup>

<tbody>

<tr>

<th class="confluenceTh">Id</th>

</tr>

<tr>

<td class="confluenceTd">lñkfa091u32okjñlka</td>

</tr>

<tr>

<td colspan="1" class="confluenceTd">lkasjdf01po3kj4ñañ</td>

</tr>

<tr>

<td colspan="1" class="confluenceTd">oaksjd02lsldkfjañlk</td>

</tr>

<tr>

<td colspan="1" class="confluenceTd">a09dfjñ1lkdñalksdf</td>

</tr>

</tbody>

</table>

</div>

An example execution can be:

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;">**BULKDELETE Example Scriptline**</div>

<div class="codeContent panelContent pdl">

<pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence">TARGET|BULKDELETE|OCE__CustomSettingsMigration__c|CustomSettingsToDelete.csv|3</pre>

</div>

</div>

## **BULKUPSERT:** ThIs instruction make possible the bulk upsert of records in a Salesforce environment.

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;">**BULKUPSERT Structure**</div>

<div class="codeContent panelContent pdl">

<pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence">SOURCE/TARGET|BULKUPSERT|<sobject_name>|<file_name>|<id_column>|<wait_time></wait_time></id_column></file_name></sobject_name></pre>

</div>

</div>

<sobject_name>should be filled with the complete sobject name. <id_column>the column name of the external ID. <wait_time>let's the user choose the time in minutes that console is going to wait for the process to finish. As the DTK scripting language is going to execute line by line we recommend introducing a time that would last longer than the estimate execution. As soon as the process is finished the console will unlock regardless of the resting waiting time, and will continue with the next execution. Example BULKUPSERT csv file:

<div class="table-wrap">

<table class="wrapped confluenceTable"><colgroup><col><col><col><col></colgroup>

<tbody>

<tr>

<th class="confluenceTh">Id</th>

<th colspan="1" class="confluenceTh">Name</th>

<th colspan="1" class="confluenceTh">Type</th>

<th colspan="1" class="confluenceTh">OCE__UniqueIntegrationId__c</th>

</tr>

<tr>

<td class="confluenceTd">lñkfa091u32okjñlka</td>

<td colspan="1" class="confluenceTd">Test 1</td>

<td colspan="1" class="confluenceTd">A</td>

<td colspan="1" class="confluenceTd">TEST1</td>

</tr>

<tr>

<td colspan="1" class="confluenceTd">lkasjdf01po3kj4ñañ</td>

<td colspan="1" class="confluenceTd">Test 2</td>

<td colspan="1" class="confluenceTd">B</td>

<td colspan="1" class="confluenceTd">TEST2</td>

</tr>

<tr>

<td colspan="1" class="confluenceTd">oaksjd02lsldkfjañlk</td>

<td colspan="1" class="confluenceTd">Test 3</td>

<td colspan="1" class="confluenceTd">C</td>

<td colspan="1" class="confluenceTd">TEST3</td>

</tr>

<tr>

<td colspan="1" class="confluenceTd">a09dfjñ1lkdñalksdf</td>

<td colspan="1" class="confluenceTd">Test 4</td>

<td colspan="1" class="confluenceTd">D</td>

<td colspan="1" class="confluenceTd">TEST4</td>

</tr>

</tbody>

</table>

</div>

An example execution can be:

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;">**BULKUPSERT Example Scriptline**</div>

<div class="codeContent panelContent pdl">

<pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence">TARGET|BULKUPSERT|TestObject__c|TestData.csv|OCE__UniqueIntegrationId__c|3</pre>

</div>

</div>

## **RECORDCREATE / RECORDDELETE / RECORDUPDATE:** Coming soon. Meanwhile BULKUPSERT & BULKDELETE can be used instead. ## **3\. Other** ## **APEXEXECUTE:** ThIs instruction make possible the execution of apex code from a local file. Apex executions will ocur sequencially.

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;">**APEXEXECUTE Structure**</div>

<div class="codeContent panelContent pdl">

<pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence">SOURCE/TARGET|APEXEXECUTE|</pre>

</div>

</div>

An example execution**: **

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;">**APEXEXECUTE Example Scriptline**</div>

<div class="codeContent panelContent pdl">

<pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence">TARGET|APEXEXECUTE|{gitroot}apexscript\AccountFilterScript.apex</pre>

</div>

</div>

## **DEPLOYZIP:** Coming soon.</wait_time></id_column></sobject_name></wait_time></sobject_name></result_file></source_compare_file></target_compare_file></result_file></target_compare_file></source_compare_file></match_column></result_file></target_column></source_compare_file></source_column></target_compare_file></source_compare_file></match_column></source_compare_file></replace_file></replace></target_compare_file></replace_column></replace_file></replace_column></variable_name></file></file_name></div>

</div>

</div>

</div>