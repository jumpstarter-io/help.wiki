#env.json

When an instance of the app is started the file `/app/env.json` contains a lot of valuable information that won't change without the container being restarted. It contains information about the user, the instance and the app in addition to all the values of the available settings.

The `env.json` file is created when the container is started and the contents will be defined by the following configurations:

* [Portals](https://github.com/jumpstarter-io/help/wiki/App-Portals)
* [Settings](https://github.com/jumpstarter-io/help/wiki/App-Settings)
* [Extra env](https://github.com/jumpstarter-io/help/wiki/App-Extra-Environment)

The app should honor the settings made by the user.

The `env.json` file is also available in the assembly with a more basic set of data for testing purposes where the main difference is that the assembly env does not contain any app information.

## Instance Example
    { 
      "ident": { 
        "user": { 
          "email": "jenny@example.org", 
          "name": "Jenny Doe",
          "login_url": "https://jumpstarter.io/reflected-login"
        }, 
        "container": { 
          "id": "rssfdr",
          "session_key": "baadf00d123abc1234",
          "trial": false,
          "is_assembly": false
        }, 
        "app": { 
          "id": "fddzzz",
          "extra_env": {"theme": "sometheme1"}
        }
      },
      "settings": {
        "core": {
          "auto-domain": "example.jump.st",
          "user-domains": [
            {
          	  "name": "rss.example.org",
          	  "preferred": true,
          	  "secure": false
          	}
          ],
          "internet-access": true
        },
        "app": {"panel_label": "Cookie Sources"}
      }
    }

## Assembly Example 

    {
      "ident": {
        "user": {
          "email": "jenny@example.org", 
          "name": "Jenny Doe",
          "login_url": "https://jumpstarter.io/reflected-login"
        },
        "container": { 
          "id": "rssfdr",
          "session_key": "baadf00d123abc1234",
          "trial": false,
          "is_assembly": true
        }
      },
      "settings": {
        "core": {
          "auto-domain": "example.jump.st",
          "user-domains": [],
          "internet-access": true
        }
      }
    }