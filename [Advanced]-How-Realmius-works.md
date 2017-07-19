![](https://user-images.githubusercontent.com/1249513/28351378-ae9dca9c-6c79-11e7-83f9-154b7dbbe31b.png)

Data synchronization concept is simple.
1. We have ChangeTrackingTable on both Realm and SQL Server that contains the changes made on DataTables. When an object changes, the changes needs to be reflected in this special table. The table is populated via:

    1.1. **[Object Notification](https://realm.io/docs/xamarin/latest/#object-notifications)** mechanism in Realm.

    1.2. EntityFramework in SQL Server (we override SaveChanges and track all the changes made).

2. When client connects, it pushes all the local changes to the server, server pushes all the changes the User has access to the client.
3. When client is connected, all the changes are synchronized as they are made.
4. On the server we use **[Tags-based security mechanism](https://github.com/RubiusGroup/Realmius/wiki/Advanced-Configuration#security)** so the user has read/write access only to his own data and read-only access to globally available data (such as Items). 