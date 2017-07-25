You can logging with ``Realmius`` by implement ``Realmius.ILogger`` interface and set object of this class to configuration.
``ILogger`` interface:
<pre><code>
    public interface ILogger
    {
        void Exception(Exception ex, string text = null);
        void Info(string text);
        void Debug(string text);
    }
</pre></code>
On server side the logger class must implement the ``Realmius.Server.Infrastructure.ILogger`` interface, which looks the same as ``Realmius.ILogger`` above. Setting the logger implements in <a href="https://github.com/RubiusGroup/Realmius/wiki/Advanced-Configuration">advanced server configuration</a> by overriding the ``RealmiusConfigurationBase<T>.Logger`` property.
<pre><code>
    public class RealmiusServerAuthConfiguration : RealmiusConfigurationBase&lt;User&gt;
    {
        public RealmiusServerAuthConfiguration() : base(() => new RealmiusServerContext())
        {
        }
        public override ILogger Logger { get; set; } = new Logger();
        ...
    }
</pre></code>
To see what's being logged, you could plug in our own ``ConsoleLogger`` on server side (you will see logs in Output window during debug):
<pre><code>
    public override ILogger Logger { get; set; } = new ConsoleLogger();
</pre></code>