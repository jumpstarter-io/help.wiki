This is a quickstart guide that will show you the bare minimum for creating
a WordPress theme based app in Jumpstarter.

## Assembly

Without an Assembly we can't do much at all, create a new one and call it "WordPress".

Open up a terminal on your machine or use PuTTy if you are on Windows. Log into your Assembly using the supplied ssh command. It should look something like this:

    $ ssh trlzz@ssh.jumpstarter.io

Now we can install a stack to run our project, the easiest way to get a functioning stack is to install it using our package manager. But first we need to get the repo database:

    $ jumpstart -Sy

Now we are ready to install php-fpm and nginx so we can run WordPress:

    $ jumpstart -S php5 nginx

The easiest way to run the daemons is to use our init-system called `init.js`, it is written in node so first we need to install that:

    $ jumpstart -S nodejs

The Jumpstarter repository `trail` contains `init.js`, so we clone it into `/app/code`:

    $ git clone https://github.com/jumpstarter-io/trail.git /app/code/trail

### Installing WordPress

Clone the latest version of WordPress:

    $ git clone --depth=1 -b 4.1-branch https://github.com/WordPress/WordPress.git /app/code/src

It is recommended to use [sqlite](http://www.sqlite.org/) as the database. We can use the [Wordpress SQLite Integration Plugin](https://wordpress.org/plugins/sqlite-integration/installation/) for this. We follow the install instructions:

    $ svn export http://plugins.svn.wordpress.org/sqlite-integration/tags/1.7/ /app/code/src/wp-content/plugins/sqlite-integration
    
    $ cp /app/code/src/wp-content/plugins/sqlite-integration/db.php /app/code/src/wp-content/db.php
    
    $ cp /app/code/src/wp-config-sample.php /app/code/src/wp-config.php

Note that we will let all users of the theme app use the same wp-config.php, this is not a problem. The only thing we actually need to change is the Authentication Unique keys. Go to this URL (https://api.wordpress.org/secret-key/1.1/salt/), copy it and replace the lines in the wp-config file. Save the file and exit.

### Integrating WordPress with Jumpstarter

The Jumpstarter arcitechture divides the code base and the state into one read-only and one writable volume. All your code should reside in `/app/code` and your state in `/app/state` where you will keep i.e. file uploads and your database.  This means that `/app/code` will not be writable when your app runs as a real instance and uploads (pictures, etc) to `/app/code/src/wp-content/uploads` will fail. We must therefore redirect uploads to the state volume instead with the following symlink:

    $ ln -s /app/state/uploads /app/code/src/wp-content/uploads

We also want to integrate WordPress with Jumpstarter so we remove the installer, allow users to login directly from Jumpstarter, force the app specific theme to be used, etc. The easiest way to do that is to use the official [Jumpstarter WordPress plugin](https://github.com/jumpstarter-io/wp-jumpstarter):

    $ git clone https://github.com/jumpstarter-io/wp-jumpstarter.git /app/code/src/wp-content/plugins/jumpstarter

This plugin requires that `js-init.php` should run before WordPress starts so it can run auto install and environment sync before the blog/theme can be accessed. This can be done through `init.js` as we will now show.

We must also set some configuration required by Jumpstarter in `wp-config.php`. Open it with your favorite editor, eg. nano

    nano /app/code/src/wp-config.php 

And insert the following **at the top of the file**:

    define('DISALLOW_FILE_MODS', true);
    define('DB_DIR', "/app/state/wp-db");

If you do not insert the above config at the top it may be inserted below the `require_once(ABSPATH . 'wp-settings.php');` which will cause the install to fail as the constants are declared too late.

The `DISALLOW_FILE_MODS` configuration is important and enforced as it makes no sense to allow end users to modify their files and upload themes and plugins as it breaks the "app" abstraction. It would also fail since the WordPress files are not writable. The `DB_DIR` is where the database should be installed. This directory can simply be deleted in the assembly if you want to test it with a clean slate. If the folder does not exist the Jumpstarter plugin assumes WordPress has not been installed.

### Daemonization using init.js

Now we have to set up the init-script to start php-fpm and nginx so WordPress works, we will use `init.js` as previously mentioned. We just link it so it runs as init when the instance starts:

    $ ln -s /app/code/trail/init.js /app/code/init

We also need to have a configuration file with the daemons it should start. We start with the template that comes with trail:

    $ cp /app/code/trail/daemons.json /app/code/daemons.json

Try to start the init script now to see that everything is in order (just write `/app/code/init` and press enter):

    $ /app/code/init
        [2014-10-27 13:14:06] [init.js/example/bash] starting daemon: [/bin/bash '-c' 'echo "This is an example init daemon!" >
        &2; sleep infinity']
        [2014-10-27 13:14:06] [example/bash] This is an example init daemon!

(To exit the init script, press `Ctrl+c`)

Now we change `daemons.json` so it will start our stack instead. Run `cat > /app/code/daemons.json`, paste the following and press CTRL+D (or use your favorite text editor):

    {
        "php-fpm": {
            "exec": ["/app/code/php5/php5-fpm", "-y", "/app/code/php5/php-fpm.conf"]
        },
        "nginx": {
            "pre_exec_list": [
                ["/app/code/nginx/pre-exec"],
                ["/bin/bash", "-c", "mkdir -p /app/state/uploads"],
                ["/bin/bash", "-c", "php /app/code/src/wp-content/plugins/jumpstarter/js-init.php"]
            ],
            "exec": ["/app/code/nginx/nginx", "-c", "/app/code/nginx/nginx.conf"]
        }
    }

If you've followed the steps above you should now be able to run the init script which should successfully install and start WordPress:

    $ /app/code/init

You should see a print out from the `js-init.php` script successfully installing and setting up WordPress. You will likely get the following alerts in the console:

    [nginx] <div style="position: absolute; margin-top: 250px; width: 700px; border: .5px dashed rgb(0, 0, 0);"><p style="margin: 10px;">Your webserver doesn't seem to be Apache. So the database directory access restriction by the .htaccess file may not function. We strongly recommend that you should restrict the access to the directory /app/state/wp-db/ in some other way.</p></div>

This is harmless because `/app/state/wp-db/` is not in the web root (`/app/code/src/`) and can thus not be accessed remotely.

    [nginx] nginx: [alert] could not open error log file: open() "/var/log/nginx/error.log" failed (2: No such file or directory)

This is also an harmless alert. Nginx is trying to open the hard coded default log file before it has loaded it's configuration file that redirects errors to `STDERR`. Unfortunately this alert is impossible to disable (we tried) since it's printed before the configuration is even read.

While the init script is running, go ahead and visit the assembly in the browser by following the "HTTP link" on the assembly page. WordPress should load and be ready to be used. Now we are done with the Assembly and can proceed to create our app.

## Creating and testing the app 

First snapshot the assembly so we can start test instances for it. Then create an app in the assembly view. As an example, let's say you want to sell [the "Twentythirteen" theme](https://wordpress.org/themes/twentythirteen), so name it "Twentythirteen".

The official Jumpstarter plugin you installed uses meta data called "extra environment" where the theme for the app can be optionally specified and enforced. In the view for your new app, click the "Environment" tab, change it to the following:

    {
        "theme": "twentythirteen"
    }

Save and go to the app "Portals" tab. WordPress is recommended to have the following portals:

    [
        {
            "label": "Home",
            "path": "/",
            "auth": false
        },
        {
            "label": "Admin",
            "path": "/wp-login.php",
            "auth": true
        }
    ]

Save and go to the app "Test" tab. Press "New Test Instance" and wait for it to start. Then go to "Actions" -> "View in Browser". You should be taken to a new WordPress blog with the "twentythirteen" theme you specified in the extra environment.

Now we try to login as an admin, go to `/wp-login.php` on the site. You should see a "Login with Jumpstarter" link in the login form. Using it should trigger a feature we'd like to call "reflected login". It uses your Jumpstarter session to authenticate the app owner and allows the user to go to the admin panel with a single click. When you are logged in, log out so you can test logging in from Jumpstarter instead with "Portals".

Go back to the test instance list for your new app and click "Actions" -> "Visit Instance Page". Here you can see how the app will look like for a subscribed user and test the portals as well. Using the "Admin" portal should immediately log you into the admin interface with a single click.

While logged in as the admin you should have a look at the theme section. The Jumpstarter plugin overrides the theme selection so not even super admins can change the theme or display other themes. As a theme developer this example shows the power of the platform. You only need to maintain a single assembly for WordPress with all your themes installed, you can then create a large number of apps in this assembly with the specific theme configured via the "Extra Environment" and sell them individually. You can also update WordPress once in your assembly and deploy that update to all your apps and subscribers at the same time.

## Email settings

Outgoing email doesn't work out of the box in your assembly and apps for several reasons. That's why we put together a separate guide about [Sending Email on Jumpstarter](Sending Email) that explains how to conveniently set everything up and discuss the topic.

##Pretty Permalinks (optional)

Since we recommend you to use Nginx instead of Apache you need to do some extra settings to your Nginx configuration if you want pretty permalinks. Chat with our developers and they will help you out, or read more about how to [setup Nginx for WordPress](http://codex.wordpress.org/Nginx).

Have fun!