# Configuration

## NHibernate

`Configurator = new AntlerConfigurator();
                Configurator.UseWindsorContainer().UseStorage(NHibernateStorage.Use.WithDatabaseConfiguration(MsSqlConfiguration.MsSql2008.ConnectionString("Data Source=.\\SQLEXPRESS;Initial Catalog=AntlerTest;Integrated Security=True")).WithGeneratedDatabase(Configurator.TryToCreateDatabaseCommand("AntlerTest")).WithMappings(From.AssemblyWithType<CountryMap>().First()));`

## EntityFramework



## EntityFramework + SqlCe



## Windsor container



StructureMap container