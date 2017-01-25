## Documentation
0.1.0 - 1.0.0: Requires Team Foundation Server 2015 (Update 2+) and the .NET Framework 4.5.

0.2.0 - 0.4.0: Requires Hub 3.3.0+

0.5.0 - 1.0.0: Requires Hub 3.4.0+

## Release Notes

### 0.1.0
* Black Duck Hub Scan Task to configure scanning a project and uploading data to the Black Duck Hub.
* Supports build failure on Black Duck Hub policy violations.

### 0.1.1
* Updated logging

### 0.2.0
* Exclude "$tf" folder
* Requires Hub 3.3.0+

### 0.3.0
* This version will determine if you're using a different Hub version, and use that version's scan client. If the scan client cannot be found locally, the plugin will download it from the Hub.

### 0.4.0
* Build parameter included to specify scan target. If left blank, the the location of the 'BUILD_SOURCESDIRECTORY' environment variable will be scanned.

### 0.5.0
* Hub 3.4.0 includes more verbose error messages. This release will convey any new error messages to the build logs.

### 1.0.0
* This release provides the ability to communicate with a Hub instance via a TFS Service Endpoint.



## Downloading and Installing the Hub TFS Plugin

Visit the VSTS Marketplace listing, and either install or download the extension: https://marketplace.visualstudio.com/items?itemName=black-duck-software.hub-tfs

To install to an on-premise TFS instance, download and save the .vsix file to a temporary location.

## Installing the Hub TFS Plugin

1. Log in to TFS as a Server Administrator.
2. Click the “Available extensions” icon in the upper right-hand corner, and select “Manage extensions”
   * This can also be accessed by navigating to: https://{server}/tfs/_gallery
3. Click “Upload new extension”
4. Select the .vsix file you just downloaded and click “Upload”
5. Click the “Install” button to start the install process of this extension. You have to be a Team Project Collection Administrator to install an extension. 

The extension will also be listed in the Team Foundation Server Extensions page now.

## Configuring the Hub TFS Plugin (0.1.0 - 0.5.0)

1. In TFS, create or edit a Build Definition.
2. Click “Add build step…”
3. In the “Utility” section, locate “Black Duck Hub Scan” and click the “Add” button
4. Enter the necessary information in all the required fields.
5. In the  Server URL field, enter the URL of the Hub server, including the scheme and port number; for example: http://hub.blackducksoftware.com:8080
6. Click Save.

## Configuring the Hub TFS Plugin (1.0.0)

1. In TFS, create or edit a Build Definition.
2. Click “Add build step…”
3. In the “Utility” section, locate “Black Duck Hub Scan” and click the “Add” button
4. Enter the necessary information in all the required fields.
5. In the "Black Duck Hub Service Endpoint" field, select or create a new Service Endpoint.
6. Click Save.

