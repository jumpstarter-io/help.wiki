[[/images/logo-jumpstarter.jpg]]

## Jumpstarter Introduction

Jumpstarter is the marketplace for web applications. We want to make it easier for you to sell and distribute web apps to thousands of people, without managing anything else but your own code. The end user experience mimics what we’ve come to love on mobile. Running an instance of your web application on Jumpstarter will be as easy as pressing a button. Except this time it’s on the web, and available instantly. 

We take care of scaling, and billing out of the box. Your source code will be protected, and you can push new updates to all of your customers in real time. This will be a great opportunity for you, as a developer, to earn a passive income from recurring subscription fees.

**Our Vision of an App**

All apps in our marketplace undergoes a review process where attention is paid to: 
* code quality, 
* visual appeal, 
* originality, 
* usability, 
* price, 
* value for the end user 
* mobile friendliness. 

This is important for everyone since we want your application to only be associated with other high quality apps.

We encourage diversity in our marketplace because we want to make it easier for users to choose among available apps. Therefore it's important that new apps distinguish themselves from existing ones to some degree. This means
that you can't just port WordPress without making any additions to it if there already is a generic WordPress app. Your app needs to have a product identity that is different from it's components, i.e. you can make a WordPress app that has a unique theme or a set of plug-ins that makes it different from others.

**Traditional approach vs Jumpstarter approach**

The main architectural difference on Jumpstarter is the fact that each subscribing user gets their own instance of your app automatically and near instant. Each of your
customers will have their own hardware, their own database etc that is
automatically maintained to the latest versions. With our technology
it is just as easy to maintain thousands customers with their
installation as a single one.

This design lets you ignore many of the common scaling problems that
normally consume much of your development resources. You can now develop apps more cost efficiently and spend more time on building great things. One of the goals for Jumpstarter is to lower the threshold for developers to build viable apps.

In order to get these properties we had to create a new way to deploy apps that
your app must adapt to. This does not necessarily mean a lot of
work, but there are a few things to consider as a developer.

<a name="apps"/>
## Building Apps on Jumpstarter

Much of our own internal terminology is leaked to the developers in
Jumpstarter, this document is about explaining the meaning and keep
you from falling into pits.

<a name="assembly"/>
### The Assembly

When you want to build a Jumpstarter application you need something
that can host your stack and code as you integrate. In Jumpstarter we
call this the assembly and creating one is your first step. The
assembly is basically is virtual machine that you have SSH and HTTP
access to. It will be turned off six hours after you start it but you
can just start it again at any time. You may have up to three
assemblies, if you need more contact us and describe what you want to
do and we can increase this.

The assembly can be used for many apps, if they share the same stack
it is highly recommended to build them all in the same one as it
reduces your required efforts to maintain your stacks.

Your changes in the assembly won't be automatically be pushed to your
customers, you can safely upload new code on and use a *test
instances* of your apps as you change them.

All assemblies run on one *core share*, if you need more for testing
please contact us and we will give you the needed resources.

<a name="snapshot"/>
### Snapshots

When the filesystem is modified in the assembly they wont appear in
the apps immediately. First we need a snapshot of the assembly. A
snapshot it is mostly just a snapshot of the code but it also requires
the *assembly configuration* to be valid, but we will get to that
later. Old snapshots that are not required by any app will be
automatically deleted.

<a name="app"/>
### App

Just having an assembly is not enough, it does not contain any of the
market information that is required to have an app in the
marketplace. Apps can be created inside the assembly view, there you
can name, tag line, price etc. In the same assembly you can have many
apps i.e. a WordPress app and a phpBB. Information about the assembly
is never leaked to the customers so they would never know.

When you are creating an app that is a derivate work of another app
you should create it as an extended app. This is part of our market
philosophy that lets your WordPress theme app be listed as a WordPress
app while highlighting how your product distinguishes itself from
other WordPress apps.

<a name="instance"/>
### Instance

In Jumpstarter we like to think of the concept of an *app* as
something that can be cloned into a an *instance*. This is the object
that the customer owns, in the mobile app world this would be the
installed version of the *app* in the customers device.

An instance is a much like an assembly, only that it can never modify
the code that runs on it. When it is created it has nothing in its
persistent data directory, so that is the first thing the *app* code
has to set up.

By default they are accessible by everyone over HTTP but only the
developer can access them using SSH.

Instances also define how much resources they have access to, most
*apps* will probably use the minimum, one *core share*. The customer
pays for the recurring costs of having the instance running and can
choose to use reserve more resources than the developer recommends for
their instance. By default users are not presented with these values.

Instances will generally only reboot when the user changes the app
settings or when we are updating our systems or when you have had a
*release* approved and released.

<a name="test"/>
### Test instance

When you integrate your app to Jumpstarter you probably want to try it
out and check the user experience, is when you want a test
instance. They will appear just as if you have subscribed to your own
app. Of course they are free however they follow the same rules as
assemblies, you can only have three and they are automatically
shutdown after six hours.

Test instances unlike regular instances can be set to always run the
latest snapshot of your assembly. When this is the case they will
reboot everytime you create a new snapshot.

<a name="fs"/>
### Inside the Jumpstarter Filesystem

The filesystem in the assembly is a standard Arch Linux installation
with a few quirks, you don’t have root access and most of it is
mounted as read only.

When adapting your code to run as a Jumpstarter app you have to follow
some filesystem conventions.

<a name="code"/>
### /app/code/

Simply where you put your app code. This is the part of the filesystem
that gets snapshotted, everything your app needs has to be
here. Inside the instances a snapshot of this path will be mounted as
read-only rather than the original read-write version available int
the assembly.

<a name="state"/>
### /app/state/

This is where the application can store persistent data, it is a ceph
RBD volume with high replication. It is very unlikely that we will
ever lose any of your customers data. We recommend the usage of file
backed databases here. In a new instance this directory will be empty
so the app has to set it up the first run.

In the case of an instance this data is owned by the customer and they
will have the means to extract it as it is represented on the disk,
this means you can’t put anything here that you don’t have the rights
to publish or parts of your application that should remain secret.

For Assemblies it behaves just the same as for instances, however
during testing you will have to clear the state directory to test the
initialization.

<a name="init"/><a name="daemons"/>
### /app/code/init

As we don’t tell you what stack to use we can't start it for you, so
we just execute the file at /app/code/init and you have to make sure
it starts everything you need for your app to run.

We have a small init system written in Node.js available that is easy
to configure and use right out of the box.

When executed it will read the daemon specification file at

    /app/code/daemons.json

The format of the file is a simple JSON structure:

    {
        "daemon1": {
            "pre_exec": ["/bin/echo", "several", "arguments"],
            "exec": ["/bin/bash", "-c" "\"nc, "-l", "8080", "<", "outofservice.html\""],
            "exit_signal": "SIGTERM"
        }
    }

You can specify a command that will run before the daemon is started,
useful for setting up /app/code/state/ and tmp directories. How the
daemon is executed and what signal that the init system shall send to
it when it is time to nicely shutdown. You can add as many daemons as
you want and they will be individually restarted if they crash.

<a name="config"/>
### /app/code/config.json

This is probably the most important Jumpstarter file to get right
because if it does not validate you can't snapshot your assembly and
the rules are very strict.

What can you can put here is extensively described on its own page
[config.json](config.json) put the problem is not what you can put but 
what you have to put here.

1.  You have to have at least one portal.

2.  When you put in settings you can't remove them or change them, you
    can only extend them. For example you can add more values in a
    select but not remove it. This means you have to be careful about
    what you add, we recommend trying all settings on a separate app
    before putting them in your published app.

3.  You can only add settings for an app-id that is already created.

<a name="env"/>
### /app/env.json

This is file is also extremely important, it is only present in
instances and it the only way your common code base can determine what
app this instance is supposed to run. It also contains information
about the customer and a shared secret that is used in the
authenticated portal system.

This file also contains the users chosen values for the
configurations.

All apps have to parse this file, but it will never change after the
viritual machine is started so you don't have to monitor it.

More information and the exact structure is available in the
[env.json](env.json)

<a name="techstack"/>
### Technology Stack and system stability

Because we don't want to break your apps and still be able to upgrade
our system we made the decision to not guarantee any software except
that we supply a working Linux-kernel. This means you can’t rely on
dynamic linking to the root-system, your apps must be self contained.

This is quite an inconvenience when developing apps, this is why we
supply statically linked binaries that have no dynamic library
dependencies.

    $ jumpstarter -Ssy

Will list all currently available technologies we have prepared, if
you need something else contact us at team@jumpstarter.io!

<a name="submit"/>
### Submit for review

The final step of getting your apps into the marketplace is creating a
release, submitting it and accepted.

You must add screenshots, icon and all the other fields for all apps
you plan to release.

The more information you provide us with about what you have built,
what components you've used etc. the easier the review will be for us
and the faster it will be accepted or rejected.

We prefer that you ask a lot of questions over having to reject any
release, if in doubt ask rather than just submit.

<a name="hardware"/>
### Hardware

Because the instances have dedicated hardware they cost a significant
amount to keep up. While we have a very efficient platform that we
host them on we can't give the same resources to all apps because the
need varies too much from app to app and user to user. Our solution to
the problem of minimizing wasted hardware and overpaying customers is
to let you, the developer, set a default reservation in all the
metrics we charge for. Then the user pays for it transparently, as
long as they are happy with the defaults they will get the exact same
price as you list.

| Resource           | Description |
|----------------------------|---------------------------------|
| Core share | Our computation and working memory hybrid unit, each core share is a 32th of a modern CPU with 192MB of physical RAM |
| Storage | The size of /app/state/, can only be extended by users. |
| Disk IO | Storage IO volume in size per month. |
| Internet IO | Internet IO volume in size per month. |

<a name="revshare"/>
### Revenue sharing

Knowing how much you will get per month from a subscription can be
calculated by taking the listed amount, subtracting the hosting cost
and then splitting it according to your revenue split ratio. This
means you have to set the price to account for lost income due to
hardware costs.