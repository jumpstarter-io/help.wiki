This is a quickstart guide that will show you the bare minimum for creating
an app.

## Assembly

Without an Assembly we can't do much at all, create a new one and call it "trail".

Log into your Assembly using the supplied ssh command. It should look something
like this:

    $ ssh cjlrs-trlzz@ssh.jumpstarter.io

Now we can install a stack to run our project, the easiest way to get a
functioning stack is to install it using our package manager. But first we need
to get the repo database:

    $ jumpstart -Sy

Now we are ready to install node.js

    $ jumpstart -S nodejs

The easiest way to run the daemons is to use our init-system, it is resident in
this repo (`trail`), so we clone it to an reasonable path

    $ git clone https://github.com/jumpstarter-io/trail.git /app/code/trail

Another nice feature with with cloning `trail` is that it has a quick install
for npm which we will need later. Might aswell install that now

    $ /app/code/trail/install-npm.sh
    
        Installing npm [v1.4.21]...  Cloning into '/app/code/npm'...
        remote: Counting objects: 31990, done.  remote: Total 31990
        (delta 0), reused 0 (delta 0) Receiving objects: 100%
        (31990/31990), 17.03 MiB | 731.00 KiB/s, done.  Resolving
        deltas: 100% (15965/15965), done.  Checking
        connectivity... done.
        
        ...
    
    $ npm -v
    
        1.4.21

### Installing Ghost

Clone the Jumpstarter modified Ghost from our repo:

    $ git clone -b js-example https://github.com/jumpstarter-io/Ghost.git /app/code/src

First off we need to configure ghost to use the right port for HTTP and db path,
luckily we have prepared such a config, so all we need to do is copy it in
place:

    $ cd /app/code/src
    $ cp config.example.jumpstarter.js config.js

Ghost needs some modules to be installed, so we run a series of package manager
commands:

    $ npm install
    $ npm install --production
    $ grunt init -v
    $ grunt prod -v

Now ghost should be fully functional, you can try it out by starting it
manually with:

    $ env NODE_ENV=production npm start /app/code/src

The URL in the assembly view should now be working shortly!

### Daemonization using init.js

It is time to set up init.js to automatically start ghost when the container
starts. First we link in init.js to be our init:

    $ ln -s /app/code/trail/init.js /app/code/init

We also need to have a configuration file with the daemons it should start. We
start with the template that comes with trail:

    $ cp /app/code/trail/daemons.json /app/code/daemons.json

Try to start the init script now to see that everything is in order:

    $ /app/code/init
        [2014-10-27 13:14:06] [init.js/example/bash] starting daemon: [/bin/bash '-c' 'echo "This is an example init daemon!" >
        &2; sleep infinity']
        [2014-10-27 13:14:06] [example/bash] This is an example init daemon!

Now we change `daemons.json` so it will start our stack instead. Open
`/app/code/daemons.json` with your favourite text editor. Change it to:

    {
        "ghost": {
            "exec": ["/bin/env", "NODE_ENV=production", "npm", "start", "/app/code/src"]
        }
    }

Now we can test that the ghost installation works by running the init
manually and visiting the listed url in the assembly page.

    $ /app/code/init

If everything works it is time to start defining how an app will work on this
assembly.

### Minimal integration, creating config.json

The least we have to do is define a "portal", these tells the user how
to visit their application. It does not have to be the root path but
for our ghost blog it will be. So the minimal config.json will be:
    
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
