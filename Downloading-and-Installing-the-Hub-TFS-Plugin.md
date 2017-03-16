## Downloading

Visit the [VSTS Marketplace](https://marketplace.visualstudio.com/items?itemName=black-duck-software.hub-tfs) listing, and either install or download the extension.

To install to an on-premise TFS instance, download and save the .vsix file to a temporary location.

## Create a Black Duck Hub Service Endpoint

Once the extension has been installed, you can create a service endpoint.

<img src="https://github.com/blackducksoftware/hub-tfs/blob/master/images_setup/figure_1.png" width="250">

You'll need the server URL of your Black Duck Hub instance, and a valid username and password that applies to a role with scanning privileges.

<img src="https://github.com/blackducksoftware/hub-tfs/blob/master/images_setup/figure_2.png" width="600">

## Add Black Duck Hub Scan Task

This extension will add the "Black Duck Hub Scan" task to the "Utility" section.

<img src="https://github.com/blackducksoftware/hub-tfs/blob/master/images_setup/figure_3.png" width="700">

Once this task is added to your Build Definition, you'll then need to populate the necessary parameters:

* Black Duck Hub Service Endpoint
* Project Name
* Project Version
* Scan Target (optional)
* Code Location Name (optional)
* Set build state for Hub Policy Violations (optional)
  * If selected, the build state can be set to any of the following:
    * Succeeded
    * Partially Succeeded
    * Failed
* Generate Black Duck Risk Report (optional)
* Scan Timeout


<img src="https://github.com/blackducksoftware/hub-tfs/blob/master/images_setup/figure_4.png" width="700">