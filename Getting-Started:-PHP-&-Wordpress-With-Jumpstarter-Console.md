This is a quickstart guide that will show you the bare minimum for creating
a WordPress theme based app in Jumpstarter with Jumpstarter Console.

## Prerequisites
[Jumpstarter Console](https://github.com/jumpstarter-io/help/wiki/Creating-your-first-App-on-Jumpstarter#jumpstarter-console) installed

## App

Without an app we can't do much at all, create a new one and call it "WordPress". Navigate to the `Containers` view and you should be presented with a list containing an app assembly. Click the `INFO` link and copy the JSC command.

Open up a terminal on your machine. Start jsc with the command from `INFO`. It should look something like this:

    $ jsc trlzz

### Deploying WordPress

Deploy:

    trlzz> deploy https://github.com/jumpstarter-io/recipe-sample-wordpress.git

The git repository includes a recipe which is a file with a list of commands that the console will run, have a look in the [recipe for WordPress](https://github.com/jumpstarter-io/recipe-sample-wordpress/blob/master/Jumpstart-Recipe) to see how it works.
If you've followed the steps above you should now be able to run the init script which should successfully install and start WordPress:

    trlzz> run

You should see a print out from the `js-init.php` script successfully installing and setting up WordPress. You will likely get the following alerts in the console:

    [nginx] <div style="position: absolute; margin-top: 250px; width: 700px; border: .5px dashed rgb(0, 0, 0);"><p style="margin: 10px;">Your webserver doesn't seem to be Apache. So the database directory access restriction by the .htaccess file may not function. We strongly recommend that you should restrict the access to the directory /app/state/wp-db/ in some other way.</p></div>

This is harmless because `/app/state/wp-db/` is not in the web root (`/app/code/src/`) and can thus not be accessed remotely.

    [nginx] nginx: [alert] could not open error log file: open() "/var/log/nginx/error.log" failed (2: No such file or directory)

This is also an harmless alert. Nginx is trying to open the hard coded default log file before it has loaded it's configuration file that redirects errors to `STDERR`. Unfortunately this alert is impossible to disable (we tried) since it's printed before the configuration is even read.

Now WordPress should be up and running. To verify this you can click on the `HTTP` link in the container view and you should see the default WordPress welcome site.

### Customizing the example recipe

Customizing the example recipe is done by first git cloning the repo and then making changes to it. 

```bash
git clone https://github.com/jumpstarter-io/recipe-sample-wordpress
```

_If you are deploying from Windows_: make sure that your editor saves the files with unix line endings.

#### Using a publicly available theme

To use a publicly available theme we just need to download it during the deploy and unzip it to the WordPress themes folder. Add lines like the following to the recipe file substituting accordingly.

```bash
# Download the theme file using wget
run wget http://www.themehost.com/theme/themefile.zip
# Unzip the theme to the correct folder
run unzip -d /app/code/src/wp-content/themes/ themefile.zip
```

#### Using a non public theme

In this case we need to put the theme file into the same directory as the recipe files. As the file automatically gets synced to the assembly when deploying we only need to add one command to the recipe.

```bash
# Unzip the theme to the correct folder
run unzip -d /app/code/src/wp-content/themes/ themefile.zip
```

#### Enabling a theme

Installing a theme is not enough to make WordPress actually use it. We also need to tell the Jumpstarter plugin that the theme should be used. We do that by editing the file called [wp-env.json](https://github.com/jumpstarter-io/wp-jumpstarter#wp-envjson).  The example `wp-env.json` file contains an instruction for the Jumpstarter plugin to use the theme named `twentyfourteen`, which is a part of the WordPress distribution. The name of the theme should match the name of the folder containing the theme. For example, if we have a theme called "my-theme" we need to make the `wp-env.json` file look like this:

```json
{
	"theme": "my-theme"
}
```

#### Using plugins

Plugins are installed the same way as themes but they are unzipped into the plugins directory at `/app/code/src/wp-content/plugins/`. Example plugin install:

```bash
# Download the plugin file
run wget http://www.pluginhost.com/plugin/pluginfile.zip
# Unzip the plugin to the correct folder
run unzip -d /app/code/src/wp-content/plugins/ pluginfile.zip
```

We have divided the concept of plugins into two categories: `plugins` and `user_plugins`. `plugins` are always enabled and the user has no way of disabling them, while `user_plugins` are enabled if the user so chooses. As with themes, plugins are defined in `wp-env.json`:

```json
{
	"plugins": ["hello.php"]
}
```

The above plugins definition would enable the plugin called `hello.php` that is located in the folder `wp-content/plugins`. If we have a plugin called `my-plugin` it would be enabled like this:

```json
{
	"plugins": ["my-plugin/my-plugin.php"]
}
```

The above plugins definition would mean that `my-plugin` would always be enabled with no way of letting the user disable it. If you want that you can use a configuration like this:

```json
{
	"user_plugins": ["my-plugin/my-plugin.php"]
}
```

### Further reading

Take a look at the [Recipe Example](https://github.com/jumpstarter-io/recipe-sample-wordpress) and also the [Jumpstarter WordPress Plugin](https://github.com/jumpstarter-io/wp-jumpstarter) to find out how easy it is to enable your themes and plugins.

Have fun!
