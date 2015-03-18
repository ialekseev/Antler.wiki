Antler framework is very easy to configure. You could do this in your application's global bootstrapper. 
For example, in ASP.NET application you could do this in Global.asax's Application_Start event.

**NHibernate + Sql Server database + Windsor container:**
<pre>
var configurator = new AntlerConfigurator();

configurator.UseWindsorContainer().UseStorage(NHibernateStorage.Use.WithDatabaseConfiguration(MsSqlConfiguration.MsSql2008.ConnectionString("Data Source=.\\SQLEXPRESS;Initial Catalog=Antler;Integrated Security=True")).WithMappings(Assembly.Load("Blog.Mappings.NH")));
</pre>

**NHibernate + Oracle database + StructureMap container**
<pre>
var configurator = new AntlerConfigurator();

configurator.UseStructureMapContainer().UseStorage(NHibernateStorage.Use.WithDatabaseConfiguration(OracleDataClientConfiguration.Oracle10.ConnectionString("Oracle-connection-string-here").DefaultSchema("Oracle-DbSchema-here")).WithMappings("Blog.Mappings.NH"));
</pre>

**EntityFramework + Sql Server database + Windsor container**
<pre>
var configurator = new AntlerConfigurator();

configurator.UseWindsorContainer().UseStorage(EntityFrameworkStorage.Use.WithConnectionString("Data Source=.\\SQLEXPRESS;Initial Catalog=Antler;Integrated Security=True").WithLazyLoading().WithDatabaseInitializer(new DropCreateDatabaseIfModelChanges&lt;DataContext&gt;()).WithMappings(Assembly.Load("Blog.Mappings.EF")));
</pre>

**EntityFramework + Sql Server database + Windsor container**
<pre>
var configurator = new AntlerConfigurator();

configurator.UseWindsorContainer().UseStorage(EntityFrameworkStorage.Use.WithConnectionString("Data Source=.\\SQLEXPRESS;Initial Catalog=Antler;Integrated Security=True").WithLazyLoading().WithDatabaseInitializer(new DropCreateDatabaseIfModelChanges&lt;DataContext&gt;()).WithMappings(Assembly.Load("Blog.Mappings.EF")));
</pre>

**EntityFramework + Sql Compact database + Built-in container**
<pre>
var configurator = new AntlerConfigurator();

configurator.UseBuiltInContainer().UseStorage(EntityFrameworkPlusSqlCe.Use.WithConnectionString("Data Source=TestDB.sdf").WithMappings(assemblyWithMappings));
</pre>

**Linq2Db + Sql Server database + Windsor container**
<pre>
var configurator = new AntlerConfigurator();                

configurator.UseWindsorContainer().UseStorage(Linq2DbStorage.Use("Data Source=.\\SQLEXPRESS;Initial Catalog=Antler;Integrated Security=True"));
</pre>

**MongoDb + StructureMap container**
<pre>
var configurator = new AntlerConfigurator();                

configurator.UseStructureMapContainer().UseStorage(MongoDbStorage.Use("mongodb://localhost:27017", "Antler"));
</pre>