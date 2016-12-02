Modern\Wordpress\Plugin\Widget
===============

Provides a base class to support rapid development of widgets.




* Class name: Widget
* Namespace: Modern\Wordpress\Plugin
* This is an **abstract** class
* Parent class: WP_Widget





Properties
----------


### $name

    public string $name = 'Modern Wordpress Widget'





* Visibility: **public**


### $description

    public string $description = 'A modern wordpress widget'





* Visibility: **public**


### $classname

    public string $classname





* Visibility: **public**


### $plugin

    protected \Modern\Wordpress\Plugin\Plugin $plugin





* Visibility: **protected**
* This property is **static**.


### $settings

    public array $settings = array()





* Visibility: **public**


Methods
-------


### setPlugin

    void Modern\Wordpress\Plugin\Widget::setPlugin(\Modern\Wordpress\Plugin $plugin)

Set Plugin



* Visibility: **public**


#### Arguments
* $plugin **[Modern\Wordpress\Plugin](Modern-Wordpress-Plugin.md)** - &lt;p&gt;The plugin associated with these settings&lt;/p&gt;



### getPlugin

    \Modern\Wordpress\Plugin\Plugin Modern\Wordpress\Plugin\Widget::getPlugin()

Get Plugin



* Visibility: **public**




### enableOn

    mixed Modern\Wordpress\Plugin\Widget::enableOn(\Modern\Wordpress\Plugin\Plugin $plugin)

Enable Widget On Plugin



* Visibility: **public**
* This method is **static**.


#### Arguments
* $plugin **Modern\Wordpress\Plugin\Plugin** - &lt;p&gt;The plugin that this widget belongs to&lt;/p&gt;



### __construct

    void Modern\Wordpress\Plugin\Widget::__construct(string $id_base, string $name, array $widget_options, array $control_options)

Constructor



* Visibility: **public**


#### Arguments
* $id_base **string** - &lt;p&gt;Root ID for all widgets of this type&lt;/p&gt;
* $name **string** - &lt;p&gt;Name for this widget&lt;/p&gt;
* $widget_options **array** - &lt;p&gt;Option array passed to wp_register_sidebar_widget()&lt;/p&gt;
* $control_options **array** - &lt;p&gt;Option array passed to wp_register_widget_control()&lt;/p&gt;



### form

    string Modern\Wordpress\Plugin\Widget::form(array $instance)

Creates a settings form for the widget



* Visibility: **public**


#### Arguments
* $instance **array** - &lt;p&gt;The widget instance settings&lt;/p&gt;



### widget

    void Modern\Wordpress\Plugin\Widget::widget(array $args, array $instance)

Echoes the widget content.



* Visibility: **public**


#### Arguments
* $args **array** - &lt;p&gt;Display arguments including &#039;before_title&#039;, &#039;after_title&#039;, &#039;before_widget&#039;, and &#039;after_widget&#039;.&lt;/p&gt;
* $instance **array** - &lt;p&gt;The settings for the particular instance of the widget.&lt;/p&gt;


