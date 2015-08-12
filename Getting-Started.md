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
* Git (via terminal or client)*
* SVN (via terminal or a client like [TortoiseSVN](http://tortoisesvn.net/), [Versions for Mac](http://www.versionsapp.com/))*

\* SSH, SFTP, Git and SVN access is a paid feature and you need to subscribe your Site to a plan to activate it.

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

<a name="git"></a>

<a name="github"></a>
###Clone a GitHub project

####Public GitHub repository

1. Copy the clone link from GitHub for the repository you want to clone.
2. Connect via SSH to your Jumpstarter container and navigate to /app/src/code: `cd /app/src/code`
2. Clone the project with the following command: `git clone INSERT-CLONE-LINK-HERE .`


####Private GitHub repository

**Step 1. Check if your container already has a SSH key**

1. Connect to your Site via SSH.
2. Type the following command `cd ~/.ssh && ls -la`
3. Check the list for `id_rsa.pub` or `id_dsa.pub`

If you can't find the files proceed to Step 2, otherwise skip to Step 3.

**Step 2. Generating a new SSH key**

1. Connect to your Site via SSH (skip if you already are connected)
2. Type the following command, make sure you change the email address to your own `ssh-keygen -t rsa -C "your@email.com"`
3. Press enter when prompted with _Enter file in which to save the key (/home/http/.ssh/id_rsa):_
4. Type `ssh-add id_rsa`
5. Enter a passphrase (the same password twice)

**Step 3. Add your newly generated SSH key as deploy key to your GitHub project**

1. While still connected via SSH to your Jumpstarter project type: `pbcopy < ~/.ssh/id_rsa.pub` (this will copy your key to your clipboard)
2. **On GitHub:** Navigate to your project settings
3. **On GitHub**: Click on `Deploy keys` -> `Add deploy key`
4. **On GitHub**: Add a title and paste the key in the text area below and click `Add Key`

**Step 4. Clone your private repository on your Jumpstarter project server**

1. **On GitHub:** Copy the clone link from GitHub for your repository.
2. Connect via SSH to your Jumpstarter project and navigate to /app/code/src: `cd /app/code/src`
2. Clone the project with the following command: `git clone INSERT-CLONE-LINK-HERE`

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

<a name="newdomain"></a>
### Add a new domain

You can add external domains to your Site (in this example we will use the domain mydomain.com). Login to Jumpstarter and simply:

1. Click the Site you want to add the domain to.
3. Enter _mydomain.com_ in the `Custom Domain` form and click `Add domain`.
4. (Optional but recommended) Add the domain again but with www: _www.mydomain.com_ and click `Add domain`
5. If you already own the domain you have to change the DNS settings at your domain name provider according to the information in Jumpstarter.
6. You can always buy the domain from Jumpstarter via our partner [IWantMyName.com](https://iwantmyname.com/services/developer/jumpstarter-custom-domain). By using the link the domain will be automatically configured when purchased.

[Back to top](#top)

<a name="olddomain"/>
### Use an existing domain

Follow these instructions to use your current domain with Jumpstarter:

1. Click the Site you want to add the domain to.
3. Enter _mydomain.com_ in the `Custom Domain` form and click `Add domain`.
4. (Optional but recommended) Add the domain again but with www: _www.mydomain.com_ and click `Add domain`
5. If you already own the domain you have to change the DNS settings at your domain name provider according to the information in Jumpstarter.

You now have to change your domain's DNS records to point to Jumpstarter.

1. Login to your account at your current domain name provider
2. Find the page for updating your domain's DNS records. This page is commonly called DNS Management, Name Server Management, or Advanced Settings.
3. Locate the CNAME records for your domain. You may already have one or more records resembling:

| Name / Host / Alias | Time to Live (TTL) | Record Type  | Value / Answer / Destination |
| :-------------: |:-------------:| :-----:| :-----:|
| www |	86400 |	CNAME |	mydomain.com. or @ |
| mail | 86400 | CNAME | mydomain.com. or @ |

Modify an existing CNAME record if it already exists, or add a new one. Change the "Value / Answer / Destination" to `jump.st`

Note: It can take hours for your DNS changes to take affect.

* [Guides for the most common domain hosts](https://support.google.com/a/topic/1615038)

[Back to top](#top)

<a name="email"></a>
##Configuring Outgoing Email Settings

We are not experts on sending emails, fortunately there are people who are. We recommend [Mandrill](http://mandrill.com) where you get the first 2000 emails for free.

1. Navigate to the site you want to configure e-mail for
2. Click on the `Wp-login` button to login to your WordPress Admin Dashboard.
3. Install the plugin for Mandrill by searching for Mandrill on the plugin page.
4. Follow the instructions provided.

[Back to top](#top)