As a step in welcoming NodeJS developers to the Jumpstarter platform we felt that we needed to address a common question: "How to build a NodeJS application on Jumpstarter?". We went ahead and implemented a very basic TODO application that integrates with the Jumpstarter platform. 

This walkthrough will not cover every aspect of the code but will cover the most important areas. Full source code can be found on [github](https://github.com/jumpstarter-io/node-js-example-app).

####App requirements

The app should be able to: 

* Create/complete todos
* Create/complete todo subtasks
* Utilize Jumpstarter [portals](https://github.com/jumpstarter-io/help/wiki/App-Portals)/[reflected login](https://github.com/jumpstarter-io/help/wiki/App-Portals#reflected-login)
* Use sessions
* Use persistent storage of user todos

####Further considerations

* Web Application
* ORM for database
* Templating

Since we want to build a web application we need a web framework that can handle all low level stuff we don't want to care about. We chose [Express](http://expressjs.com) because it does everything we need it to do and it's relatively simple to work with.

To avoid having to write our own sql queries we require an ORM. We settled for [Sequelize](http://sequelizejs.com). By using an ORM we get to define a set of models in javascript that corresponds to the database tables. We can also setup relationships between the models, e.g. Task can have many SubTask and SubTask belongs to Task etc.

For templating we settled on [Swig](http://paularmstrong.github.io/swig/), a relatively minimal and simple templating that does everything we need.

###Building the app

To build the app we start with creating a new assembly and then following the steps outlined in the [NodeJS](https://github.com/jumpstarter-io/help/wiki/Getting-Started:-NodeJS) getting started guide up until and including installing npm.

####Bootstrapping

First we need to bootstrap the express environment:

``` bash
$ mkdir /app/code/todo-app && cd /app/code/todo-app
$ npm install express express-generator
$ node_modules/.bin/express . -f
$ npm install
```
This gives us a bootstrapped express with a simple default page. However we're not able to access it yet since the default listening port is wrong. 

In `bin/www`, change:

``` javascript
app.set('port', process.env.PORT || 3000);
```

to: 

``` javascript
app.set('port', process.env.PORT || 8080);
```

By issuing:

``` bash
$ ./bin/www
```

the server should be up and running and when visited you should be greeted with the default express page.

####Data modeling

Time for setting up the ORM layer using Sequelize:

``` bash
$ npm install --save sequelize@2.0.0-rc1 sequelize-cli sqlite3
$ node_modules/.bin/sequelize init
```

This creates the folders `config`, `migrations` and `models`.

First up we want to change the file `config/config.json` so that we can use it with sqlite:

```javascript
{
    "production": {
        "storage": "/app/state/todo/db.sqlite",
        "dialect": "sqlite",
        "logging": false
    }
}
```

In this config it's possible to define different environments for `development`, `test` and `production`. However we're only interested in defining `production`.

Next up we want to define our models. The models we need are `Session`, `Task` and `SubTask`. Each model is put in its own js file in the `models` directory.

Session (`models/session.js`):

The session model has three attributes which are `sid` (the session id, STRING), `eTime` (session expiry time, INTEGER, unix timestamp) and `sess` (session data, TEXT, stringified JSON).

``` javascript
module.exports = function (sequelize, DataTypes) {
    var Session = sequelize.define("Session", {
        sid: DataTypes.STRING,
        eTime: DataTypes.INTEGER,
        sess: DataTypes.TEXT
    });
    return Session;
};
```

Task (`models/task.js`): 

The task model has tree attributes which are `title` (task name, STRING), `content` (the optional description, TEXT), `done` (if the task is finished, BOOLEAN). In this model we also define that the `Task` model is associated to the `SubTask` model and that it's a 1:n relationship. 

``` javascript
module.exports = function (sequelize, DataTypes) {
    var Task = sequelize.define("Task", {
        title: DataTypes.STRING,
        content: DataTypes.TEXT,
        done: DataTypes.BOOLEAN
    }, {
        classMethods: {
            associate: function (models) {
                Task.hasMany(models.SubTask);
            }
        }
    });
    return Task;
};
```

SubTask (`models/subtask.js`):

The subtask has two attributes which are `title` (subtask name, STRING) and `done` (if the subtask is finished, BOOLEAN). We also define that each `SubTask` belongs to one `Task`.

``` javascript
module.exports = function (sequelize, DataTypes) {
    var SubTask = sequelize.define("SubTask", {
        title: DataTypes.STRING,
        done: DataTypes.BOOLEAN
    }, {
        classMethods: {
            associate: function (models) {
                SubTask.belongsTo(models.Task);
            }
        }
    });
    return SubTask;
};
```

The `models` directory also contains a `index.js` file which is responsible for indexing all user defined models and setting up the ORM layer. In this file it's also defined what configuration from `config/config.json` we want to use. When developing the app we don't want to use the Jumpstarter defined paths, but instead store the database in the project directory. Therefore we change the line

``` javascript
var env = process.env.NODE_ENV || "development";
```

to

``` javascript
var env = process.env.NODE_ENV || "production";
```

After the line parsing the config we add this:

``` javascript
if (env === "development") {
    config = {
        storage: path.join(__dirname, "..", "dev_db.sqlite"),
        dialect: "sqlite",
        logging: true
    };
}
```

which will make the app place a file called `dev_db.sqlite` in the project directory.

####Setting up session management

We previously defined the session model to be used with Sequelize, but now we face the problem that we need to get Express working with Sequelize. For this we need a connector for Sequelize and Express. We built our [own](https://github.com/jumpstarter-io/node-js-example-app/blob/master/connect-sequelize.js) connector that only implements the bare minimum for Express sessions. After the project was finished we found out that there already is a project dedicated to building a Sequelize/Express connector which can be found [here](https://github.com/mweibel/connect-session-sequelize).

We can now move on to the `app.js` file where we define how Express should use the connector.

First of all we add the required imports

```javascript
var session = require("express-session");
var SequelizeStore = require("./connect-sequelize")(session);
// use uuid for generating session IDs
var uuid = require("uuid");
```

Then we define a function that generates the `cookie secret` that will be used to protect the browser cookie:

``` javascript
var getCookieSecret = function() {
    var pathPrefix = (isDevMode)? __dirname: "/app/state/todo/",
        filePath = path.join(pathPrefix, "cookieSecret");
    /// we only want to generate this secret once. otherwise
    /// previously created and still valid sessions will not
    /// be found.
    if (fs.existsSync(filePath)) {
        var rawData = fs.readFileSync(filePath).toString();
        return rawData.replace(/\n/g, "");
    } else {
        var sha = crypto.createHash("sha256");
        for (var i = 0; i < 10; i++) {
            sha.update(uuid.v4());
        }
        var secret = sha.digest("hex");
        fs.writeFileSync(filePath, secret);
        return secret;
    }
};
```

Then we tell Express to use the Sequelize session store:

``` javascript
app.use(session({
    store: new SequelizeStore(),
    secret: getCookieSecret(),
    genid: function (req) {
        return uuid.v4();
    },
    saveUninitialized: true,
    resave: true
}));
```

####Defining app paths

Our app will only have two views. `/` which will display the todo app and `/login`. The interesting path here is `/login` since we don't want to, and don't need to, build our own login system.

The `/login` path will listen to both `GET` and `POST`. The `GET` call will only render a login page while the `POST` call will try to validate the user using Jumpstarter integration.

To start integrating with Jumpstarter we'll need to install the npm module:

``` bash
$ npm install jumpstarterapi
```

then in our `app.js` we need to include the module:

``` javascript
var jsApi = require("jumpstarterapi");
```

The Jumpstarter node module makes life as a NodeJS dev a bit easier. Firstly it gives you easy access to all the information residing in `/app/env.json` and also it makes it possible to validate user sessions via a simple `POST`.

When the user navigates to `/login` we only want to display a login window with a link pointing to the jumpstarter reflected login path. This path is defined in `/app/env.json` at `ident.user.login_url` and by using the jumpstarterapi module we can get it with:

``` javascript
var loginURL = jsApi.env.user().login_url;
```

which will give the value `https://jumpstarter.io/reflected-login`.

When data is posted to `/login` we want to try to authenticate the user. To do this we'll be using the function `jsApi.validateSession` which takes one argument: the token generated by the Jumpstarter API for the given user and instance.

The following is an example of how to validate the user in Express:

``` javascript
app.post("/login", function(req, res) {
    if ("jumpstarter-auth-token" in req.body) {
        var token = req.body["jumpstarter-auth-token"];
        try {
            if (jsApi.validateSession(token)) {
                // if we got here it means that the token posted
                // to the route was indeed from the Jumpstarter
                // API and that the user is authenticated.
                req.session.logged_in = true;
                return res.redirect("/");
            }
        } catch (e) {
            // if we end up here it could mean that invalid data was
            // sent to the endpoint.
        }
    }
});
```

####Defining "api" paths

What's left now is to define the paths used for creating, updating, marking tasks/subtasks done and rendering site partials.

The following example shows the implementation of creating a new TODO item:

``` javascript
app.post("/task/new", loginCheck(responseStatus(404), function (req, res) {
    var title = req.body.title;
    if (title) {
        // create a new database row of type Task
        models.Task.create({
            title: title,
            content: "",
            done: false
        }).then(function (task) {
            // respond to the callee with the id of the newly
            // created Task
            res.status(200).send({tid: task.id});
        }, function (err) {
            res.status(500).send();
        });
    } else {
        res.status(404).send();
    }
}));
```

Additional routes are needed for setting the description and completing the task. The routes for subtasks are basically the same except for changing the description, which is not supported. However these paths are not that interesting as they pretty much look like the one above. What is interesting though is how we display new content in the app. For this we implemented a route for rendering of a given task.

``` javascript
app.post("/task/render", loginCheck(responseStatus(404), function(req, res) {
    var tid = req.body.tid;
    if (tid !== undefined) {
        models.Task.find({
            where: {id: tid},
            include: [models.SubTask]
        }).then(function(doa) {
            if (doa) {
                var task = doa.values;
                task.hasSubTasks = task.SubTasks.length > 0;
                task.hasContent = task.content.length > 0;
                res.render("todoItem", {todo: task});
            } else {
                res.status(404).send();
            }
        }, function(err) {
            res.status(500).send();
        });
    } else {
        res.status(404).send();
    }
}));
```

This makes it convenient to demand a render for a certain task given a certain id and only insert the returned data at the appropriate place in the DOM. 

That pretty much concludes our walkthrough of building NodeJS apps on Jumpstarter. 

####Further reading

Full source code with installation instructions can be found [here](https://github.com/jumpstarter-io/node-js-example-app).

The jumpstarterapi node module can be found on [npm](https://www.npmjs.org/package/jumpstarterapi) and on [github](https://github.com/jumpstarter-io/js-api-js).

The Jumpstarter developer [wiki](https://github.com/jumpstarter-io/help/wiki)