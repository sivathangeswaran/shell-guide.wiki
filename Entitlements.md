# Introduction #

User Entitlements are handled at different levels in IRSuite- feature, state, webapi,section, link etc which will be explained in detail below.

The entitlements for a user is given by the GCS service.These entitlements are validated against the entitlements for a particular permissionable item.If the user is entitled to access the permissionable item , the access given else IRSuite denies the permission accordingly.

Each permissionable item will have a unique id associated with it
Permissionable item can be a module, feature, state, webapi or link

Examples of modules are IR, Finance etc.

‘Research’ is a feature inside Finance module.Similarly ‘Estimates’ is a feature inside IR

Webapi calls will be grouped inside individual features.

States talk about the routing within a web page.

Links talk about redirection from a module/feature to another

Example: Research can have a link to contact

### Concept of IDs ###

    Type		Id
    ModuleId	010000000
    FeatureId	010100000
    WebbApiId	010110000
    StateId		010120000
    SectionId	010130000

Example for research:

    Module Id: 	20000000
    Feature Id: 20500000
    WebApiIds: 	20510001 – 20519999
    StateIds: 	20520001 – 20529999
    SectionIds: 20530001 – 20539999

# Generating IDs #

If we are adding a new feature –to IRSuite, we need to add the feature under one of the modules ( Financial/IR/Shell), Please refer **EntitlementConfig.xml**

### Generating Feature ID ###

    <Feature Id="700000" Name="Rates" Entitlements="XXXXX" IsXmlConfigured="true">
      <WebApis>
    </WebApis>
    </Feature>

1. The max Feature Id under IR is 60000 , so the feature id of the Rates  will be 70000
     
2. To set the Entitlements , please check UserEntitlements.xml and check with framework team and set the Entitlememnts

3. IsXmlConfigured : If we have an angular app with the Rates and if we have RatesCon-fig.xml , the set true for this, else set as false

### Generating Api Id ###
First of all, we need to set the ModuleId/Service Id( if it doesn’t exists) in the contract as shown below
![](https://github.com/Sivakumaresan/shell-guide/blob/master/content/Entitlements/image1.png)

The moduleId corresponds to the module id in EntitlementConfig.xml and Service Id corre-sponds the Feature Id in EntitlementConfig.xml.

Then we need to set Operation Id for each operation for which [SkipWebApi] attribute is NOT Set. 

Operation Id will be in the incrementing order starting from 1. When we add a new operation, increment the max operation Id by 1 and set it. We need to make an entry for each operation in the EntitlementConfig.xml as well as shown below.
    <Feature Id="500000" Name="Research" Entitlements="Research" IsXmlConfigured="true">
      <WebApis>
    <WebApi Id="1" Entitltments =”XXXX”></WebApi>
    <WebApi Id="2"></WebApi>

We can manually set the entitlements if it’s different from parent (feature entitlements).

Then we save the contract and the controller is updated as shown below

![](https://github.com/Sivakumaresan/shell-guide/blob/master/content/Entitlements/image2.png)

So the OperationId in the contract becomes the ApiId in the Controller


### Generating Api Id for Extended Controller ###
As you are aware VSX doesn’t  update  the extended controllers, so we need to manually set the Api Ids in extended controllers

The Api Id in Extended Controllers starts with 501.
![](https://github.com/Sivakumaresan/shell-guide/raw/master/content/Entitlements/image3.png)

**We need to make an entry in the EntitlementConfig.xml as we ll as shown below**

    <Feature Id="100000" Name="watchlist" Entitlements="IR Desktop" IsCommmonCompo-nent="true" IsXmlConfigured="true">
      <WebApis>
	    <WebApi Id="1"></WebApi>
	    <WebApi Id="501"></WebApi>
	    <WebApi Id="502"></WebApi>
	    <WebApi Id="503"></WebApi>
	    <WebApi Id="504"></WebApi>
	    <WebApi Id="505"></WebApi>
	    <WebApi Id="506"></WebApi>
	    <WebApi Id="507"></WebApi>
	    <WebApi Id="508"></WebApi>
	    <WebApi Id="509"></WebApi>
      </WebApis>
    </Feature>

### Generating State IDs ###

State Id s are mentioned in appConfig.xml ( Example : researchConfig.xml)

    <States>
    	<State Id="1" Name="research" Url="/research" TemplateUrl="researchHome.html" Controller="researchController" Entitlements="Research">
	      	<ChildStates>
		    <!-- Internal states -->
		    <State Id="11" Name="reports" Url="/reports" TemplateUrl="reports.html" Con-troller="reportsController" />
		    <State Id="12" Name="report" Url="/report/:docId/:docType" Tem-plateUrl="report.html" Controller="reportController" />
		    <State Id="13" Name="view" Url="/view/:docId/:docType" Tem-plateUrl="viewReport.html" Controller="viewReportController" />
	      	</ChildStates>
	    </State>
      </States>

State Ids starting with one and will be incremented by 1. If we have child states, we need to set the states as shown in the above Example. We DON’T NEED to update the state ids in EntitlementConfig.xml

### Generating Section IDs ###

Section Ids will be used to enable/disable or show/hide a particular section in the UI. Section Id s has to set in the *Config.xml as shown below

    <Sections>
    	<Section Id="1" Name="Research" Entitlements="Research" />
    	<Section Id="2" Name="Estimate" Entitlements="Estimates" />
  	</Sections>

We DON’T NEED to update the section ids in EntitlementConfig.xml

### Generating unique IDs ###

This is a very important part of entitlements implementation. As mentioned earlier, each permissionable item will have a unique id associated with it and we use that id for entitle-ment check. 

We have a method : EntitlementHelper. GetEntitledItemId(int moduleId, int featureId, int id, EntitledItemType entitlementType)

Which will generate the unique in the server

**Module Id**

Suppose Module Id : 20000000

Unique Id for the Module is 20000000

**Feature Id**

Suppose Module Id : 20000000 ,FeatureId :  500000

Unique Id for the Feature is 20500000 which is ModuleId + FeatureId

**ApiId**

Suppose Module Id : 20000000 ,FeatureId :  500000 , Api :  1

Unique Id for the Feature is : 20510001 we append 1 for 5th position from right for apid ids

**StateId**

Suppose Module Id : 20000000 ,FeatureId :  500000 , StateId :  1

Unique Id for the Feature is : 20520001 we append 2 for 5th position from right for apid ids

**Section Id**

Suppose Module Id : 20000000 ,FeatureId :  500000 , SectionId :  1

Unique Id for the Feature is : 20530001 we append 3 for 5th position from right for apid ids

# Entitlement check #

### Server Side Entitlement Check ###

Entitlement Check at the servercan be achieved though the following method

**EntitlementHelper. IsEntitled(int itemId, string userEntitlements)**


User Entitlements can be retrieved from 

    var userEntitlements = CorpContext.Current.IsNotNull() ? CorpCon-text.Current.Entitlements : null;

### Client Side Entitlement Check ###

**1. Enable/Disable a section/url/state etc**

CorpEnable directive can be used to enable/disable a html control as shown below

  	<div>
	    <h2>Disable link based on permission-corp-enable="30400099"</h2>
	    <a href="" corp-enable="30400099" ng-click="">Test- Disabled</a>
    </div>

The id can be generated as mentioned in the previous section

**2. Show/Hide a section/url/state etc**

CorpShowHide directive can be used to enable/disable a html control as shown below

    <section class="estimates" corp-showhide="10303002"><corp-peer-estimates></corp-peer-estimates></section>
The id can be generated as mentioned in the previous section.

**3. Other requirements like display messages**

We can use the following piece of code to do entitlement check

    corp.ui.navigation.isPermissioned(10303002)

# Trouble shooting #

**1.	How to check the current entitlements for the user**

Server side : CorpContext.Current.Entitlements

Client side : userContext.CustomProperties 

![](https://github.com/Sivakumaresan/shell-guide/raw/master/content/Entitlements/image4.png)

Or check the page source

![](https://github.com/Sivakumaresan/shell-guide/raw/master/content/Entitlements/image5.png)
 
**2.	How to check a specific Ids have permission in client**

All the entitlement ids( states, section,links)  for an angular app are loaded in a vari-able – permissionModel

Permissions for contact for th user vent-decorp39 is shown below

![](https://github.com/Sivakumaresan/shell-guide/raw/master/content/Entitlements/image6.png)

**3.	Permission for Header components in client side**

All the entitlement ids( states, section,links)  for an header components are loaded in a variable – headerPermissionModel

 ![](https://github.com/Sivakumaresan/shell-guide/raw/master/content/Entitlements/image7.png)