#Quickstart NodeJS

Open up a terminal on your machine or use PuTTy if you use Windows. Log into your Assembly using the supplied ssh command. It should look something
like this:

    $ ssh trlzz@ssh.jumpstarter.io

Now we can install a stack to run our project, the easiest way to get a
functioning stack is to install it using our package manager:

    $ jumpstart -Sy nodejs

To be able to run any NodeJS applications we also want to install the npm package manager. Jumpstarter provides a way of installing it by cloning the `trail` repository:

    $ git clone https://github.com/jumpstarter-io/trail.git /app/code/trail

After the cloning is done, issue this command to install npm:

    $ /app/code/trail/install-npm.sh
    
        Installing npm [v1.4.21]...  Cloning into '/app/code/npm'...
        remote: Counting objects: 31990, done.  remote: Total 31990
        (delta 0), reused 0 (delta 0) Receiving objects: 100%
        (31990/31990), 17.03 MiB | 731.00 KiB/s, done.  Resolving
        deltas: 100% (15965/15965), done.  Checking
        connectivity... done.
        
        ...
    
    $ npm -v
    
        2.0.0

To test the node installation create the file _/app/code/src/main.js_ and put the following code in it:

```javascript
    var http = require('http');
    http.createServer(function (req, res) {
      res.writeHead(200, {'Content-Type': 'text/plain'});
      res.end('Hello World\n');
    }).listen(8080, '0.0.0.0');
    console.log('Server running on port: 8080');
```

Take note of the port argument to `listen`. The port to be used inside the Jumpstarter containers is 8080. Also make sure to not bind to `127.0.0.1` as we want outside connections to be able to load the content.

Run the file with the command:

    $ node /app/code/src/main.js

The console should show the message:

    Server running on port: 8080

Navigate to your assembly's url by clicking the link on the assembly overview page. It should now show a _Hello World_ message.

### Daemonization using init.js

It is time to set up init.js to automatically start NodeJS when the container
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
        "nodejs": {
            "exec": ["/bin/env", "node", "/app/code/src/main.js"]
        }
    }

Now we can test that the NodeJS installation works by running the init
manually and visiting the listed url in the assembly page.

    $ /app/code/init

