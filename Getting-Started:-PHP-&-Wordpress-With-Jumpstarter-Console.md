This is a quickstart guide that will show you the bare minimum for creating
a WordPress theme based app in Jumpstarter with Jumpstarter Console.

## Prerequisites
[Jumpstarter Console](https://github.com/jumpstarter-io/jsc) installed

## Assembly

Without an Assembly we can't do much at all, create a new one and call it "WordPress".

Open up a terminal on your machine. Start jsc. It should look something like this:

    $ jsc trlzz

### Deploying WordPress

Deploy:

    trlzz> deploy https://github.com/jumpstarter-io/wordpress-recipe.git

Note that we will let all users of the theme app use the same wp-config.php, this is not a problem. The only thing we actually need to change is the Authentication Unique keys. Go to this URL (https://api.wordpress.org/secret-key/1.1/salt/), copy it and replace the lines in the wp-config file. Save the file and exit.

If you've followed the steps above you should now be able to run the init script which should successfully install and start WordPress:

    trlzz> run

You should see a print out from the `js-init.php` script successfully installing and setting up WordPress. You will likely get the following alerts in the console:

    [nginx] <div style="position: absolute; margin-top: 250px; width: 700px; border: .5px dashed rgb(0, 0, 0);"><p style="margin: 10px;">Your webserver doesn't seem to be Apache. So the database directory access restriction by the .htaccess file may not function. We strongly recommend that you should restrict the access to the directory /app/state/wp-db/ in some other way.</p></div>

This is harmless because `/app/state/wp-db/` is not in the web root (`/app/code/src/`) and can thus not be accessed remotely.

    [nginx] nginx: [alert] could not open error log file: open() "/var/log/nginx/error.log" failed (2: No such file or directory)

This is also an harmless alert. Nginx is trying to open the hard coded deafult log file before it has loaded it's configuration file that redirects errors to `STDERR`. Unfortunately this alert is impossible to disable (we tried) since it's printed before the configuration is even read.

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