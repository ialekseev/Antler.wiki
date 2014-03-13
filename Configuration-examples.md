
## NHibernate with Sql Server database and Windsor container:
<pre>
AntlerConfigurator = new AntlerConfigurator();
AntlerConfigurator.UseStructureMapContainer()   .UseStorage(NHibernateStorage.Use.WithDatabaseConfiguration(MsSqlConfiguration.MsSql2008.ConnectionString("Data Source=.\\SQLEXPRESS;Initial Catalog=Antler;Integrated Security=True"))                                                                .WithMappings(Assembly.Load("Blog.Mappings.NH")).WithGeneratedDatabase());
</pre>

## EntityFramework with Sql Server database and Windsor container:
<pre>
AntlerConfigurator = new AntlerConfigurator();
AntlerConfigurator.UseWindsorContainer()
.UseStorage(EntityFrameworkStorage.Use.WithConnectionString("Data Source=.\\SQLEXPRESS;Initial Catalog=Antler;Integrated Security=True").WithLazyLoading().WithDatabaseInitializer(new DropCreateDatabaseIfModelChanges<DataContext>())                                                                  .WithMappings(Assembly.Load("Blog.Mappings.EF")));
</pre>



## EntityFramework + SqlCe



## Windsor container



StructureMap container