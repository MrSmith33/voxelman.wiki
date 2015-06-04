```D
IPluginManager
IPlugin

IResourceManagerRegistry
IResourceManager

PluginManager
	void registerPlugin(IPlugin pluginInstance)
	IPlugin findPlugin(string pluginName)
	void registerResources(IResourceManagerRegistry resmanRegistry)
	void initPlugins()
	IPlugin findPlugin(IPlugin requester, string pluginName)

IPlugin
	string name() @property
	string semver() @property
	void registerResources(IResourceManagerRegistry resmanRegistry)
	void preInit()
	void init(IPluginManager pluginman)
	void postInit()

ResourceManagerRegistry
	void registerResourceManager(IResourceManager resourceManagerInstance)
	void initResourceManagers()
	void loadResources()
	IResourceManager findResourceManager(string resourceManagerName)

IResourceManager
	string name() @property
	string semver() @property
	void preInit()
	void init(IResourceManagerRegistry resmanRegistry)
	void loadResources()
	void postInit()

Loading:
	ResourceManagerRegistry resmanRegistry;
	PluginManager pluginManager;

	resmanRegistry.registerResourceManager(new Config);
	resmanRegistry.registerResourceManager(new BindingManager);
	resmanRegistry.registerResourceManager(new TextureManager);

	pluginManager.registerPlugin(new Plugin1);
	pluginManager.registerPlugin(new Plugin2);

	resmanRegistry.initResourceManagers();
	pluginManager.registerResources(resmanRegistry);
	resmanRegistry.loadResources();
	resmanRegistry.postInit();
	pluginManager.initPlugins();

PluginManager.initPlugins()
{
	foreach(IPlugin p; plugins)
	{
		p.preInit();
	}
	foreach(IPlugin p; plugins)
	{
		p.init(this);
	}
	foreach(IPlugin p; plugins)
	{
		p.postInit();
	}
}
```