Below is a summary of the the main features/bug fixes in the most recent releases.

## Session State Provider Release Notes

### v2.2.0
'connectionString' can be provider in multiple ways now. You can use either 'connectionString' OR  both 'settingsClassName' and 'settingsMethodName' to provide connection string but not both.

Using 'settingsClassName' and 'settingsMethodName' to provide connection string: 'settingsClassName' should be assembly qualified class name that contains method specified by  'settingsMethodName'. 'settingsMethodName' should be public, static, should not take any parameters and should have a return type of 'String', which is basically actual connection string value. You can get connection string from anywhere in this method.

Alternatively, you can use 'connectionString' parameter. 'connectionString' literal value will be used as key to fetch actual string from AppSettings if it exists. If not found inside AppSettings than literal value will be used as key to fetch actual string from web.config ConnectionString section if it exists. If it does not exists in AppSettings or web.config ConnectionString section than literal value will be used as it is as a connection string.

### v2.1.0
Minor bug fixes. Updated StackExchange.Redis.StrongName to version 1.0.488 from 1.0.481. 

### v2.0.1-Preview
Updated StackExchange.Redis.StrongName to version 1.0.481 from 1.0.394. Due to clustering related bugs in version 1.0.394.

### v2.0.0-Preview
V2.* versions of this package contain a **breaking change** from '1.*' versions in the format of key names used to store session data.  In order to support Redis Clusters, key names now include brackets. As a result of this change, existing session data will not be recognized by this session state provider. 
[Details and migration information](https://github.com/Azure/aspnet-redis-providers/wiki/v2.0.0-Breaking-Change-Details)

## Output Cache Provider Release Notes

### v1.6.6
Updated StackExchange.Redis.StrongName to version 1.0.488 from 1.0.481. 

### v1.6.5
Updated StackExchange.Redis.StrongName to version 1.0.481 from 1.0.394. Due to clustering related bugs in version 1.0.394.

### v1.7.0
'connectionString' can be provider in multiple ways now. You can use either 'connectionString' OR  both 'settingsClassName' and 'settingsMethodName' to provide connection string but not both.

Using 'settingsClassName' and 'settingsMethodName' to provide connection string: 'settingsClassName' should be assembly qualified class name that contains method specified by  'settingsMethodName'. 'settingsMethodName' should be public, static, should not take any parameters and should have a return type of 'String', which is basically actual connection string value. You can get connection string from anywhere in this method.

Alternatively, you can use 'connectionString' parameter. 'connectionString' literal value will be used as key to fetch actual string from AppSettings if it exists. If not found inside AppSettings than literal value will be used as key to fetch actual string from web.config ConnectionString section if it exists. If it does not exists in AppSettings or web.config ConnectionString section than literal value will be used as it is as a connection string.