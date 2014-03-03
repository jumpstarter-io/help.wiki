### Domain Names

#### How do I point my existing domain name to Jumpstarter?
In this example we will use mydomain.com as an example.
In Jumpstarter: Navigate to the Domains tab. Enter your domain name (e.g. mydomain.com) and click _Add Domain to Project_
Login to the control panel of your DNS provider (most likely the place where you bought the domain) and create a CNAME record for the domain

**CNAME onjumpstarter.io**

Check Jumpstarter again to see the status of the domain, a green checkmark will indicate that it has been successfully configured
Repeat for www.mydomain.com* if you also want the www.domain.com to be pointed to Jumpstarter.

*Please note: If you want both www.mydomain.com and mydomain.com to point to your project you shall also complete this guide: ["How do I redirect www.mydomain.com to mydomain.com?"](https://github.com/jumpstarter-io/api/wiki/FAQ#wiki-how-do-i-redirect-wwwmydomaincom-to-mydomaincom)

#### How do I redirect www.mydomain.com to mydomain.com?

#### How do I redirect mydomain.com to www.mydomain.com?

#### My domain is showing a warning sign. What does this mean?
This means you need to configure the domain to point towards Jumpstarter:
Login to the control panel of your DNS provider (most likely the place where you bought the domain) and create a CNAME record for the domain

CNAME domains.jumpstarter.io

Check Jumpstarter again to see the status of the domain, a green checkmark will indicate that it has been successfully configured

#### Can I buy domain names using Jumpstarter?
Almost. You may buy domains using [iWantMyName](https://iwantmyname.com). By purchasing your domains at the following page they will automatically be connected to your Jumpstarter account. We're working on a seamless integration so that you can buy domains directly from within Jumpstarter.

***

### Files and Database

#### How do I access my project's source code?

#### How do I access my MySQL database?

#### Can I update the source code without downtime?

#### Can I use my Jumpstarter project server for persistent storage?

#### How do I use Git with Jumpstarter?

#### Can I use Composer (and Drush) on Jumpstarter?

***

### General Questions

#### What is Jumpstarter?
Jumpstarter is a next-generation hosting platform which makes it super fast and really easy to create and launch websites. It’s based on an entirely reinvented file system technology, making the platform extremely fast, highly scalable and easy to use.

#### What can I build with Jumpstarter?
#### Why can I only have a limited amount of projects running at once?
#### Does Jumpstarter support email mailboxes for my domain names?
#### Where are the Jumpstarter servers located?
We have built our own cluster on top of Amazon WS and our datacenter is currently located in Ireland. 

#### What happens when I take a project offline?
#### Where do you store my data?
Your data is stored within the European Union and subject to European data protection laws including the [European Data Protection Directive](https://en.wikipedia.org/wiki/Data_Protection_Directive)

***

### Project Settings
#### Troubleshooting: Outgoing Email Settings

***
### SSH Keys

#### How do I generate a public SSH key?
#### Does Jumpstarter support DSA or ECDSA keys?
#### What is an SSH key?

***
### Team Collaboration

#### Can I add any email address to my project team?
#### I get "User does not exist" when trying to add a team member. What's wrong?