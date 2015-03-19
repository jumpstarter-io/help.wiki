#Software lists and tracking

Jumpstarter can keep track of your app's dependencies and notify you when they've been updated. This is what we call software lists and tracking. Simply put [jsc](Jumpstarter-Console) syncs the packages you install and the git repos you clone in your [recipes](Jumpstarter-Console#recipes) to the Jumpstarter backend, which then periodically polls for changes to these resources. If a dependency has been updated you will be notified about what's happened.

Software lists can be viewed by clicking on the `INFO` button of either the app assembly or instances. The difference is that for the assembly the latest deployed software list will be presented while the instances will show the software list that was deployed at the time when the snapshot was created.

This is how the info windows looks when viewed on a newly created assembly:
<img src="images/software_lists/assembly_empty.png" />
Since the assembly is completely new, no software or dependencies has been reported and the info pane is quite empty.

Let's deploy a recipe that uses the software list integrations:

```
	$ jsc tstntn
	Checking for updates of jsc
	You're running the latest version of jsc
	Assembly is not initialized, would you like to do it now?
	(y/N)? y
	Jsc v3.0 attached to assembly [tstntn] by [Stefn Jman stefan@jumpstarter.io]
	/app/code: 282.0MiB used of 4.8GiB (5.7% used)
	    deployed recipe: <broken/unknown>
	        at <never>
	    total backups: 0
	/app/state: 8.5MiB used of 92.8MiB (9.2% used)
	Welcome to jsc!
	tstntn> deploy https://github.com/jumpstarter-io/recipe-sample-wordpress.git
	
	...
	
	tstntn> exit
	
```

Deployment is done and if we take a look at the info pane again we see that it now shows a list of software that was installed during the recipe deploy. 

<img src="images/software_lists/assembly_with_software.png"/>

The list is split into two sections where the first shows the software that was installed using the `package` command while the second shows all repos that was cloned using the `gd` command. 

Using this information the Jumpstarter backend will now poll the git repos you have used and as soon as we detect any new releases we will contact you with this information so that you can decide if you need to upgrade or not.


