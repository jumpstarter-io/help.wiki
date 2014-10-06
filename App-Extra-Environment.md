#Extra App Environment

The extra app environment can be used to specify settings specific to this app. For instance if you develop several themes based around the same codebase it's convenient to set what theme the current app should use in the extra_env.

Anything that's valid JSON can be specified in the app env. The extra app environment can be reached in _/app/env.json_ at `ident.app.extra_env`.

##Example env.json with extra_env




	{
    	"ident": {
    		...
        	"app": {
            	"id": "mappzz",
            	"label": "My app",
            	...
            	"extra_env": {
                	"theme": "sometheme1"
            	}
        	}
    	}
    	...
	}