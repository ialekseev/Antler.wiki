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
antlerConfigurator.UseWindsorContainer().UseStorage(EntityFrameworkStorage.Use.WithConnectionString("Data Source=.\\SQLEXPRESS;Initial Catalog=Antler;Integrated Security=True").WithLazyLoading().WithDatabaseInitializer(new DropCreateDatabaseIfModelChanges<DataContext>()).WithMappings(Assembly.Load("Blog.Mappings.EF")));
</pre>

**NHibernate + Sqlite database + StructureMap container**
<pre>
var configurator = new AntlerConfigurator();                
configurator.UseStructureMapContainer().UseStorage(NHibernateStorage.Use.WithDatabaseConfiguration(SQLiteConfiguration.Standard.InMemory()).WithMappings(From.AssemblyWithType<CountryMap>().First()));
</pre>

**EntityFramework + Sql Compact database + Windsor container**
<pre>
var configurator = new AntlerConfigurator();
configurator.UseWindsorContainer().UseStorage(EntityFrameworkPlusSqlCe.Use.WithConnectionString("Data Source=TestDB.sdf").WithMappings(assemblyWithMappings));
</pre>