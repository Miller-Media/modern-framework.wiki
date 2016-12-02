Modern\Wordpress\Annotation
===============

Provides placeholder methods for annotations.




* Class name: Annotation
* Namespace: Modern\Wordpress
* This is an **abstract** class







Methods
-------


### applyToObject

    array|NULL Modern\Wordpress\Annotation::applyToObject(object $instance, array $vars)

Apply to Object



* Visibility: **public**


#### Arguments
* $instance **object** - &lt;p&gt;The object which is documented with this annotation&lt;/p&gt;
* $vars **array** - &lt;p&gt;Persisted variables returned by previous annotations&lt;/p&gt;



### applyToProperty

    array|NULL Modern\Wordpress\Annotation::applyToProperty(object $instance, \Modern\Wordpress\ReflectionProperty $property, array $vars)

Apply to Property



* Visibility: **public**


#### Arguments
* $instance **object** - &lt;p&gt;The object that the property belongs to&lt;/p&gt;
* $property **Modern\Wordpress\ReflectionProperty** - &lt;p&gt;The reflection property of the object instance&lt;/p&gt;
* $vars **array** - &lt;p&gt;Persisted variables returned by previous annotations&lt;/p&gt;



### applyToMethod

    array|NULL Modern\Wordpress\Annotation::applyToMethod(object $instance, \Modern\Wordpress\ReflectionMethod $method, array $vars)

Apply to Method



* Visibility: **public**


#### Arguments
* $instance **object** - &lt;p&gt;The object that the method belongs to&lt;/p&gt;
* $method **Modern\Wordpress\ReflectionMethod** - &lt;p&gt;The reflection method of the object instance&lt;/p&gt;
* $vars **array** - &lt;p&gt;Persisted variables returned by previous annotations&lt;/p&gt;


