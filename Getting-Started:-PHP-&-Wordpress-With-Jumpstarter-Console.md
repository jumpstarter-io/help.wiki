This is a quickstart guide that will show you the bare minimum for creating
a WordPress theme based app in Jumpstarter with Jumpstarter Console.

## Prerequisites
[Jumpstarter Console](https://github.com/jumpstarter-io/help/wiki/Creating-your-first-App-on-Jumpstarter#developer-console) installed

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

### Now what?

Take a look at the [Recipe Example](https://github.com/jumpstarter-io/recipe-sample-wordpress) and also the [Jumpstarter WordPress Plugin](https://github.com/jumpstarter-io/wp-jumpstarter) to find out how easy it is to enable your themes and plugins.

Have fun!