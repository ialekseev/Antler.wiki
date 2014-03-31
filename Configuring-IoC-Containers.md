To work with Antler framework you need to configure it to use some adapter for IoC container. 

Currently we have the following adapters:
* Castle Windsor
* StructureMap
* Antler's Built-in container

To use Castle Windsor adapter for Antler Framework you need to install package Antler.Windsor from NuGet and use UseWindsorContainer() command:
<pre>
var antlerConfigurator = new AntlerConfigurator();
antlerConfigurator.UseWindsorContainer();
</pre>

To use StructureMap adapter for Antler Framework you need to install package Antler.StructureMap from NuGet and use UseStructureMapContainer() command:
<pre>
var antlerConfigurator = new AntlerConfigurator();
antlerConfigurator.UseStructureMapContainer();
</pre>