If you want to go beyond ``RealmiusServer.SetupShareEverythingSignalRServer`` (which will actually share all your data without any authentication/security) you will want to use another server configuration method:
<pre><code>
public static void SetupSignalRServer<T>(
            string url,
            IAppBuilder app,
            IRealmiusServerConfiguration<T> configuration)

</code></pre>

You could notice third parameter of ``IRealmiusServerConfiguration<T>``, this is where all the custom configuration should go. Start by inheriting from ``RealmiusServerConfiguration`` and see what you have to override:
<pre><code>
public abstract IList<Type> TypesToSync { get; } // the list of types to be synced. That's what you previously passed to the SetupShareEverythingSignalRServer as last parameter.
// public override IList<Type> TypesToSync => new[] { typeof(Message) };
public abstract object AuthenticateUser(IRequest request); 
// this is where user authentication happen. 
//IRequest is a SignalR object, which has request.QueryString property. 
// You should pass user-related information inside the query string from the client 
// (e.g. SyncServiceFactory.CreateUsingSignalR(Realm.CreateInstance, new Uri("http://localhost/Realmius?userLogin=John&pass=123"),...)) 
// use that information to authenticate the user on the server-side. Note, that passing login and password directly is not recommended (pass some key/hash instead) :).
// If user is authenticated, return any object that identifies it (could be a string with username). This object will be passed back to you later in CheckAndProcess and GetTagsForUser
// If the user is not authenticated return null or throw an exception.


public abstract IList<string> GetTagsForObject(ChangeTrackingDbContext db, IRealmiusObjectServer obj);
public abstract bool CheckAndProcess(CheckAndProcessArgs<TUser> args);
public abstract IList<string> GetTagsForUser(TUser user, ChangeTrackingDbContext db);

</pre></code>