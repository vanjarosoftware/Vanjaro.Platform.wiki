Vanjaro Platform includes a minimal copy of DNN for optimized and seamless UX. 


### What is a minimal copy of DNN? 
A minimal copy of DNN is simply the DNN Install Package from which all optional extensions are removed that are no longer needed in Vanjaro. These extensions include core modules, libraries such as Telerik, KnockoutJS, and so on. A simple [batch file](https://github.com/vanjarosoftware/Vanjaro.Platform/blob/develop/DesktopModules/Vanjaro/UXManager/Library/DoPackages/VanjaroUXManagerLibrary.bat#L417) automates this process. 

Vanjaro includes a replacement for most DNN features such as Users, Roles, & Assets Management. The following features are not currently available in Vanjaro:

* Journal
* Social Groups
* Member Directory

_This is not a comprehensive list and will be continuously updated._

### How to upgrade Vanjaro Platform? 
It's strongly recommended that you backup your entire site prior to performing an upgrade. Make sure both the website files and database is backed up. 

1. Download the latest release of Vanjaro_Platform_x.x.x_**Upgrade**.zip
2. Extract the contents of the Upgrade package into a folder on your computer 
3. Create [app_offline.htm](https://gist.github.com/robert-claypool/5179576de025b4814744) file in the root folder of your site. **DO NOT SKIP** this important step. It ensures that app pool is shutdown prior to copying files. 
4. Copy the files from the extracted package directly over your website
5. Remove the app_offline.htm file from the root folder of your site. 
6. Upgrade your site by browsing to https://www.yoursite.com/install/install.aspx?mode=upgrade