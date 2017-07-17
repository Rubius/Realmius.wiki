You can configure your app to work with a database with a specific name. If DB does not exist - it will be created.
<pre><code>
string realmPath = CurrentUser.Name;
RealmiusSyncService.RealmiusDbPath = realmPath + "_sync";

private static RealmConfiguration RealmConfiguration
        {
            get
            {
                var config = new RealmConfiguration(realmPath)
                {
                    MigrationCallback = (s, e) =>
                    {
                    },
                    ShouldDeleteIfMigrationNeeded = false,
                    SchemaVersion = 4,
                };
                return config;
            }
        }

        public static Realm GetRealm()
        {
            var instance = Realm.GetInstance(RealmConfiguration);
            return instance;
        }

        IRealmiusSyncService syncService = SyncServiceFactory.CreateUsingSignalR(
                GetRealm,
                new Uri(hostUrl + "/Realmius" + (needAuthorisation
                            ? "?userLogin=" + CurrentUser.Name + "&pass=" + CurrentUser.Password
                            : null)),
                TypesToSync);
</code></pre>
Disposing of sync service and deleting of current database:
<pre><code>
    syncService.Dispose();
    syncService.DeleteDatabase();
</code></pre>
After disposing (or deleting) you can reinitialize database (may be with different name) by creating new sync service as shown above
