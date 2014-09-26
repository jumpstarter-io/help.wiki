#env.json

When an instance of the app is started the file `/app/env.json` contains a lot of valuable information that wont change without the instance being restarted. It contains information about the user, the instance and the app. In addition to all the values of the available settings.

The app should honor the settings made by the user.

The `env.json` file is also available in the assembly with a more basic set of data for testing purposes.

## Instance Example
    { 
      "ident": { 
        "user": { 
          "email": "jenny@example.org", 
          "name": "Jenny Doe" 
        }, 
        "instance": { 
          "id": "rssfdr",
          "sess": "baadf00d123abc1234",
          "trial": false
        }, 
        "app": { 
          "id": "fddzzz"
        } 
      },
      "settings": {
        "core": {
          "auto-domain": "example.jump.st",
          "user-domains": ["rss.example.org"],
          "internet-access": true
        },
        "assembly": {"feedtitle": "Cookie Recepies"},
        "app": {"panellabel": "Cookie Sources"}
      }
    }

## Assembly Example 

    {
      "ident": {
        "user": {
          "email": "jenny@example.org", 
          "name": "Jenny Doe" 
        },
        "assembly": {
          "id": "rssfdr"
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