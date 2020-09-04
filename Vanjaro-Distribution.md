Vanjaro Platform includes a minimal copy of DNN for optimized and seamless UX. 


### What is a minimal copy of DNN? 
A minimal copy of DNN is simply the DNN Install Package from which all optional extensions are removed that are no longer needed in Vanjaro. These extensions include core modules, libraries such as Telerik, KnockoutJS, and so on. A simple [batch file](https://github.com/vanjarosoftware/Vanjaro.Platform/blob/develop/DesktopModules/Vanjaro/UXManager/Library/DoPackages/VanjaroUXManagerLibrary.bat#L417) automates this process. 

Vanjaro includes a replacement for most DNN features such as Users, Roles, & Assets Management. The following features are not currently available in Vanjaro:

* Journal
* Social Groups
* Member Directory

_This is not an comprehensive and list will be continuously updated._