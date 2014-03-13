**NHibernate + Sql Server database + Windsor container:**
<pre>
var antlerConfigurator = new AntlerConfigurator();
antlerConfigurator.UseWindsorContainer().UseStorage(NHibernateStorage.Use.WithDatabaseConfiguration(MsSqlConfiguration.MsSql2008.ConnectionString("Data Source=.\\SQLEXPRESS;Initial Catalog=Antler;Integrated Security=True")).WithMappings(Assembly.Load("Blog.Mappings.NH")));
</pre>

**NHibernate + Oracle database + StructureMap container**
<pre>
var antlerConfigurator = new AntlerConfigurator();
antlerConfigurator.UseStructureMapContainer().UseStorage(NHibernateStorage.Use.WithDatabaseConfiguration(OracleDataClientConfiguration.Oracle10.ConnectionString("Connection string").DefaultSchema("Database schema")).WithMappings("Assembly name with mappings"));
</pre>

**EntityFramework + Sql Server database + Windsor container**
<pre>
var antlerConfigurator = new AntlerConfigurator();
antlerConfigurator.UseWindsorContainer()
.UseStorage(EntityFrameworkStorage.Use.WithConnectionString("Data Source=.\\SQLEXPRESS;Initial Catalog=Antler;Integrated Security=True").WithLazyLoading().WithDatabaseInitializer(new DropCreateDatabaseIfModelChanges<DataContext>())                                                                  .WithMappings(Assembly.Load("Blog.Mappings.EF")));
</pre>

