Antler framework has an abstraction level over IoC containers. And it's very easy to switch between the different IoC containers. 

Currently we have the following adapters for IoC containers (and have plans to add more in the near future):
* Castle Windsor
* StructureMap
* Antler's Built-in container

***

To use Castle Windsor adapter for Antler Framework you need to install _Antler.Windsor_ package from NuGet and use _UseWindsorContainer()_ command:
<pre>
var configurator = new AntlerConfigurator();
configurator.UseWindsorContainer();
</pre>

***

To use StructureMap adapter for Antler Framework you need to install _Antler.StructureMap_ package from NuGet and use _UseStructureMapContainer()_ command:
<pre>
var configurator = new AntlerConfigurator();
configurator.UseStructureMapContainer();
</pre>

***

To use Built-in adapter for Antler Framework you need to use _UseBuiltInContainer()_ command:
<pre>
var configurator = new AntlerConfigurator();
configurator.UseBuiltInContainer();
</pre>
Currently Built-in container is suited only for simple use cases. For example, when you just want to use some ORM and don't want to work with a container directly.
