# Test Kitchen

This task allows test kitchen tests to be performed. It is assumed that these tests will be based on the Kitchen Azurerm driver (which can be installed using the Install Gem task). The credentials for this are set using the Azure Resource Manager endpoint.

The default file to look for is .kitchen.yml but this can be overridden on the task parameters.

## Parameters

The following settings are available on this task:

| Setting              | Group    | Required | Default Value | Description                                                                                                 |
|----------------------|----------|----------|---------------|
| Azure RM Endpoint | | Yes | | Endpoint containing credentials to communicate with Azure to perform Test Kitchn tests |
| Kitchen YAML File | Advanced | No | `.kitchen.yml` | Filename of the kitchen file to use for configuration | 
| Test Kitchen Folder | Advanced | No | `$(Build.SourcesDirectory)` | Folder in which the Test Kitchen command should be run. This is where you kitche configuration file is. |

