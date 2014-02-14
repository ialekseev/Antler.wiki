Pluggable framework to work with different databases(SqlServer, Oracle, SQL CE, Sqlite etc.) and different ORMs(NHibernate, EntityFramework Code First) using the **same** syntax.

* Supporting multiple storages at the same time.
* Using common syntax to work with different storages, so we can easily substitute one storage with another.
* Having strong architectural base including UnitOfWork/DataSession/Repository etc. notions.
* Fully pluggable. For example, it's damn easy to choose which storage or IoC container to use.

[Configuration](https://github.com/SmartElk/Antler/wiki/Configuration)