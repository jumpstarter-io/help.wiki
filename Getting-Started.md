##Introduction
###What is Jumpstarter?
<a href="https://vimeo.com/88052095" target="blank">
<img src="https://raw.github.com/wiki/jumpstarter-io/api/images/video.jpg"
 alt="This is Jumpstarter" title="This is Jumpstarter" align="center" /></a>

Jumpstarter is a next-generation hosting platform which makes it super fast and really easy to create and launch websites. It’s based on an entirely reinvented file system technology, making the platform extremely fast, highly scalable and easy to use.

The features of Jumpstarter include:

* **1 second setups**: Websites and applications can be set up and hosted in a fraction of a second, including frameworks.
* **Cloning**: Instant cloning of entire web apps and sites, including files, database and source code.
* **Team collaboration**: Instantly invite team members and share projects with others.
* **Peak protection**: Jumpstarter automatically gives projects more server power when sites and applications experience traffic spikes, by using an innovative resource allocation system.

##Create a project

<a href="https://raw.github.com/wiki/jumpstarter-io/api/images/create-project.gif" target="blank">
<img src="https://raw.github.com/wiki/jumpstarter-io/api/images/play.jpg"
 alt="See it in action" title="See it in action" align="right" /></a>

It is really easy to create a new project, simply:

1. Press the `New Project` button
2. Select the Starter that best suits your project needs
3. Give your project a name, or use the `Random Name` function
4. Press the `Create project` button
5. You now have a new project

Can't find your favorite starter on Jumpstarter? Cast your vote here http://blog.jumpstarter.io/vote-for-starters

##Duplicate a project

<a href="https://raw.github.com/wiki/jumpstarter-io/api/images/create-project.gif" target="blank">
<img src="https://raw.github.com/wiki/jumpstarter-io/api/images/play.jpg"
 alt="See it in action" title="See it in action" align="right" /></a>

You can easily duplicate your project in Jumpstarter. This is great for templating since it will make a exact copy of your project including files, database and configurations. To duplicate a project simply:

1. Select the project you wish to duplicate
2. Press the `Duplicate` button
3. Give your project a name, or use the `Randomize` function
4. Press the `Duplicate` button in the popup
5. Your project has been duplicated

##Archive a project

<a href="https://raw.github.com/wiki/jumpstarter-io/api/images/create-project.gif" target="blank">
<img src="https://raw.github.com/wiki/jumpstarter-io/api/images/play.jpg"
 alt="See it in action" title="See it in action" align="right" /></a>

When you archive a project it is not running anymore and can't be accessed via it's url. No http requests will come through. The project files, the database and configurations will remain untouched and the project can be activated again at any time. You can still use the Duplicate feature, so we recommend that you archive a project if you only are using it as a template.

It is really easy to take a project offline, simply:

1. Select the project you wish to take offline
2. Press the green switch with the Jumpstarter icon
3. Enter *OFFLINE* in the popup
4. Press the *Take Project Offline* button
5. Your project is no longer online, but you can easily activate it again later

##Edit/Upload files to a project

Your content resides in the following folder on the server:
`/var/www`

There are several ways to edit and upload files to your project. We support the following ways:

* Framework WYSIWYG (some frameworks, like [Wordpress](http://wordpress.org) and [Drupal](http://drupal.org), have built in editors)
* sFTP (e.g. [Filezilla](https://filezilla-project.org/))
* Direct connect your favorite editor (e.g. [Coda](https://panic.com/coda/), [TextWrangler](http://www.barebones.com/products/textwrangler/), [Sublime2](http://www.sublimetext.com/2))
* Git (via terminal or client)
* SVN (via terminal or a client like [TortoiseSVN](http://tortoisesvn.net/), [Versions for Mac](http://www.versionsapp.com/))

###Framework WYSIWYG

Please refer to the official documentations of your current framework/starter and their community for insights about their editor.

###sFTP

<a href="https://raw.github.com/wiki/jumpstarter-io/api/images/create-project.gif" target="blank">
<img src="https://raw.github.com/wiki/jumpstarter-io/api/images/play.jpg"
 alt="See it in action" title="See it in action" align="right" /></a>

We recommend you to use a sFTP client called [Filezilla](https://filezilla-project.org/) (Mac OSx, Windows, Linux). Visit their homepage in order to download.

1. Jumpstarter: Select the project you wish to transfer files to
2. Jumpstarter: Visit the `Files` tab
3. Copy the sFTP details one by one and enter it to FileZilla OR press the *Copy SFTP Details* button and paste it in Filezilla.
4. FileZilla: Click `Quick Connect`
5. FileZilla: Navigate to _/var/www_
6. FileZilla: Upload or download files

You can connect using your Jumpstarter password, but we recommend you to add an SSH key to faster access your account.

###Git - Pushing and deploying to Jumpstarter

On Jumpstarter:

On your local machine:

```Batchfile
    git remote add production **SSHUSERNAME**@ssh.jumpstarter.io:/home/http/repo.git
    git push production +master:refs/heads/master
    git push --set-upstream production master
```

We are soon adding a function that will make it really easy to setup and access your project files using Git. Stay tuned!

###Clone a GitHub project

##Access your project via SSH

##Add SSH key

##Connect to a project database

<a href="https://raw.github.com/wiki/jumpstarter-io/api/images/create-project.gif" target="blank">
<img src="https://raw.github.com/wiki/jumpstarter-io/api/images/play.jpg"
 alt="See it in action" title="See it in action" align="right" /></a>

All projects include a MySQL database. Follow these steps to connect to your database:

1. Select a project
2. Visit the *Files* tab
3. Use a database admin tool of your choice to create an SSH tunnel to Jumpstarter. See two suggestions below.

###Connect via Mac

<a href="https://raw.github.com/wiki/jumpstarter-io/api/images/create-project.gif" target="blank">
<img src="https://raw.github.com/wiki/jumpstarter-io/api/images/play.jpg"
 alt="See it in action" title="See it in action" align="right" /></a>

1. Download and install [Sequel Pro](http://sequelpro.com/)
2. Click New Connection Window and set the connection method to SSH
3. Enter the MySQL hostname 127.0.0.1, port 3306 and username root
4. Enter the SSH host, user and password for your Jumpstarter project
5. Connect
 

###Connect via Windows

<a href="https://raw.github.com/wiki/jumpstarter-io/api/images/create-project.gif" target="blank">
<img src="https://raw.github.com/wiki/jumpstarter-io/api/images/play.jpg"
 alt="See it in action" title="See it in action" align="right" /></a>

1. Download and install [MySQL Workbench](http://www.mysql.com/products/workbench/)
2. Click New Connection and select the connection method Standard TCP/IP over SSH
3. Enter the SSH hostname, username and password for your Jumpstarter project
4. Enter the MySQL hostname 127.0.0.1, port 3306 and username root
5. Connect

##Custom Domains
Add custom domains. Set them up according to these instructions.
Buying a domain. Use IWantMyName.

##Configuring Email Settings

<a href="https://raw.github.com/wiki/jumpstarter-io/api/images/create-project.gif" target="blank">
<img src="https://raw.github.com/wiki/jumpstarter-io/api/images/play.jpg"
 alt="See it in action" title="See it in action" align="right" /></a>

We are not experts on sending emails, fortunately there are people who are. Mandrill, Sendgrid. Sign up and use our Email Settings Wizard.

##Collaboration: Inviting Team Members

<a href="https://raw.github.com/wiki/jumpstarter-io/api/images/create-project.gif" target="blank">
<img src="https://raw.github.com/wiki/jumpstarter-io/api/images/play.jpg"
 alt="See it in action" title="See it in action" align="right" /></a>

You can easily add new team members to your project, simply:

1. Select the project you wish to invite members to
2. Visit the *Team* tab
3. Enter the e-mail that you want to send an invite to
4. Press the *Send Email Invitation* button
5. You have now sent an invite to a team member

##NginX

##Moving existing project to Jumpstarter