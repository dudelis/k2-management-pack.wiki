## Installation of the Package
In order to install the ServiceBroker and all other artifacts, you need to download the latest release and run the Install.ps1 file on your K2 Server, which will do the following:
- copy the ServiceBroker binaries (**K2Field.ManagementPack.ServiceBroker.dll**) to the ..\K2 Blackpearl\ServiceBroker\ folder;
- register the Service Type with the name **'K2Field.ManagementPack.ServiceBroker'**;
- deploy the Forms and Views for managing your running process instances.

## Configuration
The ServiceInstance does not have configuration parameters and will be automatically configured, when deploying the package.
You need to make sure the user has corresponding permissions on K2 Server so that they can use the package.

## Limitations
There are several limitations to using the Live Instance Migration. Please,  read [Important Notes about Live Instance Migration LIM](https://help.k2.com/onlinehelp/k2five/DevRef/5.0/default.htm#Runtime/WF-Manage/LIM-Notes.html%3FTocPath%3DRuntime%2520APIs%2520and%2520Services%7CWorkflow%7CWorkflow%2520Management%2520API%7CLive%2520Instance%2520Management%2520(LIM)%7CLIM%2520in%2520Sourcecode.Workflow.Management%7C_____1)
