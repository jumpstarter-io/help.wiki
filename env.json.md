#env.json 

When an instance of the app is started the file `/app/env.json` contains a lot of valuable information that won't change without the container being restarted. It contains information about the user, the instance and the app in addition to all the values of the available settings.



### ident
    {
        "user":      object
        "container": object 
        "app":       object
    }

#### ident.user
    {
        "email":     string(1-256)
        "name":      string(0-256) 
        "login_url": string(0-256)  # Used in reflected login.
    }

#### ident.container
    {
        "id":          string(8-64) # Immutable 
        "session_key": string(64)   # Shared secret for authentication in portals
        "trail":       bool
        "is_assembly": bool
    }
See [portals](https://github.com/jumpstarter-io/help/wiki/App-Portals).

#### app
    {
        "id":         string(8-64)         
        "label":      string(0-64)      
        "tagline      string(0-64)      
        "market_url": string(0-64) 
        "price_usd":  number        
        "plan_env":   object        
        "extra_env":  object        
        "ext_app":    object
        "icon_url":   string(0-256)   #Link to your applications icon.
    }
This is mostly a summary of all the data that describes the application.
The [extra-env has its own page](https://github.com/jumpstarter-io/help/wiki/App-Extra-Environment).

### settings
    {
        "core": object
        "app":  object  
    }
See [settings](https://github.com/jumpstarter-io/help/wiki/App-Settings) for the app object.

#### settings.core
    {
        "auto-domain":     string(0-256)
        "user-domains":    [object]
        "internet-access": bool
    }

#### settings.core.user-domains[]
    {
        "name":      string(0-256)
        "preferred": bool          # True for the default domain.
        "secure":    bool          # Shall TLS be used.
    }

## Example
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
          "label": "Label",
          "tagline": "",
          "market_url": null,
          "price_usd": 0,
          "plan_env": null,
          "extra_env": {"theme": "sometheme1"},
          "ext_app": "",
          "icon_url": "https://jumpstarter.io:23511/wblob/9ddb103d7480eb8d658fc5167bfb5856"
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

