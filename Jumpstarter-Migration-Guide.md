The purpose of this guide is to make it really simple for you to move your existing web project to Jumpstarter. 

#Preparations

Before you migrate your project, please ensure that you have the following:

1. FTP client for transferring files (e.g. FileZilla https://filezilla-project.org/)
2. PHPMyAdmin or a MySQL client \*
3. File access to your old site \*
4. Database access to your old site \*
5. Login to your current domain hosting service

\* Contact your old hosting provider if you don’t have the login details to your old account, or don't know if PHPMyAdmin is installed

# Step-by-step migration guide

1. Create a project on Jumpstarter
2. Backup your old files
3. Migrate your old files
4. Backup your old database
5. Migrate your old database
6. Setup your domain
7. Setup your e-mail

## 1) Create a project on Jumpstarter
The first step is to [sign-up for Jumpstarter](http://jumpstarter.io), and [create a new project](Getting-Started#wiki-create-a-project). Select the Starter that makes the most sense for the project you are migrating. For example select the Wordpress Starter, if you are moving a Wordpress site.

## 2) Backup your old files
The second step is to make a local backup of your old project files:

1. Install a FTP client on your computer (e.g. [FileZilla](https://filezilla-project.org/))
2. Connect to your old project with your FTP client
3. Backup your old project to a local folder

Further reading:
* [How to backup files using FileZilla](https://wiki.filezilla-project.org/Using)
* [Does your old site have cPanel? Read how to backup using cPanel's Backup Wizard](http://docs.cpanel.net/twiki/bin/view/AllDocumentation/CpanelDocs/BackupWizard)

## 3) Migrate your old files

At this stage you should have a local backup of your project files. We recommend that you follow these steps to [transfer your files](Getting-Started#wiki-editupload-files-to-a-project) to Jumpstarter. The easiest method is [sFTP](Getting-Started#wiki-sftp). 

## 4) Backup your old database

The next step is to make a local backup of your old database. You can either do this using PHPMyAdmin or a MySQL client. We recommend inexperienced users to use PHPMyAdmin:

1. Login to phpMyAdmin
2. Click on your database name
3. Click on the tab labeled EXPORT
4. Select all tables you want to backup (usually all)
5. Default settings usually work, just make sure SQL is checked
6. Check the SAVE FILE AS box
7. Hit GO

Further reading:
* [How to backup a MySQL database using PHPMyAdmin](https://www.youtube.com/watch?v=ifPJzlqq1rQ)

## 5) Migrate your old database

You now have a backup of your old project database, in a SQL dump file. Follow these steps to connect to your [Jumpstarter database](Getting-Started#wiki-connect-to-a-project-database), and then import your SQL dump file. This will re-create your old database on Jumpstarter.

Further reading:
* [How to import a SQL dump file using Sequel Pro for Mac](http://www.sequelpro.com/docs/category/working-with-sql)
* [How to import a SQL dump file using MySQL Workbench for PC](http://dev.mysql.com/doc/workbench/en/wb-mysql-connections-navigator-management-data-import-restore.html)

## 6) Setup your domain

Follow these instructions to use your current domain with Jumpstarter:

1. Select the project on Jumpstarter you want to add the domain to.
2. Click on the `Domains` tab.
3. Enter _mydomain.com_ in the form and click `Add domain`.
4. (Optional but recommended) Add the domain again but with www: _www.mydomain.com_ and click `Add domain`
5. If you already own the domain you have to change the DNS settings at your domain name provider according to the information in Jumpstarter.

You now have to change your domain's DNS records to point to Jumpstarter.

6. Login to your account at your current domain host
7. Find the page for updating your domain's DNS records. This page is commonly called DNS Management, Name Server Management, or Advanced Settings.
8. Locate the CNAME records for your domain. You may already have one or more records resembling:

| Name / Host / Alias | Time to Live (TTL) | Record Type  | Value / Answer / Destination |
| :-------------: |:-------------:| :-----:| :-----:|
| www |	86400 |	CNAME |	mydomain.com. or @ |
| mail | 86400 | CNAME | mydomain.com. or @ |

9. Modify an existing CNAME record if it already exists, or add a new one. Change the "Value / Answer / Destination" to onjumpstarter.io

Note: It can take hours for your DNS changes to take affect.

Further reading:
* [Guides for the most common domain hosts](https://support.google.com/a/topic/1615038)

## 7) Setup your e-mail

[Follow these steps to configure your e-mail on Jumpstarter.](Getting-Started#wiki-configuring-email-settings)
