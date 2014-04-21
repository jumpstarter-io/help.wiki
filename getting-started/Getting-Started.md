<a name="top"/>
Welcome to the ultimate guide to get started with Jumpstarter. We constantly strive to keep this documentation up to date and easy to understand. If you have any question, additions or complaints don't hesitate to [[Contact Us]].

<a name="introduction"/>
##Introduction
###What is Jumpstarter?
<a href="https://vimeo.com/88052095" target="blank">
<img src="https://raw.github.com/wiki/jumpstarter-io/help/images/video.jpg"
 alt="This is Jumpstarter" title="This is Jumpstarter" align="center" /></a>

Jumpstarter is a next-generation hosting platform which makes it super fast and really easy to create and launch websites. It’s based on an entirely reinvented file system technology, making the platform extremely fast, highly scalable and easy to use.

The features of Jumpstarter include:

* **1 second setups**: Websites and applications can be set up and hosted in a fraction of a second, including frameworks.
* **Cloning**: Instant cloning of entire web apps and sites, including files, database and source code.
* **Team collaboration**: Instantly invite team members and share projects with others.
* **Peak protection**: Jumpstarter automatically gives projects more server power when sites and applications experience traffic spikes, by using an innovative resource allocation system.

<a name="create"/>
##Create a project

<a href="https://raw.github.com/wiki/jumpstarter-io/help/images/create.gif" target="blank">
<img src="https://raw.github.com/wiki/jumpstarter-io/help/images/play.jpg"
 alt="See it in action" title="See it in action" align="right" /></a>

It is really easy to create a new project, simply:

1. Press the `New Project` button
2. Select the Starter that best suits your project needs
3. Give your project a name, or use the `Random Name` function
4. Press the `Create project` button
5. You now have a new project

Can't find your favorite starter on Jumpstarter? Cast your vote here http://blog.jumpstarter.io/vote-for-starters

[Back to top](#top)

<a name="duplicate"/>
##Duplicate a project

<a href="https://raw.github.com/wiki/jumpstarter-io/help/images/duplicate.gif" target="blank">
<img src="https://raw.github.com/wiki/jumpstarter-io/help/images/play.jpg"
 alt="See it in action" title="See it in action" align="right" /></a>

You can easily duplicate your project in Jumpstarter. This is great for templating since it will make a exact copy of your project including files, database and configurations. To duplicate a project simply:

1. Select the project you wish to duplicate
2. Press the `Duplicate` button
3. Give your project a name, or use the `Randomize` function
4. Press the `Duplicate` button in the popup
5. Your project has been duplicated

[Back to top](#top)

<a name="archive"/>
##Archive a project

<a href="https://raw.github.com/wiki/jumpstarter-io/help/images/archive.gif" target="blank">
<img src="https://raw.github.com/wiki/jumpstarter-io/help/images/play.jpg"
 alt="See it in action" title="See it in action" align="right" /></a>

When you archive a project it is not running anymore and can't be accessed via it's url. No http requests will come through. The project files, the database and configurations will remain untouched and the project can be activated again at any time. You can still use the Duplicate feature, so we recommend that you archive a project if you only are using it as a template.

It is really easy to take a project offline, simply:

1. Select the project you wish to take offline
2. Press the green switch with the Jumpstarter icon
3. Enter *OFFLINE* in the popup
4. Press the *Take Project Offline* button
5. Your project is no longer online, but you can easily activate it again later

[Back to top](#top)

<a name="edit"/>
##Edit/Upload files to a project

Your content resides in the following folder on the server:
`/var/www`

There are several ways to edit and upload files to your project. We support the following ways:

* Framework WYSIWYG (some frameworks, like [Wordpress](http://wordpress.org) and [Drupal](http://drupal.org), have built in editors)
* sFTP (e.g. [Filezilla](https://filezilla-project.org/))
* Direct connect your favorite editor (e.g. [Coda](https://panic.com/coda/), [TextWrangler](http://www.barebones.com/products/textwrangler/), [Sublime2](http://www.sublimetext.com/2))
* Git (via terminal or client)
* SVN (via terminal or a client like [TortoiseSVN](http://tortoisesvn.net/), [Versions for Mac](http://www.versionsapp.com/))

[Back to top](#top)

<a name="wysiwyg"/>
###Framework WYSIWYG

Please refer to the official documentations of your current framework/starter and their community for insights about their editor.

<a name="sftp"/>
###sFTP

<a href="https://raw.github.com/wiki/jumpstarter-io/help/images/sftp.gif" target="blank">
<img src="https://raw.github.com/wiki/jumpstarter-io/help/images/play.jpg"
 alt="See it in action" title="See it in action" align="right" /></a>

We recommend you to use a sFTP client called [Filezilla](https://filezilla-project.org/) (Mac OSx, Windows, Linux). Visit their homepage in order to download.

1. Jumpstarter: Select the project you wish to transfer files to
2. Jumpstarter: Visit the `Files` tab
3. Copy the sFTP details one by one and enter it to FileZilla OR press the *Copy SFTP Details* button and paste it in Filezilla.
4. FileZilla: Click `Quick Connect`
5. FileZilla: Navigate to _/var/www_
6. FileZilla: Upload or download files

You can connect using your Jumpstarter password, but we recommend you to add an SSH key to faster access your account. GitHub has a [guide for generating SSH keys](https://help.github.com/articles/generating-ssh-keys). 

[Back to top](#top)

<a name="git"/>
###Git - Pushing and deploying to Jumpstarter via terminal

<img src="https://raw.github.com/wiki/jumpstarter-io/help/images/gitpushdeploy.png"
 alt="This is Jumpstarter" title="This is Jumpstarter" align="center" />

You can use git to push and deploy to Jumpstarter from a local repo.

####On Jumpstarter:

1. Navigate to your project
2. Click the `Git` tab
3. Initialize a bare repo by clicking the `Init Git repo` button

####On your local machine:

**Setup**

**A)** If you don't have a local git repo for your project:

1. Create a new local folder on your machine
2. Open a terminal and navigate to your new folder
3. Type `git init`
4. Add a reference to Jumpstarter with the following command. Replace the SSHUSERNAME with the SSH username from your project. Note that this is different from the username prefix on your account page as it consists of your prefix and project id. (E.g prefix: 'myaccount', project id: 'testproject' = SSHUSERNAME: myaccount-testproject)
`git remote add production SSHUSERNAME@ssh.jumpstarter.io:/var/www-git/repo.git`
5. Add files to your folder
6. Commit your files. E.g: `git commit -am  "<commit message>"`
7. Make your first push. `git push production +master:refs/heads/master`

**B)** If you already have a local git repo for your project:

1. Open a terminal and navigate to project folder
2. Add a reference to Jumpstarter with the following command. Replace the SSHUSERNAME with the SSH username from your project. Note that this is different from the username prefix on your account page as it consists of your prefix and project id. (E.g prefix: 'myaccount', project id: 'testproject', SSHUSERNAME: myaccount-testproject)
`git remote add production SSHUSERNAME@ssh.jumpstarter.io:/var/www-git/repo.git`
3. Make your first push. `git push production +master:refs/heads/master`

**Pushing to Jumpstarter**

For your convenience you can also use the following command to be able to push directly to Jumpstarter for every `git push` here on.

```shell
git push --set-upstream production master
``` 
[Back to top](#top)

<a name="github"/>
###Clone a GitHub project

####Public GitHub repository

1. Copy the clone link from GitHub for the repository you want to clone.
2. Connect via SSH to your Jumpstarter project and navigate to /var/www: `cd /var/www`
2. Clone the project with the following command: `git clone INSERT-CLONE-LINK-HERE`


####Private GitHub repository

**Step 1. Check if your project already has a SSH key**

1. Connect to your project via SSH.
2. Type the following command `cd ~/.ssh && ls -la`
3. Check the list for `id_rsa.pub` or `id_dsa.pub`

If you can't find the files proceed to Step 2, otherwise skip to Step 3.

**Step 2. Generating a new SSH key**

1. Connect to your project via SSH (skip if you already are connected)
2. Type the following command, make sure you change the email address to your own `ssh-keygen -t rsa -C "your@email.com"`
3. Press enter when prompted with _Enter file in which to save the key (/home/http/.ssh/id_rsa):_
4. Type `ssh-add id_rsa`
5. Enter a passphrase (same one twice)

**Step 3. Add your newly generated SSH key as deploy key to your GitHub project**

1. While still connected via SSH to your Jumpstarter project type: `pbcopy < ~/.ssh/id_rsa.pub` (this will copy your key to your clipboard)
2. **On GitHub:** Navigate to your project settings
3. **On GitHub**: Click on `Deploy keys` -> `Add deploy key`
4. **On GitHub**: Add a title and paste the key in the text area below and click `Add Key`

**Step 4. Clone your private repository on your Jumpstarter project server**

1. **On GitHub:** Copy the clone link from GitHub for your repository.
2. Connect via SSH to your Jumpstarter project and navigate to /var/www: `cd /var/www`
2. Clone the project with the following command: `git clone INSERT-CLONE-LINK-HERE`

[Back to top](#top)

<a name="ssh"/>
##Access your project via SSH

**Mac OS X**

1. **In Jumpstarter**: Navigate to your project
2. **In Jumpstarter**: Click on the `Files` tab.
3. **In Jumpstarter**: Click the `Connect via Terminal` button OR click the `Copy SSH Command` and open a terminal, paste from clip board and hit return.

You can also just use the following command in a Terminal by manually entering your ssh username: `ssh SSH-USERNAME@ssh.jumpstarter.io`

**Linux and Unix**

1. **In Jumpstarter**: Navigate to your project
2. **In Jumpstarter**: Click on the `Files` tab.
3. **In Jumpstarter**: Click the `Copy SSH Command` and open a terminal, paste from clip board and hit return.

You can also just use the following command in a Terminal by manually entering your ssh username: `ssh SSH-USERNAME@ssh.jumpstarter.io`

**For Windows users**

1. Download and install [PuTTy](http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html).
2. **In Jumpstarter**: Navigate to your project
3. **In Jumpstarter**: Click on the `Files` tab.
4. Enter the SSH details in PuTTY and connect.

[Back to top](#top)

<a name="sshkey"/>
##Add an SSH key to your Jumpstarter account

A more secure and user friendly way to access your projects is to add your SSH key to your Jumpstarter account. Then you no longer need to enter your Jumpstarter password everytime you connect to any of your projects via SSH or SFTP from your machine.

[Back to top](#top)

<a name="database"/>
##Connect to a project database
All projects include a MySQL database. Follow these steps to connect to your database:

1. Select a project
2. Visit the *Files* tab
3. Use a database admin tool of your choice to create an SSH tunnel to Jumpstarter. See two suggestions below.

###Connect via Mac

<a href="https://raw.github.com/wiki/jumpstarter-io/help/images/sequel.gif" target="blank">
<img src="https://raw.github.com/wiki/jumpstarter-io/help/images/play.jpg"
 alt="See it in action" title="See it in action" align="right" /></a>

1. Download and install [Sequel Pro](http://sequelpro.com/)
2. Click New Connection Window and set the connection method to SSH
3. Enter the MySQL hostname 127.0.0.1, port 3306 and username root
4. Enter the SSH host, user and password for your Jumpstarter project
5. Connect

###Connect via Windows

1. Download and install [MySQL Workbench](http://www.mysql.com/products/workbench/)
2. Click New Connection and select the connection method Standard TCP/IP over SSH
3. Enter the SSH hostname, username and password for your Jumpstarter project
4. Enter the MySQL hostname 127.0.0.1, port 3306 and username root
5. Connect

[Back to top](#top)

<a name="domain"/>
##Custom Domains

<a name="newdomain"/>
### Add a new domain

You can easily add external domains to your project. In this example we will use the domain mydomain.com Login to Jumpstarter and simply:

1. Select the project you want to add the domain to.
2. Click on the `Domains` tab.
3. Enter _mydomain.com_ in the form and click `Add domain`.
4. (Optional but recommended) Add the domain again but with www: _www.mydomain.com_ and click `Add domain`
5. If you already own the domain you have to change the DNS settings at your domain name provider according to the information in Jumpstarter.
6. You can always buy the domain from Jumpstarter via our partner [IWantMyName.com](https://iwantmyname.com/services/developer/jumpstarter-custom-domain). By using the link the domain will be automatically configured when purchased.

[Back to top](#top)

<a name="olddomain"/>
### Use an existing domain

Follow these instructions to use your current domain with Jumpstarter:

1. Select the project you want to add the domain to.
2. Click on the `Domains` tab.
3. Enter _mydomain.com_ in the form and click `Add domain`.
4. (Optional but recommended) Add the domain again but with www: _www.mydomain.com_ and click `Add domain`
5. If you already own the domain you have to change the DNS settings at your domain name provider according to the information in Jumpstarter.

You now have to change your domain's DNS records to point to Jumpstarter.

1. Login to your account at your current domain host
2. Find the page for updating your domain's DNS records. This page is commonly called DNS Management, Name Server Management, or Advanced Settings.
3. Locate the CNAME records for your domain. You may already have one or more records resembling:

| Name / Host / Alias | Time to Live (TTL) | Record Type  | Value / Answer / Destination |
| :-------------: |:-------------:| :-----:| :-----:|
| www |	86400 |	CNAME |	mydomain.com. or @ |
| mail | 86400 | CNAME | mydomain.com. or @ |

Modify an existing CNAME record if it already exists, or add a new one. Change the "Value / Answer / Destination" to onjumpstarter.io

Note: It can take hours for your DNS changes to take affect.

* [Guides for the most common domain hosts](https://support.google.com/a/topic/1615038)

[Back to top](#top)

<a name="email"/>
##Configuring Email Settings

<a href="https://raw.github.com/wiki/jumpstarter-io/help/images/email.gif" target="blank">
<img src="https://raw.github.com/wiki/jumpstarter-io/help/images/play.jpg"
 alt="See it in action" title="See it in action" align="right" /></a>

We are not experts on sending emails, fortunately there are people who are. Mandrill, Sendgrid. Sign up and use our Email Settings Wizard.

1. Select the project you want to configure e-mail for
2. Click on the `Settings` tab
3. Click on the `Email settings wizard` button
4. Follow the wizard instructions

[Back to top](#top)

<a name="collaboration"/>
##Collaboration: Inviting Team Members

<a href="https://raw.github.com/wiki/jumpstarter-io/help/images/team.gif" target="blank">
<img src="https://raw.github.com/wiki/jumpstarter-io/help/images/play.jpg"
 alt="See it in action" title="See it in action" align="right" /></a>

You can easily add new team members to your project, simply:

1. Select the project you wish to invite members to
2. Visit the *Team* tab
3. Enter the e-mail that you want to send an invite to
4. Press the *Send Email Invitation* button
5. You have now sent an invite to a team member

[Back to top](#top)