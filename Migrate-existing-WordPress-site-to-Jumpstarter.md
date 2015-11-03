So you have a web site you want to migrate to Jumpstarter? Good choice. Let's get to it.

###Benefits of Jumpstarter

Jumpstarter is powered by a cutting edge container technology, a modern approach to hosting with the focus on performance, security and cost-efficiency. For each site you get dedicated hardware resources on an isolated server. By moving your site to Jumpstarter you will get a faster and more secure web site. Interested to learn more? Read about the [Technology behind Jumpstarter](https://jumpstarter.io/tech).

###Jumpstarter setup

Not only do Jumpstarter offer a superior architecture. We also make sure to use the best technology setup available. Please note that this environment might be different from the place you currently host your web site or what you are used to. This is the reason why a migration to Jumpstarter requires some work. While our team is working on an easier way to migrate to Jumpstarter this guide is ment to help you in the meantime.

Our setup that might be different from what you are used to:

* We are using **NginX** as web server because it has strong focus on high concurrency, performance and low memory usage.
* As database we use **SQLite**. It's the most used database in the world, it has great performance due to resource efficiency, less startup time and is better suited for web sites compared to i.e. MySQL that is built for large systems and applications. An SQLite database is stored in a single file and have some interesting properties: it's self-contained, serverless and zero-configuration.

##Preparations

Before you start migrating to Jumpstarter we recommend you to upgrade the WordPress core and all plugins to the latest official version on your current host. To do so, please follow the official guide lines: [Updating WordPress](https://codex.wordpress.org/Updating_WordPress).

Once you are running the latest version of WordPress it's time to gather the essential material from your site to be moved to Jumpstarter. Every Jumpstarter site comes with a customized version of WordPress, so we do not need to move every file on your site, just the theme, your plugins and potential uploads.

Go a head and save these files to your local computer:

* Export your WordPress database. Preferred export type is .sql. [Follow the official instructions](https://codex.wordpress.org/Backing_Up_Your_Database).
* Download the folder containing **your theme** (located in /wp-content/themes).
* Download all **plugins** that you are using, but can't find in the official Plugin Directory (located in wp-content/plugins). The other more common plugins can be installed later once your site is fully migrated.
* Download your **uploads folder** (located in /wp-content)
* Download your **wp-config.php** (located in /)

##Migration

Once you've gathered your material it's time to start the migration.

###Step 1. Start a new WordPress site on Jumpstarter

Login to your Jumpstarter account and start a free WordPress trial "Start from scratch". The WordPress installation you will get is optimized for the Jumpstarter platform and includes plugins for using SQLite instead of MySQL and our Jumpstarter plugin that includes single-signon functionality and automatic update of the database in case of domain name change.

###Step 2. Put your Jumpstarter site in maintenance mode

We do not want any external traffic interacting with the site while we make the changes required. Inside Jumpstarter click your site and on the bottom right corner you will see a switch that says "Normal Mode", click it to put your site in "Maintenance Mode".

###Step 3. Edit your wp-config.php

It's time to edit your wp-config.php file. We need to make sure that Jumpstarter doesn't generate a new salt, which it's normally told to do. Salts are used to encrypt passwords and sessions in your database and to avoid trouble we should not change them. We also need to specify where your new database will be located. Open the wp-config.php file you just downloaded in any text editor of your choice and add the following two lines:

	/* DO NOT REMOVE: js_config_salts_set: DO NOT REMOVE */
	define("DB_DIR", "/app/code/wp-db");

Add them above any standard WordPress defines, preferably above `define('DB_NAME', 'database_name_here');` like so:

	<?php
	/**
	 * ...
	 * @package WordPress
	 */
	 
	/* DO NOT REMOVE: js_config_salts_set: DO NOT REMOVE */ // <-- add this line
	define("DB_DIR", "/app/code/wp-db"); // <-- add this line too
	
	// ** MySQL settings - You can get this info from your web host ** //
	/** The name of the database for WordPress */
	define('DB_NAME', '');

Save the file for now.

###Step 4. Convert your database to SQLite

In most cases you've probably been using MySQL and we need to take your .sql file (your MySQL dump) and convert it to a SQLite database file.

Since MySQL and SQLite are a bit different we first need to run your .sql file through a script that makes sure it's compatible with SQLite. Then create the new SQLite database.

Please note that this is the trickiest part of the migration. We've put a lot of effort into writing a thorough guide so by following this steps you should be able to make it even with limited experience. If you don't succeed you are welcome to send an email to our support for further guidance.

**Turning your SQL dump into a SQLite database on Jumpstarter**

Use any SSH client (i.e. PuTTy if you are on Windows, use the regular Terminal if you are on Mac OS X) to connect to your Jumpstarter site. Confused? [Read about how to connect to Jumpstarter with SSH](https://github.com/jumpstarter-io/help/wiki/Getting-Started#access-your-project-via-ssh).

1. Connect to your site with SSH.
2. Navigate to /app/code by using the command `cd /app/code` (usually the folder you are already in once you connect). 
3. Download the scripts we need by running the following command: `git clone https://github.com/jumpstarter-io/wordpress-migration.git .`
4. Keep the connection and move on to upload your MySQL dump to the same folder.

Use your favorite (S)FTP client and connect to your Jumpstarter site. Confused? [Read about how to connect to Jumpstarter with FTP](https://github.com/jumpstarter-io/help/wiki/Getting-Started#sftp).

1. Navigate to /app/code/wordpress-migration (usually the folder you are already in once you connect). 
3. Upload your .sql file.
4. Rename your .sql file to dump.sql

Go back to your Terminal or SSH client.

1. Navigate to /app/code/wordpress-migration with the command `cd /app/code/wordpress-migration`
4. Use the command `ls -l` to get a list of files in the folder your in. You should see sconv.py, README and dump.sql.
5. Now, convert your dump into a SQLite database with the following command: `cat dump.sql | ./sconv.py -p | ./sconv.py -m | sqlite3 db.sqlite`
6. If everything is successful you will get no errors and the message "MEMORY" will appear and a new file called `db.sqlite` will be created. You can check for the filename by typing: `ls -l` and make sure the `db.sqlite` is in the list.
7. Now move the database into the right location with the following command: `mv db.sqlite /app/code/wp-db/.ht.sqlite`

Now your database should be in the right place.


###Step 5. Upload your material

Use your favorite (S)FTP client and connect to your Jumpstarter site. Confused? [Read about how to connect to Jumpstarter with FTP](https://github.com/jumpstarter-io/help/wiki/Getting-Started#sftp).

* Upload your wp-config.php to **/app/code/src**
* Upload your theme to **/app/code/src/wp-content/themes**
* Upload your plugins to **/app/code/src/wp-content/plugins**
* Upload your uploads folder to **/app/code/src/wp-content**

###Step 6. Test

Use any SSH client and connect to your Jumpstarter site. Once connected run the following command: `/app/code/init`. Jumpstarter will now run the init scripts for your container and print out each step. If everything is successful you should be able to visit your containers URL and the site should look as intended. This is because the init script is temporarily taking your site out of maintenance mode. If you are happy you shall turn of the init script by pressing `CTRL+C` on your keyboard and you will exit the init script. [Proceed to Step 7](#step-7-take-your-site-out-of-maintenance-into-normal-mode).

If something is wrong the init-script will be caught in an endless loop where Jumpstarter tries over and over to start all processes. If you can't figure out what to do I recommend you to contact the support at this point.

###Step 7. Take your site out of Maintenance Mode into Normal Mode.

Go back to Jumpstarter, login and click your Site. On the bottom right corner click the "Maintenance Mode" switch to take it back to "Normal Mode".

###Step 8. Add external domains for your site

Add your domain name in the "Custom Domain" section inside Jumpstarter. Read more about how to configure it correctly: [Setting up your Custom Domain for Jumpstarter](https://github.com/jumpstarter-io/help/wiki/Setting%20up%20your%20Custom%20Domain%20for%20Jumpstarter)

###Step 9. Finalize

Login to your WordPress with your user name and password to install/activate your plugins and activate your theme. Then subscribe to a paid plan.