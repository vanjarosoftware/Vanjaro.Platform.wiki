### Installation
You may install Vanjaro Extension just like any other DNN Extension from Persona Bar > Settings > Extensions > Install Extension 

### Increasing the Maximum File Upload Size
DNN has a 28MB default max file upload size limit. Therefore, the maximum file upload size must be increased prior to Vanjaro Extension Installation. 

Edit the web.config (located in the root folder of your site) to update the maxAllowedContentLength & maxRequestLength:

`<system.webServer>`  
 `... `  
 `<security> `  
 `... `  
 `<requestFiltering> `  
 `<requestLimits maxAllowedContentLength="73400320**"/>`  
 `</requestFiltering>`  
`</security>`  
`</system.webServer> `  

`<httpRuntime targetFramework="4.5" shutdownTimeout="120"`
    `executionTimeout="1200" useFullyQualifiedRedirectUrl="true" `
    `maxRequestLength="71680" requestLengthDiskThreshold="28672"`
    `maxUrlLength="2048" requestPathInvalidCharacters="&lt;,&gt;,*,%,:,\,?"`
    `enableVersionHeader="false" requestValidationMode="2.0" fcnMode="Single"`
    `/>`

**Note: ** maxAllowedContentLength is specified in bytes & maxRequestLength is specified in KB. So the example above would allow a maximum file upload size of 70MB.