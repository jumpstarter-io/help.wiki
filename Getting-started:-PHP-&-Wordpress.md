This is a quickstart guide that will show you the bare minimum for creating
an app.

## Assembly

Without an Assembly we can't do much at all, create a new one and call it "trail".

Open up a terminal on your machine or use PuTTy if you are on Windows. Log into your Assembly using the supplied ssh command. It should look something
like this:

    $ ssh trlzz@ssh.jumpstarter.io

Now we can install a stack to run our project, the easiest way to get a
functioning stack is to install it using our package manager. But first we need
to get the repo database:

    $ jumpstart -Sy

Now we are ready to install php-fpm and nginx:

    $ jumpstart -S php5 nginx

The easiest way to run the daemons is to use our init-system, it is built in
Node.js so first off we need to install that.

    $ jumpstart -S nodejs

This Jumpstarter repository `trail` contains the init-scripts, so we clone into /app/code

    $ git clone https://github.com/jumpstarter-io/trail.git /app/code/trail

### Installing WordPress

Clone the latest version of WordPress:

    $ git clone -b 4.0-branch https://github.com/WordPress/WordPress.git /app/code/src

### Daemonization using init.js

Now we have to set up the init-script to start php-fpm and nginx, we will use
init.js previously mentioned. We just linked it to the right place:

    $ ln -s /app/code/trail/init.js /app/code/init

We also need to have a configuration file with the daemons it should start. We
start with the template that comes with trail:

    $ cp /app/code/trail/daemons.json /app/code/daemons.json

Try to start the init script now to see that everything is in order (just write `/app/code/init` and press enter):

    $ /app/code/init
        [2014-10-27 13:14:06] [init.js/example/bash] starting daemon: [/bin/bash '-c' 'echo "This is an example init daemon!" >
        &2; sleep infinity']
        [2014-10-27 13:14:06] [example/bash] This is an example init daemon!

(To exit the init script, press `Ctrl+c`)

Now we change `daemons.json` so it will start our stack instead.
Open `/app/code/daemons.json` with your favourite text editor (via terminal you can always use `nano /app/code/daemons.json`). Change it to:

    {
        "php-fpm": {
            "pre_exec": ["/bin/bash", "-c", "set -e; mkdir -p /app/state/db; mkdir -p /app/state/uploads"],
            "exec": ["/app/code/php5/php5-fpm", "-y", "/app/code/php5/php-fpm.conf"]
        },
        "nginx": {
            "pre_exec": ["/app/code/nginx/pre-exec"],
            "exec": ["/app/code/nginx/nginx", "-c", "/app/code/nginx/nginx.conf"]
        }
    }

(Press Ctrl+x then y, then Enter to save the file and exit nano)

###Adapting Wordpress

The Jumpstarter arcitechture divides the code base and the state into one read-only and one writable location. All your code should reside in `/app/code` and your state in `/app/state` where you will keep i.e. file uploads and your database. We recommend you to use SQLite instead of MySQL and in order to do so we need to install a SQLite plugin.

    $ git clone https://github.com/daniel-marklund/sqlite-plugin-wordpress.git /app/code/src/wp-content/plugins/sqlite-integration
    
According to the read me file of the plugin we need to copy the db.php file to the wp-content folder in order for it to work.

    $ cp /app/code/src/wp-content/plugins/sqlite-integration/db.php /app/code/src/wp-content

Now we need to point some common folders in Wordpress to the `/app/state`. By using symlinks we can simulate that they reside in their normal location.

    $ ln -s /app/state/db /app/code/src/wp-content/database

    $ ln -s /app/state/uploads /app/code/src/wp-content/uploads
    
Now we have a version of Wordpress with SQLite support installed. The last thing we need to do is to write a config file. Wordpress provides a sample, so we will use that one by simply renaming it.

    $ mv /app/code/src/wp-config-sample.php /app/code/src/wp-config.php
    $ nano /app/code/src/wp-config.php

The only thing we actually need to change is the Authentication Unique keys. Go to this URL (https://api.wordpress.org/secret-key/1.1/salt/), copy it and replace the lines in the wp-config file. Save the file and exit.

If you've followed the steps above you should now be able to run the init script and visit the assembly in your browser to meet a WordPress installation.

    $ /app/code/init


### Minimal integration, creating config.json

The least we have to do is define a "portal", these tells the user how to visit
their application. It does not have to be the root path but for our WordPress
blog it will be. So the minimal config.json will be:
    
    {
        "portals": [
            {"label": "Home", "path": "/"}
        ],
        "settings": {
            "assembly": [],
            "apps" : {}
        }
    }

Copy that and save it to `/app/code/config.json`.

Now we are done with the Assembly and can proceed to create our app.

## Creating and testing the app 

Create an app in the assembly view.

Now you have to create a snapshot of the assembly or it will not be possible to
create test instances, but first you have to turn off the assembly. After you
have snapshotted the Assembly you can start it back up again.

Now you can create your first test instance, this will look and behave almost
exactly as subscribed apps.
