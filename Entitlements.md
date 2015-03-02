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
