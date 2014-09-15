#env.json
When an instance of the app is started the file /app/env.json contains a lot of valueble information that wont change without the instance being restarted. It contains information about the user, the instance and the app. In addition to all the values of the available settings.

## Identity ("ident")

## Setting values ("settings")


The app has to honor the settings made in assembly and app.

## Example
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
          "auto-domain": "rss.onjumpstarter.io",
          "user-domains": ["rss.example.org"],
          "internet-access": true
        },
        "assembly": {"feedtitle": "Cookie Recepies"},
        "app": {"panellabel": "Cookie Sources"}
      }
    }

