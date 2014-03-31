Antler framework has built-in abstraction over IoC container. And it's very easy for you to switch between different IoC containers. 

Currently we have the following adapters for IoC containers(and have plans to add more in the near future):
* Castle Windsor
* StructureMap
* Antler's Built-in container

***

To use Castle Windsor adapter for Antler Framework you need to install _Antler.Windsor_ package from _NuGet_ and use _UseWindsorContainer()_ command:
<pre>
var antlerConfigurator = new AntlerConfigurator();
antlerConfigurator.UseWindsorContainer();
</pre>

***

To use StructureMap adapter for Antler Framework you need to install _Antler.StructureMap_ package from _NuGet_ and use _UseStructureMapContainer()_ command:
<pre>
var antlerConfigurator = new AntlerConfigurator();
antlerConfigurator.UseStructureMapContainer();
</pre>

***

To use Built-in adapter for Antler Framework you need to use _UseBuiltInContainer()_ command:
<pre>
var antlerConfigurator = new AntlerConfigurator();
antlerConfigurator.UseBuiltInContainer();
</pre>
Currently Built-in container is suited only for simple use cases . For example, when you just what to use some storage and don't what to work with container directly.
