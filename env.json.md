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
        "trial":       bool
        "is_assembly": bool
    }

#### app
    {
        "id":         string(8-64)         
        "name":       string(0-64)      
        "plan_name":  string(0-64)
        "icon_url":   string(0-256)   #Link to your app icon.
    }

### settings
    {
        "core": object
    }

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
          "name": "App name",
          "plan_name": "TRIAL",
          "icon_url": "https://jumpstarter.io/wblob/9ddb103d7480eb8d658fc5167bfb5856"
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
        }
      }
    }

