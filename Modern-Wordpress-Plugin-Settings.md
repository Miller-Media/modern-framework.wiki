Modern\Wordpress\Plugin\Settings
===============

Provides base class to easily define new plugin settings.




* Class name: Settings
* Namespace: Modern\Wordpress\Plugin
* This is an **abstract** class
* Parent class: [Modern\Wordpress\Pattern\Singleton](Modern-Wordpress-Pattern-Singleton.md)





Properties
----------


### $_instance

    protected \Modern\Wordpress\Pattern\Instance $_instance





* Visibility: **protected**
* This property is **static**.


### $key

    public string $key = 'main'





* Visibility: **public**


### $settings

    protected array $settings





* Visibility: **protected**


### $plugin

    protected \Modern\Wordpress\Plugin\Plugin $plugin





* Visibility: **protected**


### $storageId

    protected string $storageId





* Visibility: **protected**


Methods
-------


### __construct

    mixed Modern\Wordpress\Pattern\Singleton::__construct()

Protected constructor to prevent creating a new instance of the
*Singleton* via the `new` operator from outside of this class.



* Visibility: **protected**
* This method is defined by [Modern\Wordpress\Pattern\Singleton](Modern-Wordpress-Pattern-Singleton.md)




### setPlugin

    void Modern\Wordpress\Plugin\Settings::setPlugin(\Modern\Wordpress\Plugin $plugin)

Set Plugin



* Visibility: **public**


#### Arguments
* $plugin **[Modern\Wordpress\Plugin](Modern-Wordpress-Plugin.md)** - &lt;p&gt;The plugin associated with these settings&lt;/p&gt;



### getPlugin

    \Modern\Wordpress\Plugin\Plugin Modern\Wordpress\Plugin\Settings::getPlugin()

Get Plugin



* Visibility: **public**




### getStorageId

    string Modern\Wordpress\Plugin\Settings::getStorageId()

Get Storage ID



* Visibility: **public**




### getSetting

    mixed Modern\Wordpress\Plugin\Settings::getSetting(string $name)

Get A Setting



* Visibility: **public**


#### Arguments
* $name **string** - &lt;p&gt;The setting name&lt;/p&gt;



### setSetting

    \Modern\Wordpress\Plugin\this Modern\Wordpress\Plugin\Settings::setSetting(string $name, mixed $val)

Set A Setting



* Visibility: **public**


#### Arguments
* $name **string** - &lt;p&gt;The setting name&lt;/p&gt;
* $val **mixed** - &lt;p&gt;The setting value&lt;/p&gt;



### saveSettings

    \Modern\Wordpress\Plugin\this Modern\Wordpress\Plugin\Settings::saveSettings()

Persist settings to the database



* Visibility: **public**




### validate

    array Modern\Wordpress\Plugin\Settings::validate(array $data)

Validate Settings



* Visibility: **public**


#### Arguments
* $data **array** - &lt;p&gt;Input data&lt;/p&gt;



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



