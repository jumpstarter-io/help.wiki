# App Portals

Jumpstarter portals makes life easier for your user as they can immediately travel to the right place in your application with a single click. This allows you to have a generic index page for visitors that is not cluttered with instructions for the app owner.

A portal can also be authenticated. This causes a secure token to be posted to the page which should be validated by your application. This allows the user to login with a single click and you to build simple apps that doesn't need a user/password and registration system. You can also integrate with [reflected login](#reflected-login) to allow users to authenticate from the app itself with a single click.

### Portal Object
The portal object is defined like this:

    {
        "label": string(1-64), 
        "path": string(1-64), 
        "auth": bool
    }
    
Portals are defined in a file called `portals.json` which should be placed in `/app/code/` of your assembly. When snapshotting your assembly this file will be read and the portals can be used in the developer panel. The `portals.json` should contain a list of portal objects, e.g: 

	[
		{
			"label": "Home",
			"path": "/",
			"auth": false
		},
		{
			"label": "Admin",
			"path": "/token-auth",
			"auth": true	
		}
	]	 

The above example defines two portals where the first points to the site root of the app and the second will use the portal auth mechanism to validate the user.
    
### Portal Auth Mechanism
When auth is not turned on the portal will simply make a GET-request to the path. When it is on it will be a form POST-request instead which contains the hexencoded authentication cookie in a field named `jumpstarter-auth-token`. The app must verify that the cookie is indeed from Jumpstarter by using the verification algorithm. A reference implementation can be found [here](https://github.com/jumpstarter-io/help/wiki/Testing-Portal-Auth-Implementations#reference-implementation-in-php).

The algorithm is very simple and trustworthy. On the jumpstarter side we prepare the following values:

* x* = randomly generated session id for instance 
* y = randomly generated salt for cookie 
* e = big endian encoded 64b unix epoch expire time in seconds 
* z = hmac: sha256(e || y || x)

_*The session id, x, is a shared secret that is readable in [/app/env.json](https://github.com/jumpstarter-io/help/wiki/env.json) at `ident.container.session_key`_

This produces a cookie comprised of the concatenation of e, y and h. By recalculating z and comparing the values it can be verified that the useragent is trusted by someone who knows the secret x.

### Reflected login
Reflected login is a mechanism that allows you as a developer to add a link on the authentication page of your app which when clicked will authenticate the user via Jumpstarter and then use the portal auth mechanism to verify the user in the app.

To enable reflected login; just add a link on the login page of your app that points to the value specified in _/app/env.json_ at `ident.user.login_url` and you're all set.

The reflected portal login will only work on pages with SSL enabled.

### Reflected login from other pages

Sometimes it can be desirable to add a reflected login link on another page than the actual "login" page that handles and validates the auth token cookie. For example, having a one-click login button on the start page of your app. Jumpstarter supports this by allow you to add a custom `?ref=` field to the reflected login URL.

The ref field should have the following format: `?ref=https://$HOST$PATH` where `$HOST` is the request host and `$PATH` is the path where the auth token cookie should be posted, for example `/login.php`. Jumpstarter will then redirect the browser to that page instead of back to the same page the user clicked the link from.

Fun fact: The ref field simply overrides the `Referer:` header sent by the browser in the Jumpstarter reflected login system.
