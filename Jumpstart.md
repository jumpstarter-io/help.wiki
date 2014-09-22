#Jumpstart

Jumpstart is the package manager for the Jumpstarter platform. This command enables you as a developer to install our pre-packaged binaries as needed.

##First steps
To start using jumpstart we must first initialize the local package repository database by running the following command:

	$ jumpstart -Sy

##Searching for packages

	$ jumpstart -Ss <search_term>

For instance if we want to search for the term server:

	$ jumpstart -Ss server

produces the following result:

	app@js-testzz /a/s/home> jumpstart -Ss server
	jumpstarter-distro/nginx 1.4.6.1ubuntu3-9
    	web/proxy server
	jumpstarter-distro/php5 5.5.9.1ubuntu4.4-5
    	server-side, HTML-embedded scripting language

##Installing packages

When we've selected what we want to install we issue:

	$ jumpstart -S <package_name>

So if we want to install nginx:

	$ jumpstart -S nginx

produces the following result:

	app@js-testzz /a/s/home> jumpstart -S nginx
	resolving dependencies...
	looking for inter-conflicts...

	Packages (1): nginx-1.4.6.1ubuntu3-9

	Total Download Size:    4.90 MiB
	Total Installed Size:   15.19 MiB

	:: Proceed with installation? [Y/n] Y
	:: Retrieving packages ...
	 nginx-1.4.6.1ubuntu3-9-x86_64           4.9 MiB  10.7M/s 00:00 [#######################################################] 100%
	(1/1) checking keys in keyring                                  [#######################################################] 100%
	(1/1) checking package integrity                                [#######################################################] 100%
	(1/1) loading package files                                     [#######################################################] 100%
	(1/1) checking for file conflicts                               [#######################################################] 100%
	(1/1) checking available disk space                             [#######################################################] 100%
	(1/1) installing nginx                                          [#######################################################] 100%


##Updating packages

When packages get updated or security patches get applied it's always a good idea to keep your apps updated with the latest version. To update a package we issue the command:

    $ jumpstart -Sy <package_name>

To update all installed packages the following command is used:

	$ jumpstart -Syu

If you have edited any package's configuration files and there is a new one in the update, the new version will be saved with the extension _.pacnew_

##Removing packages

Removing packages is as easy as installing them:

	$ jumpstart -R <package_name>

_Be warned that all files associated with the package will be removed. If you have edited any config files and you want to keep the changes you need to back them up before running this command!_

##Further reading

For more advanced uses we refer to the ArchLinux pacman guide [here](https://wiki.archlinux.org/index.php/pacman).
