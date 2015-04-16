#Developer API

The Jumpstarter Developer API is provided as a means to help developers automate their deployment processes. This is especially helpful if you have several apps that share parts of the codebase as this makes it possible to script deployment of all your apps in one go when dependencies are updated.

Currently the API exposes endpoints for controlling app assemblies.

Standard HTTP response codes are employed to indicate if the request was successful or not:

|Code| Description |
|-----|----|
| 200 - OK | Request completed successfully. |
| 401 - Unauthorized | Invalid `<account_id>` and/or `<api_key>` given or invalid authorization header sent. |
| 403 - Forbidden | Trying to use a resource that you don't have permission to. |
| 404 - Not Found | The endpoint could not be found. |

##Authentication

API authentication is done using the [HTTP Basic Auth](http://en.wikipedia.org/wiki/Basic_access_authentication) scheme and requires you to supply your account id as username and an api key as the password. The account id is displayed on the [account details page](https://jumpstarter.io/account/details) and api keys can be generated on the [api keys page](https://jumpstarter.io/account/api-keys).

Authentication credentials must be supplied with each API request and all requests must be made using HTTPS.

##Getting started

The API can be used by any HTTP client that supports [HTTP Basic Auth](http://en.wikipedia.org/wiki/Basic_access_authentication). For the purposes of this documentation we will use `curl`.

Example request to start an app assembly:

	curl https://jumpstarter.io/api/v0/assembly/wpzwml/start -u "stfnjm:6b2c1dc41f12df7b4de9f4c155ed8ae1"

In the above example we specify the endpoint `/assembly/wpzwml/start` and we use the switch `-u` to supply the credentials for performing HTTP Basic Auth. 

_Note_ that with HTTP Basic Auth `userid` and `password` are separated by a single `:`.

#API Reference

API Base URL: `https://jumpstarter.io/api/v0`.

##Assembly Endpoints

These endpoints are for controlling your app's assembly containers. 

API endpoint format: `/assembly/<assembly_id>/<action>`


_Note_:`<assembly_id>` can be found on the app's container page in the `ID` column of the first row (the one labeled `App assembly`).


###State

_Fetches the current state of an assembly_

API endpoint:

	/assembly/<assembly_id>/state

Parameters:

_none_

Response:

	{
		state: STATE_STRING
	}

Where _STATE\_STRING_ is one the following:

|Value| Assembly is: |
|-----|--------|
|_creating_| being created.|
|_starting_| booting up. |
|_running_| running normally. |
|_stopping_| about to stop. |
|_snapshotting_| stopped and in the process of having its `/app/code/` snapshotted. |
|_stopped_| not running. |


Example:

	curl https://jumpstarter.io/api/v0/assembly/wpzwml/state -u "stfnjm:6b2c1dc41f12df7b4de9f4c155ed8ae1"

	{"state":"stopped"}

---


###Start

_Starts the specified assembly_

API endpoint:

	/assembly/<assembly_id>/start
	
Parameters:

_none_
	
Response:

`null`

Example:

	curl https://jumpstarter.io/api/v0/assembly/wpzwml/start -u "stfnjm:6b2c1dc41f12df7b4de9f4c155ed8ae1"

---

###Stop

_Stops the specified assembly_

API endpoint:

	/assembly/<assembly_id>/stop
	
Parameters:

_none_
	
Response:

`null`

Example:

	curl https://jumpstarter.io/api/v0/assembly/wpzwml/stop -u "stfnjm:6b2c1dc41f12df7b4de9f4c155ed8ae1"

---

###Snapshot

_Creates a new snapshot of the specified assembly_

API endpoint:

	/assembly/<assembly_id>/snapshot
	
Parameters:

_none_
	
Response:

`null`

Example:

	curl https://jumpstarter.io/api/v0/assembly/wpzwml/snapshot -u "stfnjm:6b2c1dc41f12df7b4de9f4c155ed8ae1"

---

###Scripted interaction

This example script shows how to deploy your recipes on an assembly thats currently stopped. It will also, once `jsc` has deployed, create a new assembly snapshot that can be tested from the development panel before using it on live instances.

```bash
#!/bin/bash

SN=`basename $0`
EXP_N_ARGS=4

if [ $# -ne $EXP_N_ARGS ] ; then
    echo
    echo "Invalid parameters!"
    echo
    echo "Usage:"
    echo "./$SN <user_id> <api_key> <assembly_id> <recipe_path>"
    echo ""
    echo "Example:"
    echo "./$SN asd123 6b2c1dc41f12df7b4de9f4c155ed8ae1 wpzwml /home/user/my-recipe/"
    echo
    exit 1
fi

ACCOUNT_ID=$1
API_KEY=$2
ASM_ID=$3
DEPLOY_SRC=$4
API_HOST=https://jumpstarter.io
API_PATH=/api/v0/assembly

# uses first argument as assembly <action>
function asm_action {
    curl $API_HOST$API_PATH/$ASM_ID/$1 -u $ACCOUNT_ID:$API_KEY
}

asm_action "start"
jsc -c "clean; clean --state; deploy $DEPLOY_SRC" $ASM_ID
asm_action "snapshot"
asm_action "stop"
```

