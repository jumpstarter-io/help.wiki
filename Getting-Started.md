<a name="top"></a>
Welcome to the ultimate guide to get started with Jumpstarter. We constantly strive to keep this documentation up to date and easy to understand. If you have any question, additions or complaints don't hesitate to [[Contact Us]].

<a name="introduction"></a>
##Introduction
###What is Jumpstarter?

Jumpstarter is a next-generation hosting platform which makes it super fast and really convenient to create and launch websites. It’s based on an entirely reinvented hosting technology, making the platform extremely fast, flexible, highly scalable and easy to use. Read more about the benefits of the Jumpstarter Technology.

<a name="create"></a>
##Create a new site

It is really easy to create a new site. You can choose to start from scratch with a standard WordPress installation or choose any of our professional themes developed by our community. Everything you need will be installed and configured for you automatically in less than a second.

Inside Jumpstarter:

1. Press the `New Site` button
2. Choose a [standard WordPress installation](https://jumpstarter.io/jumpstarter/wordpress) or find a ready to use theme on our [Discover Page](https://jumpstarter.io/discover)
3. Type in a temporary domain
4. Press the `Start Trial` button
5. You now have a new Jumpstarter container with your site installed, ready to be used.

[Back to top](#top)

<a name="edit"></a>
##Edit/Upload files to a Site

Your content resides in the following folder on the server:
`/app/code/src`

There are several ways to edit and upload files to your Site. We support the following ways:

* WordPress Admin Dashboard ([Wordpress](http://wordpress.org) has a built in editor) - Supported in Trial
* SFTP (e.g. [Filezilla](https://filezilla-project.org/))*
* Direct connect your favorite editor (e.g. [Coda](https://panic.com/coda/), [TextWrangler](http://www.barebones.com/products/textwrangler/), [Sublime2](http://www.sublimetext.com/2))*
* SSH*

\* SSH and SFTP access is a paid feature and you need to subscribe your Site to a plan to activate it.

[Back to top](#top)

<a name="wysiwyg"></a>
###WordPress Admin interface

Please refer to the [official documentations of WordPress](https://codex.wordpress.org/Dashboard_Screen) and their [community support](https://wordpress.org/support/) for insights about how to edit WordPress from the Dashboard.

<a name="sftp"></a>
###sFTP

We recommend you to use a free sFTP client called [Filezilla](https://filezilla-project.org/) (Mac OSx, Windows, Linux). Visit their homepage to download.

1. Jumpstarter: Click the site you wish to transfer files to
3. Copy the sFTP details one by one or copy the SFTP string and enter it to FileZilla.
4. FileZilla: Click `Quick Connect`
5. FileZilla: Navigate to _/app/code/src_
6. FileZilla: Upload or download files

You can connect using your Jumpstarter password, but we recommend you to add an SSH key to faster access your account. GitHub has a [guide for generating SSH keys](https://help.github.com/articles/generating-ssh-keys). 

[Back to top](#top)

<a name="ssh"></a>
##Access your project via SSH

**Mac OS X**

1. **In Jumpstarter**: Click the Site you want to access
3. **In Jumpstarter**: Copy the SSH connection string and open a terminal, paste from clip board and hit return.

You can also just use the following command in a Terminal by manually entering your ssh username: `ssh USERNAME@ssh.jumpstarter.io`

**Linux and Unix**

1. **In Jumpstarter**: Click the Site you want to access
3. **In Jumpstarter**: Copy the SSH connection string and open a terminal, paste from clip board and hit return.

You can also just use the following command in a Terminal by manually entering your ssh username: `ssh USERNAME@ssh.jumpstarter.io`

**For Windows users**

1. Download and install [PuTTy](http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html).
2. **In Jumpstarter**: Navigate to your project
3. **In Jumpstarter**: Click the Site you want to access
4. Enter the SSH details (username and Jumpstarter password) in PuTTY and connect.

[Back to top](#top)

<a name="sshkey"></a>
##Add an SSH key to your Jumpstarter account

A more secure and user friendly way to access your projects is to add your SSH key to your Jumpstarter account. Then you no longer need to enter your Jumpstarter password everytime you connect to any of your projects via SSH or SFTP from your machine.

[Back to top](#top)

<a name="database"></a>
##Connect to a Site database

All Sites include a SQLite database. Contact the Support for instructions if you need to connect to it directly.

[Back to top](#top)

<a name="domain"></a>
##Custom Domains

You can add external domains to your Site. Read more about it here: [Setting up your Custom Domain for Jumpstarter](https://github.com/jumpstarter-io/help/wiki/Setting-up-your-Custom-Domain-for-Jumpstarter)

[Back to top](#top)

<a name="email"></a>
##Configuring Outgoing Email Settings

We are not experts on sending emails, fortunately there are people who are. We recommend [Mandrill](http://mandrill.com) where you get the first 2000 emails for free.

1. Navigate to the site you want to configure e-mail for
2. Click on the `Wp-login` button to login to your WordPress Admin Dashboard.
3. Install the plugin for Mandrill by searching for Mandrill on the plugin page.
4. Follow the instructions provided.

[Back to top](#top)