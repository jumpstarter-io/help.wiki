[[/images/logo-jumpstarter.jpg]]
<a name="apps"/>
## Building Apps on Jumpstarter

Welcome! Before you get started on your first app it’s important to understand the architecture of Jumpstarter and how to adapt your source code to take advantage of the technology. This does not necessarily mean a lot of work, but there are a few things to consider as a developer. The big difference in Jumpstarter versus building your own SaaS is that on Jumpstarter you can forget the large scale multi-user abstraction. All users will get their own reserved server instance of your application, they all use the same snapshot of your source code while their state is stored on their own server instance. You can push updates in real time to all users. Your source code is also protected, it can’t be viewed, edited or destroyed. This approach has many benefits, e.g. the complexity of building your application is significantly reduced, and your app will be scalable from start. We are determined that this will allow you to spend more time on building great usable apps.

**Important note:** Jumpstarter is not a developer tool. This means that it’s probably more effective to develop the application locally or at a general hosting service before you go through the process of adapting it to Jumpstarter.

###Development -> Review -> Live

[[/images/dev-process.png]]

The process of releasing or updating an app in the App Store can be simplified to three steps. The first step is to deploy the application which includes uploading the source code, taking a snapshot and prepare the app with descriptions, screenshots, icon and a price. Then you submit your release for review where the Jumpstarter Team will take a closer look on your app. Once it is approved you can select when to make it publicly available in the Jumpstarter App Store where users can find it and subscribe to it.

The same goes for releasing an update. First you make changes to your application and submit it for review. Once it’s approved you can push it to all users instantly.





<a name="assembly"/>
###Introducing Assembly, Snapshots, Apps and Instances

[[/images/building-blocks.png]]

To fully understand the process of building an app it’s important to grasp the different Jumpstarter building blocks.

**The Assembly**

This is your factory floor where all your application development takes place. It’s actually a virtual machine that you have SSH and HTTP access to. Here you install your technology stack and upload, write and maintain your code.

One Assembly can be used for many apps. This is great if you want to develop many apps that share the same technology stack or share a large part of the source code. If so it’s highly recommended to build all apps in the same Assembly as it reduces your required efforts to maintain your code base.

Your changes in the Assembly won't be automatically be pushed to your customers, you can safely upload or edit your code base. To test the code you can create test instances of your apps whenever you’ve made changes to it.

Important note: An Assembly will be turned off six hours after you start it but you can just start it again at any time. You may have up to two assemblies, if you need more than that you may contact us and describe what you want to do and we can increase the limit. All assemblies run on one core share. If you need more resources for testing please contact us and we will give you more resources.

<a name="snapshot"/>
**Snapshots**

As previously stated, when you make changes to your Assembly source code they will not appear immediately in your App or in your Test Instances. First you need to create a snapshot, which basically just is a snapshot of your current Assembly code base. In order to make a snapshot, your assembly needs to be stopped and your config.json must be existing and valid (but we will get to that later). Old snapshots that are no longer used by any app will be automatically deleted.

<a name="app"/>
**App**

An app is the end product of your work. Just having an assembly is not enough since it does not contain any of the market information that is required to publish it to the App Store. Apps can be created within the assembly in Jumpstarter. An App refers to a snapshot of your assembly, it has a name and contains marketplace information such as description, screenshots, icon, price etc.

<a name="instance"/>
**Instance**

In Jumpstarter we like to think of the concept of an app as something that can be cloned into an Instance. This is the object that the customer owns, in the mobile app world this would be the installed version of the app in the customers device.

An Instance is a much like an Assembly, but the difference is that it can never modify the code it runs since it’s using a read only snapshot of your Assembly. Once the Instance is created its persistent data directory `/app/state` (explained later) is empty.

By default all Instances are accessible by everyone over HTTP but only you as a developer can access them using SSH. Instances also defines how much hardware resources that should be reserved, most apps will probably use the minimum, one core share. The customer pays for the recurring costs of having the instance running and they can choose to add more resources than the developer recommends for their instance. By default users are not presented with these values.

Instances will generally only reboot when the user changes the app settings or when we are updating our systems or when you have had a new release approved and published.

<a name="test"/>
**Test instance**

When you integrate your app to Jumpstarter you probably want to try it out and check the user experience. This is when a Test Instance is handy. They will appear just as if you have subscribed to your own app but the big difference is that they are free. However they follow the same rules as assemblies, you can only have two and they are automatically shutdown after three hours.

Test instances unlike regular instances are set to always run the latest snapshot of your assembly. When you create a new snapshot of your assembly, all of its Test Instances will be rebooted and use that snapshot.

<a name="fs"/>
### Inside the Jumpstarter Filesystem

The filesystem in the assembly is a standard Arch Linux installation
with a few quirks, you don’t have root access and most of it is
mounted as read only.

When adapting your code to run as a Jumpstarter app you have to follow
some filesystem conventions.


| Path           | Description |
|----------------------------|---------------------------------|
| `/app/code/` <a name="code"/> | Simply where you put your app code. This is the part of the filesystem that gets snapshotted, everything your app needs has to be here. Inside the Instances a Snapshot of this path will be mounted as read-only rather than the original read-write version available in the Assembly. |
| `/app/state/` <a name="state"/> | This is where the application can store persistent data, it is a ceph RBD volume with high replication. It is very unlikely that we will ever lose any of your customers data. We recommend the usage of file backed databases here. In a new instance this directory will be empty so the app has to set it up the first run.<br/> This data is owned by the customer and they will have the means to extract it as it is represented on the disk, this means you can’t put anything here that you don’t have the rights to publish or parts of your application that should remain secret.<br/> For Assemblies it behaves just the same as for instances, however during testing you will have to clear the state directory to test the initialization.|




<a name="init"/><a name="daemons"/>
**Instance Init Script - /app/code/init**

On Jumpstarter you can decide yourself which technology stack to use. Since we don't know what you are using we can't start everything for you. To solve this, you can define all processes inside `/app/code/init` which will run everytime an Instance starts. This makes sure that everything you need for your app to run starts as it should.

To make things easier for you we have a small init system written in Node.js available on Github that is easy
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
**The App Settings file - /app/code/config.json**

This is probably the most important Jumpstarter file to get right
because if it does not validate you can't snapshot your assembly and
the rules are very strict.

What can you can put here is extensively described on its own page
[config.json](config.json). These conditions applies:

1.  You have to have at least one portal.

2.  Once you add a setting you can't remove them or change them, you
    can only extend them. For example you can add more values in a
    select but not remove it. This means you have to be careful about
    what you add, we recommend trying all settings on a separate app
    before putting them in your published app.

3.  You can only add settings for an app-id that is already created.

<a name="env"/>
**The App environment details - /app/env.json**

This is file is important, it's used in instances to automatically configure the application when it starts. It contains information about the customer, application and a shared secret that is used in the authenticated portal system. This file also contains the users chosen values for the configurations. It's also available in the assembly for testing with more basic set of information available.

All apps have to parse this file, but it will never change after the
viritual machine is started so you don't have to monitor it.

More information and the exact structure is available in the
[env.json](env.json)

<a name="techstack"/>
### Technology Stack and system stability

Because we don't want to break your apps and still be able to upgrade
our system we made the decision to not guarantee a working user space.
We guarantee that the Linux kernel is working, filesystems and sytem 
calls will always work. We do not currently guarantee any form of libc,
or other system call wrapping libraries.

This is quite an inconvenience when developing apps, this is why we
supply statically linked binaries that have no dynamic library
dependencies.

By using the command `jumpstart` you can install and update the available 
technology stacks. Read more about the [jumpstart command](jumpstart).

If you want to use something that is not available from `jumpstart` you can
compile it yourself and put it in your container. However it will not be
accepted in the review process if it is found to load any library not located
in /app/code. This can be achieved by statically linking in at least libc, or equivalent.
And making sure that the standard safe paths for libs, `/lib` `/usr/lib` etc are not
considered.

Since that is something you probably don't want to do you can also contact us at 
team@jumpstarter.io and we can look into providing it through `jumpstart`.

<a name="submit"/>
### Submit for review

The final step of getting your apps into the marketplace is creating a
release and submit it for review. Once it has been approved by the Jumpstarter Team you can choose when to publish it to the App Store.

Please read the [App Review Guidelines](App Review Guidelines).

The more information you provide about what you have built, what components you've used etc. the easier the review will be for us and the faster it will be accepted or rejected.

We prefer that you ask a lot of questions over having to reject any release, if in doubt ask rather than just submit.

<a name="hardware"/>
### Hardware

Because the instances have dedicated hardware they cost a significant amount to keep running. While we have a very efficient platform that we host them on we can't give the same resources to all apps because the need varies too much from app to app and user to user. Our solution to
the problem of minimizing wasted hardware and overpaying customers is
to let you, the developer, set a default reservation in all the
metrics we charge for. Then the user pays for it transparently, as
long as they are happy with the defaults they will get the exact same
price as your list price.

| Resource           | Description |
|----------------------------|---------------------------------|
| Core share | Our computation and working memory hybrid unit, each core share is a 32th of a modern CPU with 160MB of physical RAM |
| Storage | The size of /app/state/, can only be extended by users. |
| Disk IO | Storage IO volume in size per month. |
| Internet IO | Internet IO volume in size per month. |

<a name="revshare"/>
### Revenue sharing

On Jumpstarter all users pay a monthly fee for all their apps, a fee that is decided by you once you submit the app. In order for us to allow users to allocate more resources if they need and not affect either your share or ours, we first deduct the cost for the instance before we calculate the revenue share. We are only interested in covering the costs for the hosting, so we don't make any money there.

So, for every user that pays for your app we calculate your share like so: `(Monthly fee - cost for instance) * your share`

To make sure we give all users a grace period in case of e.g. insufficient funds on their card we will bundle and pay your share 30 days after we've collected the money from the users as long as the amount exceeds $100. The money will be paid with bank transfer to your bank account (IBAN number required).