Open up a terminal on your machine or use PuTTy if you use Windows. Log into your Assembly using the supplied ssh command. It should look something
like this:

    $ ssh trlzz@ssh.jumpstarter.io

Now we can install a stack to run our project, the easiest way to get a functioning stack is to install it using our package manager. But first we need to get the repo database:

    $ jumpstart -Sy


Now we can install a stack to run our project, the easiest way to get a
functioning stack is to install it using our package manager:

    $ jumpstart -Sy php5 nginx

This installs the HTTP server and reverse proxy Nginx, php5 (cli) and php5-fpm.

To test the installation, fire up your favourite editor (emacs/nano/vim) and put the following code

```php
    <?php
        phpinfo();
    ?>
```
in _/app/code/src/index.php_

However the daemons aren't running yet; we need to start Nginx and php5-fpm.

####Starting Nginx

To start Nginx we need to supply it with a configuration file. A default configuration file was created when installing Nginx with the jumpstart command and is located in _/app/code/nginx/nginx.conf_. To start Nginx with this configuration file the following command is used:

    $ nginx -c /app/code/nginx/nginx.conf

Nginx should now be running.

Stop the daemon with `Ctrl+c`

####Starting php5-fpm

To start php5-fpm we need to supply two command line arguments. Where the _php-fpm.conf_ is and the directory where the _php.ini_ file resides. 

    $ /app/code/php5/php5-fpm -y /app/code/php5/php-fpm.conf -c /app/code/php5

php5-fpm should now be running.

Stop the daemon with `Ctrl+c`

###Daemonization using init.js

The easiest way to run the daemons is to use our init-system, it is built in
Node.js so first off we need to install that.

    $ jumpstart -S nodejs

The Jumpstarter repository `trail` contains the init-scripts, so we clone it into /app/code

    $ git clone https://github.com/jumpstarter-io/trail.git /app/code/trail

Now we have to set up the init-script to start php-fpm and nginx, we will use
init.js previously mentioned. We just need to link it to the right place:

    $ ln -s /app/code/trail/init.js /app/code/init

We also need to have a configuration file with the daemons it should start. We
start with the template that comes with trail:

    $ cp /app/code/trail/daemons.json /app/code/daemons.json

Try to start the init script now to see that everything is in order (just write `/app/code/init` and press enter):

    $ /app/code/init
        [2014-10-27 13:14:06] [init.js/example/bash] starting daemon: [/bin/bash '-c' 'echo "This is an example init daemon!" >
        &2; sleep infinity']
        [2014-10-27 13:14:06] [example/bash] This is an example init daemon!

Stop the init script with `Ctrl+c`

Now we change `daemons.json` so it will start our stack instead.
Open `/app/code/daemons.json` with your favourite text editor (via terminal you can always use `nano /app/code/daemons.json`). Change it to:

    {
        "php-fpm": {
            "exec": ["/app/code/php5/php5-fpm", "-y", "/app/code/php5/php-fpm.conf", "-c", "/app/code/php5"]
        },
        "nginx": {
            "pre_exec": ["/app/code/nginx/pre-exec"],
            "exec": ["/app/code/nginx/nginx", "-c", "/app/code/nginx/nginx.conf"]
        }
    }

(Press Ctrl+x then y, then Enter to save the file and exit nano)

Start the init script again:

    $ /app/code/init

###Testing the installation

Navigate to your assembly's url by clicking the link on the assembly overview page. It should now show a phpinfo page.
