#Settings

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
        "type": "str"|"bool"|"select"|"cat"|"bool-cat"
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
