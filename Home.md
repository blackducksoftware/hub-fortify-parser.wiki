# Hub Fortify integration
This simple parser allows for Fortify SSC 4.40/16.X to parse Black Duck Hub security.csv files. The parsing allows for automating generation of Fortify SSC Issues. This implementation leverages some internal Fortify plugin architecture. Certain manual steps must be done as a one time setup and additional manual steps per process.

# Deployment and Usage

## Deploying

* Download the jar from the Github Releases: https://github.com/blackducksoftware/hub-fortify/releases 
* Edit the applicationContext.xml file located in ..\tomcatForSSC\webapps\ssc\WEB-INF\internal and add the following XML entry:

`<context:component-scan base-package="com.blackducksoftware"/>`

(Add this right after the `<context:component-scan base-package="com.fortify.manager">`)
The final block should look like this:


`<context:component-scan base-package="com.fortify.manager">`
`<context:exclude-filter expression="org.springframework.stereotype.Controller" type="annotation"/>`
`</context:component-scan>`
`<context:component-scan base-package="com.blackducksoftware"/>`

* Copy the bds-fortify-integration-x.jar into the ..\WEB-INF\lib folder.
* Copy the univocity-parsers-x.jar into the same ..\WEB-INF\lib folder.  (If you need to download instead of building, find it here:  http://www.univocity.com/pages/parsers-download). Preference: version 1.3.2
* Restart Fortify SSC.

## Using the plugin

* Download the security.csv report from the Black Duck Hub.
* If using Hub 3.4 or later, remove the last Security Risk column in the csv
* Rename the file to .log (Currently Fortify does not allow for CSV files and this is a temporary workaround)
* Navigate to your Application within the SSC user interface and select the scan tab.
* Upload the renamed security.log file
* Select the scan tab and you will find your scanned issues.

## Building

This is a maven project, dependencies need Fortify jars that can be found in the /WEB-INF/lib directory within the Fortify tomcatforSSC folder.

* Open the pom.xml files and find the version of the fortify jars. They will be the 'fortify-public' and 'model' jars. They can be found in your Fortify installation in the ..\WEB-INF\lib folder.
* Install the fortify jars into your local repository.
* Run mvn package
* This will create a /target/ folder with the bds-fortify-integration.jar. It will also create a target/libs folder that will separate the provided and compile jars. The compile folder will contain a univocity-parsers-x.jar that needs to be placed on the Fortify class path.

## Known Issues
* Hub 3.4 introduced an extra column in the Security CSV report named "Security Risk".  This column needs to be removed before importing into Fortify SSC.
* Fortify does not allow for the uploading of CSV. Workaround: Rename file to .log
* If the different components contain the same Vulnerability, the import has been known to fail
* There have been reports of the latest build causing failures with uploading non-Black Duck file types.  We recommend using the released jar for the deployment.
