```D
IPluginManager
IPlugin

IResourceManagerRegistry
IResourceManager

PluginManager
	void registerPlugin(IPlugin pluginInstance)
	IPlugin findPlugin(string pluginName)
	void loadResources(IResourceManagerRegistry resmanRegistry)
	void initPlugins()
	IPlugin findPlugin(IPlugin requester, string pluginName)

IPlugin
	string name() @property
	string semver() @property
	void loadResources(IResourceManagerRegistry resmanRegistry)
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
	void init(IResourceManagerRegistry resmanRegistry)
	void loadResources()

Loading:
	ResourceManagerRegistry resmanRegistry;
	PluginManager pluginManager;

	resmanRegistry.registerResourceManager(new Config);
	resmanRegistry.registerResourceManager(new BindingManager);
	resmanRegistry.registerResourceManager(new TextureManager);

	pluginManager.registerPlugin(new Plugin1);
	pluginManager.registerPlugin(new Plugin2);

	resmanRegistry.initResourceManagers();
	pluginManager.loadResources(resmanRegistry);
	resmanRegistry.loadResources();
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