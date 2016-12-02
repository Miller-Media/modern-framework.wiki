Modern\Wordpress\Framework
===============

Provides access to core framework methods and features.




* Class name: Framework
* Namespace: Modern\Wordpress
* Parent class: [Modern\Wordpress\Plugin](Modern-Wordpress-Plugin.md)





Properties
----------


### $_instance

    protected \Modern\Wordpress\Pattern\Instance $_instance





* Visibility: **protected**
* This property is **static**.


### $reader

    protected \Modern\Wordpress\Annotations $reader





* Visibility: **protected**


### $path

    protected string $path





* Visibility: **protected**


### $settings

    protected array $settings = array()





* Visibility: **protected**


Methods
-------


### __construct

    mixed Modern\Wordpress\Pattern\Singleton::__construct()

Protected constructor to prevent creating a new instance of the
*Singleton* via the `new` operator from outside of this class.



* Visibility: **protected**
* This method is defined by [Modern\Wordpress\Pattern\Singleton](Modern-Wordpress-Pattern-Singleton.md)




### attach

    \Modern\Wordpress\this Modern\Wordpress\Framework::attach(object $instance)

Attach instances to wordpress



* Visibility: **public**


#### Arguments
* $instance **object** - &lt;p&gt;An object instance to attach to wordpress&lt;/p&gt;



### getPlugins

    array Modern\Wordpress\Framework::getPlugins(boolean $recache)

Get all modern wordpress plugins



* Visibility: **public**


#### Arguments
* $recache **boolean** - &lt;p&gt;Force recaching of plugins&lt;/p&gt;



### cronSchedules

    array Modern\Wordpress\Framework::cronSchedules(array $schedules)

Add a one minute time period to the wordpress cron schedule



* Visibility: **public**


#### Arguments
* $schedules **array** - &lt;p&gt;Array of schedule frequencies&lt;/p&gt;



### frameworkActivated

    void Modern\Wordpress\Framework::frameworkActivated()

Setup the queue schedule on framework activation



* Visibility: **public**




### frameworkDeactivated

    void Modern\Wordpress\Framework::frameworkDeactivated()

Clear the queue schedule on framework deactivation



* Visibility: **public**




### runQueue

    mixed Modern\Wordpress\Framework::runQueue()

Run any queued tasks (future use)



* Visibility: **public**




### createPlugin

    \Modern\Wordpress\this Modern\Wordpress\Framework::createPlugin(array $data)

Generate a new plugin from the boilerplate



* Visibility: **public**


#### Arguments
* $data **array** - &lt;p&gt;New plugin data&lt;/p&gt;



### copyPlugin

    boolean Modern\Wordpress\Framework::copyPlugin(string $source, string $dest, array $data)

Copy boilerplate plugin and customize the metadata



* Visibility: **protected**


#### Arguments
* $source **string** - &lt;p&gt;Source path&lt;/p&gt;
* $dest **string** - &lt;p&gt;Destination path&lt;/p&gt;
* $data **array** - &lt;p&gt;Plugin metadata&lt;/p&gt;



### setPath

    void Modern\Wordpress\Plugin::setPath(string $path)

Set the base plugin path



* Visibility: **public**
* This method is defined by [Modern\Wordpress\Plugin](Modern-Wordpress-Plugin.md)


#### Arguments
* $path **string** - &lt;p&gt;The plugin base path&lt;/p&gt;



### getPath

    string Modern\Wordpress\Plugin::getPath()

Get the base plugin path



* Visibility: **public**
* This method is defined by [Modern\Wordpress\Plugin](Modern-Wordpress-Plugin.md)




### addSettings

    void Modern\Wordpress\Plugin::addSettings(\Modern\Wordpress\Settings $settings)

Add a settings store to the plugin



* Visibility: **public**
* This method is defined by [Modern\Wordpress\Plugin](Modern-Wordpress-Plugin.md)


#### Arguments
* $settings **Modern\Wordpress\Settings** - &lt;p&gt;The settings object&lt;/p&gt;



### getSettings

    \Modern\Wordpress\Settings|array|NULL Modern\Wordpress\Plugin::getSettings(string|NULL $key)

Get one or more plugin settings stores



* Visibility: **public**
* This method is defined by [Modern\Wordpress\Plugin](Modern-Wordpress-Plugin.md)


#### Arguments
* $key **string|NULL** - &lt;p&gt;The settings access key&lt;/p&gt;



### getSetting

    mixed|NULL Modern\Wordpress\Plugin::getSetting(string $name, string $key)

Get a plugin setting by name (search if necessary)



* Visibility: **public**
* This method is defined by [Modern\Wordpress\Plugin](Modern-Wordpress-Plugin.md)


#### Arguments
* $name **string** - &lt;p&gt;Setting name&lt;/p&gt;
* $key **string** - &lt;p&gt;Optional key of settings to look in&lt;/p&gt;



### setSetting

    \Modern\Wordpress\Settings Modern\Wordpress\Plugin::setSetting(string $name, mixed $val, string $key)

Set the value of a settings option



* Visibility: **public**
* This method is defined by [Modern\Wordpress\Plugin](Modern-Wordpress-Plugin.md)


#### Arguments
* $name **string** - &lt;p&gt;Setting name&lt;/p&gt;
* $val **mixed** - &lt;p&gt;Setting value&lt;/p&gt;
* $key **string** - &lt;p&gt;Settings key&lt;/p&gt;



### getData

    mixed|NULL Modern\Wordpress\Plugin::getData(string $key)

Get data from persistent store



* Visibility: **public**
* This method is defined by [Modern\Wordpress\Plugin](Modern-Wordpress-Plugin.md)


#### Arguments
* $key **string** - &lt;p&gt;The data key to load&lt;/p&gt;



### data

    mixed|NULL Modern\Wordpress\Plugin::data(string $key)

Alias for getData()



* Visibility: **public**
* This method is defined by [Modern\Wordpress\Plugin](Modern-Wordpress-Plugin.md)


#### Arguments
* $key **string** - &lt;p&gt;The data key to load&lt;/p&gt;



### setData

    mixed|NULL Modern\Wordpress\Plugin::setData(string $key, mixed $data)

Save data to persistent store



* Visibility: **public**
* This method is defined by [Modern\Wordpress\Plugin](Modern-Wordpress-Plugin.md)


#### Arguments
* $key **string** - &lt;p&gt;The data key to save&lt;/p&gt;
* $data **mixed** - &lt;p&gt;The data to save&lt;/p&gt;



### pluginFile

    string Modern\Wordpress\Plugin::pluginFile(string $pathfile, string|FALSE $type)

Get a plugin file path



* Visibility: **public**
* This method is defined by [Modern\Wordpress\Plugin](Modern-Wordpress-Plugin.md)


#### Arguments
* $pathfile **string** - &lt;p&gt;The file path and name&lt;/p&gt;
* $type **string|FALSE** - &lt;p&gt;The file type or FALSE if file type is included in $pathfile&lt;/p&gt;



### fileUrl

    string Modern\Wordpress\Plugin::fileUrl(string $filename)

Get a plugin file url



* Visibility: **public**
* This method is defined by [Modern\Wordpress\Plugin](Modern-Wordpress-Plugin.md)


#### Arguments
* $filename **string** - &lt;p&gt;The file path and name (including extension)&lt;/p&gt;



### useScript

    void Modern\Wordpress\Plugin::useScript(string $script, array $localization)

Use a registered script



* Visibility: **public**
* This method is defined by [Modern\Wordpress\Plugin](Modern-Wordpress-Plugin.md)


#### Arguments
* $script **string** - &lt;p&gt;The script to use&lt;/p&gt;
* $localization **array** - &lt;p&gt;Localization data to pass to the script&lt;/p&gt;



### useStyle

    void Modern\Wordpress\Plugin::useStyle(string $style)

Use a registered stylesheet



* Visibility: **public**
* This method is defined by [Modern\Wordpress\Plugin](Modern-Wordpress-Plugin.md)


#### Arguments
* $style **string** - &lt;p&gt;The stylesheet to use&lt;/p&gt;



### getTemplate

    string Modern\Wordpress\Plugin::getTemplate(string $template)

Get the location of a template file



* Visibility: **public**
* This method is defined by [Modern\Wordpress\Plugin](Modern-Wordpress-Plugin.md)


#### Arguments
* $template **string** - &lt;p&gt;Plugin template to look for (without file extension)&lt;/p&gt;



### getTemplateContent

    string Modern\Wordpress\Plugin::getTemplateContent(string $template, array $vars)

Get the content of a template



* Visibility: **public**
* This method is defined by [Modern\Wordpress\Plugin](Modern-Wordpress-Plugin.md)


#### Arguments
* $template **string** - &lt;p&gt;Plugin template to load (without file extension)&lt;/p&gt;
* $vars **array** - &lt;p&gt;Variables to extract and make available to template&lt;/p&gt;



### rollCall

    array Modern\Wordpress\Plugin::rollCall(array $plugins)

Internal: Framework Plugin Finder



* Visibility: **public**
* This method is defined by [Modern\Wordpress\Plugin](Modern-Wordpress-Plugin.md)


#### Arguments
* $plugins **array** - &lt;p&gt;Found plugins&lt;/p&gt;



### __clone

    void Modern\Wordpress\Pattern\Singleton::__clone()

Private clone method to prevent cloning of the instance of the
*Singleton* instance.



* Visibility: **private**
* This method is defined by [Modern\Wordpress\Pattern\Singleton](Modern-Wordpress-Pattern-Singleton.md)




### instance

    \Modern\Wordpress\Pattern\Singleton Modern\Wordpress\Pattern\Singleton::instance()

Create Instance



* Visibility: **public**
* This method is **static**.
* This method is defined by [Modern\Wordpress\Pattern\Singleton](Modern-Wordpress-Pattern-Singleton.md)



