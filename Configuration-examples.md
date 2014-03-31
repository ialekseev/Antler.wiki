Antler framework is very easy to configure. You could do this in your applications's global bootstrapper. 
For example, in ASP.NET application you could do this in Global.asax's Application_Start event.

**NHibernate + Sql Server database + Windsor container:**
<pre>
var antlerConfigurator = new AntlerConfigurator();
antlerConfigurator.UseWindsorContainer().UseStorage(NHibernateStorage.Use.WithDatabaseConfiguration(MsSqlConfiguration.MsSql2008.ConnectionString("Data Source=.\\SQLEXPRESS;Initial Catalog=Antler;Integrated Security=True")).WithMappings(Assembly.Load("Blog.Mappings.EF")));
</pre>

**NHibernate + Oracle database + StructureMap container**
<pre>
var antlerConfigurator = new AntlerConfigurator();
antlerConfigurator.UseStructureMapContainer().UseStorage(NHibernateStorage.Use.WithDatabaseConfiguration(OracleDataClientConfiguration.Oracle10.ConnectionString("Oracle Connection string").DefaultSchema("Oracle Database schema")).WithMappings("Blog.Mappings.EF"));
</pre>

**EntityFramework + Sql Server database + Windsor container**
<pre>
var antlerConfigurator = new AntlerConfigurator();
antlerConfigurator.UseWindsorContainer().UseStorage(EntityFrameworkStorage.Use.WithConnectionString("Data Source=.\\SQLEXPRESS;Initial Catalog=Antler;Integrated Security=True").WithLazyLoading().WithDatabaseInitializer(new DropCreateDatabaseIfModelChanges&lt;DataContext&gt;()).WithMappings(Assembly.Load("Blog.Mappings.EF")));
</pre>

**NHibernate + Sqlite database + Built-in container**
<pre>
var configurator = new AntlerConfigurator();                
configurator.UseBuiltInContainer().UseStorage(NHibernateStorage.Use.WithDatabaseConfiguration(SQLiteConfiguration.Standard.InMemory()).WithMappings(From.AssemblyWithType&lt;CountryMap&gt;().First()));
</pre>

**EntityFramework + Sql Compact database + Built-in container**
<pre>
var configurator = new AntlerConfigurator();
configurator.UseBuiltInContainer().UseStorage(EntityFrameworkPlusSqlCe.Use.WithConnectionString("Data Source=TestDB.sdf").WithMappings(assemblyWithMappings));
</pre>