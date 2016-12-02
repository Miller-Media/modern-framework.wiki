Modern\Wordpress\CLI
===============

Implements commands that can be executed from the WP CLI.




* Class name: CLI
* Namespace: Modern\Wordpress
* Parent class: WP_CLI_Command







Methods
-------


### createPlugin

    mixed Modern\Wordpress\CLI::createPlugin($args, $assoc)

Creates a new boilerplate modern wordpress plugin.



* Visibility: **public**


#### Arguments
* $args **mixed** - &lt;p&gt;array		Positional command line arguments&lt;/p&gt;
* $assoc **mixed** - &lt;p&gt;array       Named command line arguments&lt;/p&gt;
&lt;h2&gt;OPTIONS&lt;/h2&gt;
&lt;name&gt;
: The name of the plugin.

[--vendor=&lt;vendor&gt;]
: The name of the plugin provider.

[--namespace=&lt;namespace&gt;]
: The Vendor\Package namespace for the plugin.

[--slug=&lt;slug&gt;]
: The directory name that the plugin will be created in.

[--description=&lt;description&gt;]
: The plugin description.

[--author=&lt;author&gt;]
: The name of the plugin author.

[--author-url=&lt;author_url&gt;]
: The plugin author web url.

[--plugin-url=&lt;plugin_url&gt;]
: The plugin project url.

## EXAMPLES

    # Create a new plugin
    $ wp mwp create &quot;My New Plugin&quot; --vendor=&quot;My Company&quot; --slug=&quot;example-plugin-dir&quot; --namespace=&quot;MyCompany\MyPlugin&quot; --description=&quot;A new plugin to customize.&quot;
    Success: Plugin successfully created in &#039;example-plugin-dir&#039;.



### updateBoilerplate

    mixed Modern\Wordpress\CLI::updateBoilerplate($args, $assoc)

Update the wordpress plugin boilerplate



* Visibility: **public**


#### Arguments
* $args **mixed** - &lt;p&gt;array		Positional command line arguments&lt;/p&gt;
* $assoc **mixed** - &lt;p&gt;array       Named command line arguments&lt;/p&gt;
&lt;h2&gt;OPTIONS&lt;/h2&gt;
&lt;url&gt;
: The download url of the current boilerplate to update to

## EXAMPLES

    # Update the boilerplate
    $ wp mwp update-boilerplate https://github.com/Miller-Media/wp-plugin-boilerplate/archive/master.zip
    Success: Boilerplate successfully updated.


