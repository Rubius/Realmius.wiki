You can operate your realm database by setting sync service configuration:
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
Disposing of sync service and deleting database:
<pre><code>
    syncService.Dispose();
    syncService.DeleteDatabase();
</code></pre>
After disposing (or deleting) you can reinitialize database (may be with different name) by creating new sync service as shown above
