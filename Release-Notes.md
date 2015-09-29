Below is a summary of the the main features/bug fixes in the most recent releases.

## v2.0.0-Preview

This release contains a breaking change from '1.*' versions in the format of key names used to store session data.  In order to support Redis Clusters, key names now include brackets. As a result of this change, existing session data will not be recognized by this session state provider. 

[Sample code to migrate old session data](https://github.com/Azure/aspnet-redis-providers/wiki/v2.0.0-Breaking-Change-Details)