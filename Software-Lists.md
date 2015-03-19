#Software lists and tracking

Jumpstarter can keep track of your app's dependencies and notify you when they've been updated. This is what we call software lists and tracking. Simply put [jsc](Jumpstarter-Console) syncs the packages you install and the git repos you clone in your [recipes](Jumpstarter-Console#recipes) to the Jumpstarter backend, which then periodically polls for changes to these resources. If a dependency has been updated you will be notified about what's happened.

Software lists can be viewed by clicking on the `INFO` button of either the app assembly or instances. The difference is that for the assembly the latest reported software list will be presented while the instances will show the software list that was current at the time when the snapshot for the instance was created.

This is how the info windows looks when viewed on a newly created assembly:
<img src="images/software_lists/assembly_empty.png" />
Since the assembly is completely new, no software or dependencies has been reported and the interface is rather uninteresting.

By doing the following we get a much more interesting interface:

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

Now we have used jsc for the first time in the assembly and we've deployed the Jumpstarter example recipe for WordPress. By analyzing the assembly info interface now we see a whole bunch of interesting information. 

<img src="images/software_lists/assembly_with_software.png"/>

The first thing we can note is that we now have a list of software displayed. Further we can note that the list is split into software labeled with `Jumpstart distro package` and others labelled with `Git`.

`Jumpstart distro package` refers to software that has been installed with the `package` command in a recipe through [jsc](Jumpstarter-Console).

The list elements marked with `Git` are resources cloned with the `gd` recipe command and as such the Jumpstarter backend will periodically poll for new releases of the repo and notify you when that happens so that you can decide if you should upgrade or not.
