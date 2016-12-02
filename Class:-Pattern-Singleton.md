Modern\Wordpress\Pattern\Singleton
===============

Implements singleton design pattern




* Class name: Singleton
* Namespace: Modern\Wordpress\Pattern
* This is an **abstract** class





Properties
----------


### $_instance

    protected \Modern\Wordpress\Pattern\Instance $_instance





* Visibility: **protected**
* This property is **static**.


Methods
-------


### __construct

    mixed Modern\Wordpress\Pattern\Singleton::__construct()

Protected constructor to prevent creating a new instance of the
*Singleton* via the `new` operator from outside of this class.



* Visibility: **protected**




### __clone

    void Modern\Wordpress\Pattern\Singleton::__clone()

Private clone method to prevent cloning of the instance of the
*Singleton* instance.



* Visibility: **private**




### instance

    \Modern\Wordpress\Pattern\Singleton Modern\Wordpress\Pattern\Singleton::instance()

Create Instance



* Visibility: **public**
* This method is **static**.



