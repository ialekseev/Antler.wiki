**Abstraction over ORM**

Core idea is to have unified syntax to work with any ORM. This is accomplished through implementation of _UnitOfWork_, _Generic Repository_ etc. patterns in fully decoupled style.
Unified syntax provides an ability to switch to different ORMs without any pain: you just need to update one configuration line in application’s bootstrapper and update mappings for your entities. Even if you are not planning to switch ORMs in future, this ORM-agnostic architecture makes your code cleaner.

But if, for some reasons, you need to use specific ORM's syntax, of course, you could reach “internal” ORM's session. For example, let's use NHibernate session and NHibernate's specific _QueryOver_ method:
<pre>
UnitOfWork.Do(uow =>
                    {                       
                        var internalSession = uow.SessionScope.GetInternal<ISession>();
                        var result = internalSession.QueryOver<Team>().Where(t => t.Name == "Awesome").List();                        
                    });
</pre>

Core idea is to have unified syntax to work with any ORM. This is accomplished through implementation of UnitOfWork, Generic Repository etc. patterns in fully decoupled style.

Unified syntax provides an ability to switch between different ORMs without any pain: you just need to update one configuration line in application’s bootstrapper and update mappings for your entities. Even if you are not planning to switch ORMs in future, this ORM-agnostic architecture makes your code cleaner.
