The InstallMapserviceTool should run from the command line using Propy.bat from the ArcGIS Pro installation directory:

`"c:\Program Files\ArcGIS\Pro\bin\Python\scripts\propy.bat" InstallMapservice.py -f <serviceDefinition> -s <server> -u <user> -p <password> -c true/false -h true/false -d  true/false -i true/false -a true/false -r true/false -t true/false -x true/false -j <JenkinsBuildNumer> -g <GitRevision>`
The following parameters are used as input to the script:
* -f / serviceDefinition= Required, json file containing the aprx installation configuration'
* -s / server= Required, server configuration to use from json and global ini file





[[images/InstallMapserviceToolUI.png]]