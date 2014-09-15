# config.json
This is a file written by the developer, it resides in the assembly at /app/code/config.json. 
It let's the developer define how the user can configure and interact with her instance from the Jumpstarter app details page through the concepts [portals](#portals) and [settings](#settings).

The contents of this file is strict as it is automatically parsed, it must be a JSON-document containing a object encoded in UTF-8. There must be a member named "portals" that is an array of [portal objects](#portal-object) with at least one element. Further there has to be a member named "settings", it has to contain a member named "assembly" that must be an array of [setting objects](#setting-object). And one object named "apps" with members mapping app_ids to arrays of [setting objects](#setting-object). This lets the developer create settings that are shown for all apps derivate from the assembly and create specific settings for each of the apps.

In order to test the behaviour of your apps you must snapshot your assembly and that procedure 
will be aborted if it doesn't fulfill all the requirements.


# Minimal example 
Just the required structure and one portal.

    {
      "portals": [
        {"label": "Home", "path": "/"}
      ],
      "settings": {
        "assembly": [],
        "apps" : {}
      }
    }

## Example with settings
One more portal that has authentication and settings both in one app and in the whole assembly.
    
    {
      "portals": [
        {"label": "Home", "path": "/"},
        {"label": "Admin", "path": "/admin/", "auth": true}
      ],
      "settings": {
        "assembly": [{"id": "feedtitle", "type":"str", "label": "Feed Title"}],
        "apps" : {"fddzzz": [{"id": "panellabel", "type":"str", "label": "Panel Label"}]}
      }
    }
    
##Portals
The portal feature allows developers to specify urls which users can click to get into important parts of the application. An application must have 1 to 5 portals. A portal can be used for private parts of an application such as an admin page when using the authentication feature which will supply a cookie with the request that the application can verify with the [Portal Auth Mechanism](#portal-auth-mechanism). 

###Portal Object
The portal object contains two mandatory members "label" and "path" and the volountary "auth". The label is the presentation string, and the path must be a valid path within the app. 

    {
        "label": string(1-64), 
        "path": string(1-64), 
        "auth": bool
    }
    
###Portal Auth Mechanism
When auth is not turned on the portal will simply make a GET-request to the path. When it is on it will be a POST-request instead where the body is the hexencoded authentication cookie. The app must verify that the cookie is indeed from Jumpstarter using the verification algorithm. Reference implementations exist in trail repository. 

The algorithm is very simple and trustworthy. On the jumpstarter side we prepare the following values:
* x = randomly generated session id for instance 
* y = randomly generated salt for cookie 
* e = big endian encoded 64b unix epoch expire time in seconds 
* h = hmac: sha256(e || y || x)

The session id, x, is a shared secret that is readable in [env.json](#env.json) and by sending the cookie which is the concatenation of e, y and h. By recalculating h and comparing the values it can be verified that the useragent is trusted by someone who knows the secret x.

##Settings
A setting is a value that the user can set. There are a few always available, called core settings, like subdomain, external domains and internet reachability.
You can add your own assembly and app specific settings to get a more convergent UX or reduce the amount of development needed when you are building from scratch

Supporting app defined settings is a huge benefit for the developers as they could avoid spending time creating an admin interface so the user can change the most rudimentary properties like “Blog Name” or “Enable CoolPlugin4”. An existing app admin panel could also be removed or simplified as the app is adapted to the Jumpstarter market. 

The user can also enjoy changing these properties in an interface the user is familiar with as it’s consistent over all her apps. 


IMPORTANT! Once a setting is approved in the review/release system it can only be extended, not changed. This means that forto multiple choice settings you can add new options but not change old ones. Simple settings such as string or boolean inputs can't be changed at all.



### Settings Data Types
Settings are defined using a small but powerful set of types that have consistent presentation in the apps panel. All types share a common base structure, depending on type additional fields may be required.

    {
        "id": string(1-64),
        "label": string(1-64), 
        "type": "str"|"bool"|"opt"|"select"|"cat"|"bool-cat"
    }

#### Boolean ("bool")
A simple value, no additional fields, default is false.

    
#### Free Text Field ("str")
A simple value, no additional fields, default is empty string.

#### Select ("select")
Classic multiple choice.

Requires the extra value "opts" which are ordered options of the format:
    
    {
        "id": string(1-64),
        "val": string(1-64)
    }
    
The value is the the id of the chosen option, default is the first option.

#### Nested Categories ("cat")
Groups settings.

Requires the extra value "nest" which is an array of additional settings. The value will be an object that maps ids to values. There can not be more than 4 levels of settings.

#### Boolean Nested Categories
Adds subsettings to a boolean.

Just like "cat" but can have the value null to indicate that this group was not set.
Default is null.
