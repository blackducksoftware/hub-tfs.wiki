Please note: on-premise installation requires Team Foundation Server 2015 (Update 2+) and the .NET Framework 4.5.

### 0.1.0
* Black Duck Hub Scan Task to configure scanning a project and uploading data to the Black Duck Hub.
* Supports build failure on Black Duck Hub policy violations.

### 0.1.1
* Updated logging

### 0.2.0
* Requires Hub 3.3.0+
* Excludes "$tf" folder by default

### 0.3.0
* This version will determine if you're using a different Hub version, and use that version's scan client. If the scan client cannot be found locally, the plugin will download it from the Hub.

### 0.4.0
* Build parameter included to specify scan target. If left blank, the the location of the 'BUILD_SOURCESDIRECTORY' environment variable will be scanned.

### 0.5.0
* Requires Hub 3.4.0+
* Hub 3.4.0 includes more verbose error messages. This release will convey any new error messages to the build logs.

### 1.0.0
* This release provides the ability to communicate with a Hub instance via a TFS Service Endpoint.

### 1.1.0
* Ability to specify a Code Location Name (requires Hub 3.5.0+ for this feature).

### 2.0.0
* Ability to set build state (succeeded, partially succeeded, failed) on policy violations
* Addition of Black Duck Risk Report as new build output tab

### 2.1.0
* Black Duck Risk Report will display a message during build processing, or if it is not generated as part of the build
* Validation of Scan Target
* Validation of component version during Black Duck Risk Report generation