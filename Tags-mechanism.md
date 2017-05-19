To implement row-level security Realmius using tags mechanism.
Each data change on server checks client access to this entity. If client doesn't have access - its changes are ignored.
Check access based on _tags_, which can be edited in the server configuration.
Service tag _all_ means that all users have access to this entity