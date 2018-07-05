# Test Kitchen

This task allows test kitchen tests to be performed. It is assumed that these tests will be based on the Kitchen Azurerm driver (which can be installed using the Install Gem task). The credentials for this are set using the Azure Resource Manager endpoint.

The default file to look for is .kitchen.yml but this can be overridden on the task parameters.

## Parameters

The following settings are available on this task:

| Setting              | Group    | Required | Default Value | Description                                                                                                 |
|----------------------|----------|----------|---------------|
| Azure RM Endpoint | | Yes | | Endpoint containing credentials to communicate with Azure to perform Test Kitchen tests |
| Test Kitchen Command | | Yes | verify | Command that Test Kitchen is to execute |
| Kitchen YAML File | Advanced | No | `.kitchen.yml` | Filename of the kitchen file to use for configuration | 
| Test Kitchen Folder | Advanced | No | `$(Build.SourcesDirectory)` | Folder in which the Test Kitchen command should be run. This is where you kitchen configuration file is. |
| Test Kitchen Instance Name | Advanced | No | | Allows a specific instance(s) to be created from the defined suites |

## Information 

There are many different options that can be passed to the Test Kitchen command. To support this a drop down menu of the supported commands is available on the task. The commands that are supported are:

 - Converge
 - Destroy
 - Verify (default)
 - Setup
 - Test

This allows the task to be used more than once, if necessary, in the build pipeline.

The 'Test Kitchen Instance Name' allows a specific instance or a pattern to be supplied to the command. Thus if only a specific subset of machines is required to be tested it can be set here.