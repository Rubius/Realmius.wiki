If you want to go beyond ``RealmiusServer.SetupShareEverythingSignalRServer`` (which will actually share all your data without any authentication/security) you will want to use another server configuration method:
<pre><code>
public static void SetupSignalRServer<T>(
            string url,
            IAppBuilder app,
            IRealmiusServerConfiguration<T> configuration)

</code></pre>