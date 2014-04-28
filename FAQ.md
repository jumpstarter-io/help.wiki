## Domain Names

### How do I point my existing domain name to Jumpstarter?
In this example we will use mydomain.com as an example.

In Jumpstarter: Navigate to the Domains tab. Enter your domain name (e.g. mydomain.com) and click **Add Domain to Project**

Login to the control panel of your DNS provider (most likely the place where you bought the domain) and create a CNAME record for the domain

    CNAME onjumpstarter.io

Check Jumpstarter again to see the status of the domain, a green checkmark will indicate that it has been successfully configured

Repeat for www.mydomain.com * if you also want the www.domain.com to be pointed to Jumpstarter.

*Please note: If you want both www.mydomain.com and mydomain.com to point to your project you shall also complete this guide: ["How do I redirect www.mydomain.com to mydomain.com?"](https://github.com/jumpstarter-io/api/wiki/FAQ#wiki-how-do-i-redirect-wwwmydomaincom-to-mydomaincom)

### How do I redirect www.mydomain.com to mydomain.com?
First of all you need to point your domain to Jumpstarter (we will use mydomain.com in this example). If you haven't done that please follow this guide: ["How do I point my existing domain name to Jumpstarter?"](https://github.com/jumpstarter-io/api/wiki/FAQ#wiki-how-do-i-point-my-existing-domain-name-to-jumpstarter)

Make sure you've used the above procedure at your domain name provider for both mydomain.com and www.mydomain.com. Note that it can take up to 12-24 hours for domain name changes to propagate over internet.

Add mydomain.com and www.mydomain.com under the Domains tab for your project in Jumpstarter. If everything is configured correctly  the status indicator will turn green. 

Now you only need to change the NginX configuration for your project. Navigate to the Settings tab in Jumpstarter and click the "Show configuration" under the NginX Configuration section. To redirect www to your real domain you will add another server block by adding the following lines (change mydomain.com to your real domain) at the top of the configuration:
    
    server {
       listen       80;
       server_name  www.mydomain.com;
       return       301 http://mydomain.com$request_uri; 
    }﻿

Further down in your configuration you should also state your primary domain name. Add the line (change mydomain.com to your real domain) to the existing configuration `server_name mydomain.com;`. Like so:

    server { 
       listen 0.0.0.0; 
       root /var/www; 
       index index.php index.html index.htm;
       server_name mydomain.com; #Add this line
       location / {

﻿Hit the _Save_ button and your project will restart. Done! Contact support@jumpstarter.io if you have any trouble or questions.

### How do I redirect mydomain.com to www.mydomain.com?
First of all you need to point your domain to Jumpstarter (we will use mydomain.com in this example). If you haven't done that please follow this guide: "How do I point my existing domain name to Jumpstarter?"

Make sure you've used the above procedure at your domain name provider for both mydomain.com and www.mydomain.com. Note that it can take up to 12-24 hours for domain name changes to propagate over internet.

Add mydomain.com and www.mydomain.com under the Domains tab for your project in Jumpstarter. If everything is configured correctly  the status indicator will turn green.

Now you only need to change the NginX configuration for your project. Navigate to the Settings tab in Jumpstarter and click the "Show configuration" under the NginX Configuration section. To redirect mydomain.com to www.mydomain.com you will add a new server block by adding the following lines (change mydomain.com to your real domain) at the top of the configuration:

    ﻿server {
       listen       80;
       server_name  mydomain.com;
       return       301 http://www.mydomain.com$request_uri;
   }﻿

﻿Further down in your configuration you should also state your primary domain name. Add the line `server_name www.mydomain.com;` (change mydomain.com to your real domain) to the existing configuration. Like so:

    server { 
       listen 0.0.0.0; 
       root /var/www; 
       index index.php index.html index.htm;
       server_name www.mydomain.com; #Add this line
       location / {

﻿Hit the _Save_ button and your project will restart. Done! Contact support@jumpstarter.io if you have any trouble or questions.


### My domain is showing a warning sign. What does this mean?
This means you need to configure the domain to point towards Jumpstarter:

Login to the control panel of your DNS provider (most likely the place where you bought the domain) and create a CNAME record for the domain

    CNAME domains.jumpstarter.io

Check Jumpstarter again to see the status of the domain, a green checkmark will indicate that it has been successfully configured

### Can I buy domain names using Jumpstarter?
Almost. You may buy domains using [iWantMyName](https://iwantmyname.com). By purchasing your domains [at the following page](https://iwantmyname.com/services/developer/jumpstarter-custom-domain) they will automatically be connected to your Jumpstarter account. We're working on a seamless integration so that you can buy domains directly from within Jumpstarter.




## Pricing and Plans

### What are requests?
Our plans are based on requests. Requests are http requests. Each HTML, Javascript, CSS and Image file for example are requests. Requests is not the same as visits or page views. Every pageview generates a number of request depending on how you've built your site. There are many ways to lower your requests without losing any content, which will make your website faster too!

Check out [this blog post](http://blog.jumpstarter.io/what-are-requests) for more explanation. 

### How do I find out how many requests my page makes?
We're currently working on a tool which will allow you to easily check the number of requests per page for your site. In the meantime, if you'd like to check for yourself, use Inspect Element on your chosen page, and click on the Network tab. You might have to refresh the page to see the data. There will be a number of requests at the bottom - however this includes requests to other websites and outside services as well as your own (for example, there may be requests to Facebook if you have a likes widget on your site). To check which requests are for your site, you need to only count those which start with a /

### If my page has 5 requests, does it count as 5 for every view?
If it is a unique visitor to your site, then it will count as 5 requests. However, all modern browsers cache many of the assets on your site, so if a visitor has already looked at another page on your site, or has been to your site recently, it will only request the assets which are new or which can't be cached.

### Why are your plans based on requests? 
Our goal is to be a cost-efficient solution with a fair pricing model. Here's why we think requests are a good measurement:
- You as a developer should not have to focus on servers, but on creating great things. That’s why we consciously decided to step away from the model of server based attributes such as RAM, CPUs, Traffic etc in our pricing. We will make sure you get the resources you need, without you ever having to worry.
- A well optimised page or a very simple blog will have less requests than a page that is loading a lot of images and files. We want to encourage people to optimize their sites and use CDNs and cacheing for static content. This will speed up the web site and the result will be a better experience for your visitors, higher ranking on search engines, higher conversions and so on. 

We have more explanation in [this blog post](http://blog.jumpstarter.io/what-are-requests).

### What happens if I get a traffic spike. Do I have to pay extra?
If you get a temporary traffic spike, such as from publications, we would not charge you extra. We want you to be in the spotlight, and to succeed. However if you were exceeding your requests EVERY month, then we'd ask you to upgrade.

### What if I need more local storage?
No problem at all! Contact us and we’ll see what we can do for you.

### When will I be charged?
We charge you on the 1st of every month. You can choose to pay yearly or monthly on all plans.

### Risk free 14 day money back guarantee included
If you're not happy with our service let us know via team@jumpstarter.io within 14 days and we will refund you. 

### What happens if I want to leave the service?
We'd be sorry to see you go but that's no problem! Just let us know by the end of the month and we'll not charge you again. Your domain or apps are not in any way locked in with us. We don't like services that lock you in, and we'd never do it to you.

## Files and Database

### How do I access my project's source code?

There are more than one way to access your project's source code. We suggest you take a look in our [Getting Started Guide](https://github.com/jumpstarter-io/api/wiki/Getting-Started#wiki-editupload-files-to-a-project). If you still need a hand, don't hesitate to contact support@jumpstarter.io

### How do I access my MySQL database?
Check out our [Getting Started Guide](https://github.com/jumpstarter-io/api/wiki/Getting-Started#wiki-connect-to-a-project-database) to find out how to access your MySQL database. If you still need some help contact support@jumpstarter.io

### Can I update the source code without downtime?
Yes. Jumpstarter is engineered to allow you to update the source code on the fly. We won't create downtime as we recompile your project's source code.

### Can I use my Jumpstarter project server for persistent storage?
Yes, you can. Jumpstarter fully supports persistent storage that you can use to write data to your project server. This is useful e.g. for file upload features such as the one built into WordPress. There is no configuration needed, it works out of the box.

### How do I use Git with Jumpstarter?
We've put together a guide for you on [how to use Git with Jumpstarter](https://github.com/jumpstarter-io/api/wiki/Getting-Started#wiki-git---pushing-and-deploying-to-jumpstarter-via-terminal). Check it out and let us know if you still need some help at support@jumpstarter.io

### How do I change my MySQL password?

Having a password is not required for security, explained [here](https://github.com/jumpstarter-io/help/wiki/FAQ#why-does-my-project-dont-have-any-mysql-password). However, some CMSs and frameworks require a MySQL password. This is how you change it.

1. Login to Jumpstarter and navigate to your project.
2. Connect through SSH via a terminal.
3. Write `mysqladmin -u root -p'' password 'YOUR-NEW-PASSWORD-HERE'` and press enter.
4. Then you will be prompted with `Enter password:`, this refers to your old password. So simply hit enter.
5. Test if it got through by writing `mysql -u root -p'YOUR-NEW-PASSWORD-HERE' `

### Why doesn't my project have any MySQL password?

The database on Jumpstarter does not have a password by default and you login as "root" with all permissions. This can be confusing and feel insecure if you have previously used a hosting provider where you get a login on a shared database host that is reachable on the internet. On Jumpstarter the MySQL database is private. This means that it can only be reached from inside the project, so our security model does not rely on the MySQL user authentication system. In Jumpstarter the MySQL database is simply an extension of the file system and by running it locally we enable minimal latency while maximizing security and simplicity.

Even though MySQL is only accessible from inside the project you can still access it externally by tunneling in first over SSH. Many graphical clients have built in support for this, making it a breeze to use. In those clients you generally first have to enter the SSH details and after that the MySQL authentication details when you connect.

## General Questions

### What is Jumpstarter?
Jumpstarter is a next-generation hosting platform which makes it super fast and really easy to create and launch websites. It’s based on an entirely reinvented file system technology, making the platform extremely fast, highly scalable and easy to use.

### What can I build with Jumpstarter?
Oh, the sky is not even the limit here. But to give you an idea people are using Jumpstarter to build web apps, mobile backends, corporate websites, blogs, portfolio sites,Facebook apps, e-commerce sites etc. on a number of different frameworks. 

We will be adding more continuously. If you can't find your favorite Starter on Jumpstarter you can cast your vote here [http://blog.jumpstarter.io/vote-for-starters](http://blog.jumpstarter.io/vote-for-starters)

### Can I use other stacks than PHP/mariaDB?
Currently you can't but more stacks will be released soon.

### How does Jumpstarter compare to a VPS?
Jumpstarter has many of the VPS benefits while you do not have to maintain
your own operating system, failing hardware or even scaling. Our goal is to reduce the time 
and energy you would normally put into tasks that are not building awesome web projects.

In order to scale your projects we have to move their containers, this means all your ssh
connections can go down at any time. This is however a rare event and only means that you
shouldn't be working in the container shell when avoidable.

### Does Jumpstarter support email mailboxes for my domain names?
We are not experts on sending emails, fortunately there are people like [Mandrill](http://mandrill.com) and [Sendgrid](http://sendgrid.com) who are. Sign up and use our [Email Settings Wizard](https://github.com/jumpstarter-io/api/wiki/Getting-Started#wiki-configuring-email-settings).

### Where are the Jumpstarter servers located?
We have built our own cluster on top of Amazon WS and our datacenter is currently located in Ireland. 

### What happens when I take a project offline?
When you take the project offline it will no longer responds to web requests. The source code and database will be kept intact and you may take the project online again at any point.

### Where do you store my data?
Your data is stored within the European Union and subject to European data protection laws including the [European Data Protection Directive](https://en.wikipedia.org/wiki/Data_Protection_Directive)

### What happens if PHP or my framework release a new version?
We automatically update the technology stacks and the operating system when a security update (minor) is available and when stable releases are available. However, we will not update the technology stack (major) in your existing projects if it threatens compatibility with your code.


## Project Settings
### Troubleshooting: Outgoing Email Settings

_"I received an email verifying that the settings are correct, but my project still fails to send any emails."_

Some frameworks (i.e. Wordpress) uses a SERVER_NAME variable in order to generate the email header. This variable is not supported out of the box for NginX which will cause your project to not send out any emails at all. The solution is to add the server name variable manually in the NginX configuration. This is how you do it in Jumpstarter:

Navigate to the Settings tab for the current project.

Click Show Configuration under NginX Configuration.

Add a new line with "server_name" followed by the domain you are using (YOUR-PROJECT-NAME.onjumpstarter.io or my-custom-domain.com)

    server { 
       listen 0.0.0.0; 
       root /var/www; 
       index index.php index.html index.htm;
       server_name my-custom-domain.com; #Add this line
       location / {﻿

Click _Save_ and you are good to go.



## SSH Keys

### How do I generate a public SSH key?
**Mac/Unix/Linux**
* Open the terminal
* Type the following command to generate an SSH key 

`ssh-keygen -t rsa`

* Keep pressing enter until the key is generated
* Type the following command to view the newly generated SSH key

`cat  ~/.ssh/id_rsa.pub`

* Copy the entire contents of the file
* Go to SSH Keys in Jumpstarter and paste the contents of your key, then click Add Public Key
* Log into one of your Jumpstarter projects without entering a password to validate that it works!

**Windows**
* Download PuTTygen
* (Parameters Panel) At the bottom panel you are able to choose what type of key to generate. Select SSH2 RSA
* (Actions Panel) Click the **Generate** button
* (Key Panel) Move the mouse around in order to generate the key until the progress bar is full
* (Key Panel) Enter a passphrase in **Key Passphrase** and confirm it in the field below **Confirm passphrase**
* (Actions Panel) Click the **Save private key** button. You have to save it in order for the public key to work
* (Key Panel) Right click in the field **Public key for pasting into…** and choose Select All
* (Key Panel) Right click again in the same text field and choose **Copy**
* Go to SSH Keys and paste the contents of your key, then click **Add Public Key**
* Log into one of your Jumpstarter projects without entering a password to validate that it works!


### Does Jumpstarter support DSA or ECDSA keys?
Not yet. For performance reasons we have a custom implementation of SSH and need to add each algorithm separately.

### What is an SSH key?
Imagine logging into your Jumpstarter projects without EVER using a password.

SSH keys allows you to do just that. It's a way of authenticating logins without using a password. This is extremely convenient when you have multiple Jumpstarter projects that you need to access frequently and want to avoid the pain of entering a password each time.



## Team Collaboration

### Can I invite my team members as collaborators to my project?
Sure you can! Read more about how to add team members to your projects in our [Getting Started Guide](https://github.com/jumpstarter-io/api/wiki/Getting-Started#wiki-collaboration-inviting-team-members)