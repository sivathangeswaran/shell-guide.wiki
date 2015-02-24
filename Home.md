
## Client Side ##

This section describes the naming conventions and standards to be followed on the client-side code

In general, camel case must be used for variable names, method names and json properties.

An exception is Request/Response json objects & their properties. Since these are serialized replicas of their server-side equivalents, they would follow the server-side standard, i.e. Pascal casing.

## AngularJS ##

- The App Name should be generic (for e.g. instead of “contactprofile”, it can be “contacts”)
- If we have a two part App Name (folder Name) it should be in camel case, for e.g. “contactProfile”
- All files under Apps will follow camel case notation as general naming convention

### Controllers ###

All the App/Module Controllers defined moduleController.js file, for e.g. demoController.js file. The controllers which are directly mapped against a route will be added into the moduleController.js file. Any controller other than will be added into the Controllers folder with the controller Name. For e.g. refer below

### Templates & Includes ###

- In general, template files are the HTMLs which have the UI construct with binding expressions. That will still holds well, but still we have categorized these files as “templates” and “includes” and placed into respective folders. All the template files referenced directly in the route-config against a route will be placed under “templates” folder. All the other template files (which are included in Directives or added using “ng-include”) will go under “includes” folder
- Template files are the html files which holds the UI elements with the binding scripts. These files should be placed under each Apps “templates” folder and these file names should follows camel case notation in naming with all small letters
- The HTMLs other than which are used in routes, will be added into “includes” folder 
- Template names doesn’t need to prefixed with the App name, rather use the “route” name as a prefix, for e.g. if route is “/create” then template name can be “createProfile.html”
- Files in includes folder, will have the functionality as name of the file
- All the HTML should be created in files and added as template to the Views via route-config file. Any other HTML files which are directly included in into another HTML or as directive, should be added as Includes. There is an “includes” folder in the same level
- The default landing View template is always called as “home.html” and this will be auto-generated with the IRSuite VS templates. Further templates and includes can be manually added as per the requirement under the respective folders


E.g. 

    var globalModule = angular.module("globalModule", [
	    "ui.router",
	    "uirouteManagerModule",
	    "ngRoute",
	    "ngResource",
	    "ui.bootstrap",
	    "validation",
	    "angularFileUpload"
    ]);