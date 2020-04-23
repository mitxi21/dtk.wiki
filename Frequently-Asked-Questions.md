<div id="content" class="view">

<div id="main-content" class="wiki-content group">

**How can I update DTK. Will I lose any data?**

You can always download the latest DTK version from this Confluence space. It comes in two flavours, one without terminal and other with terminal for debug purposes. (dtk.exe and dtk_ts.exe). You can just replace the old dtk.py file with the new one. <u><span style="color: rgb(0,51,102);">All configuration and data will remain untouched and safe</span></u> as it is saved in .dtk and .dtk_config folders in your Users/<Username> folder in your machine.

**<DTK Feature> is not working, but i don't receive any error feedback or log from it.**

If DTK is now showing any error maybe you can obtain more info on what is happening with the dtk_ts.py version. This version opens a terminal while being used that will display the possible error on it. Please copy that into a text file and send contact us in:

**I started a deploy but I closed DTK Deploy frame window.**

If you closed the window before the Deploy was in status "Queued" then the deploy will stop before even reaching Salesforce. If

**I can see in my log panel that sfdx is not updated. Should I update?**

DTK is based in SFDX CLI, so in order to be sure all functionalities are working as they should, we recommend to update it as soon as possible.

If you installed sfdx cli directly, then you can run

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

<pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence"> sfdx update </pre>

</div>

</div>

in CMD,

If you installed sfdx with NPM you can update with:

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

<pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence">npm install --global sfdx-cli</pre>

</div>

</div>

**How does API version affects Retrieve/Deploy**

Salesforce is continuously updating the API with their releases. Currently we are on 46 while answering this question. Metadata retrieve and deploy format can change on API versions and this changes can be traced in [https://developer.salesforce.com/docs/atlas.en-us.220.0.sfdx_cli_reference.meta/sfdx_cli_reference/cli_reference.htm](https://developer.salesforce.com/docs/atlas.en-us.220.0.sfdx_cli_reference.meta/sfdx_cli_reference/cli_reference.htm)

**I receive an error when trying to interact in any way with an Salesforce environment on Retrieve, SOQL, Deploy or Script. ERROR running xxx:xxx:xxx:xxx This org appears to have a problem with its OAuth configuration. Reason: invalid_grant - expired access/refresh token.**

The token that is created first time you add a sandbox into DTK has been expired. This may be related to a change of configuration in the environment. (For example a Refresh from productive environment)

</div>

</div>

</div>

</div>