[[/images/logo-jumpstarter.jpg]]
<a name="apps"></a>
## Building Apps on Jumpstarter

Welcome! Before you get started on your first app it’s important to understand the architecture of Jumpstarter and how to adapt your source code to take advantage of the technology. This does not necessarily mean a lot of work, but there are a few things to consider as a developer. The big difference in Jumpstarter versus building your own SaaS is that on Jumpstarter you can forget the large scale multi-user abstraction. All users will get their own reserved server instance of your application, they all use the same snapshot of your source code while their state is stored on their own server instance. You can push updates in real time to all users. Your source code is also protected, it can’t be viewed, edited or destroyed. This approach has many benefits, e.g. the complexity of building your application is significantly reduced, and your app will be scalable from start. We are determined that this will allow you to spend more time on building great usable apps.

**Important note:** Jumpstarter is not designed to be a developer tool. This means that it’s probably more effective to develop the application locally or at a general hosting service before you go through the process of adapting it to Jumpstarter.

<a name="assembly"></a>
###Introducing Assembly, Snapshots and Instances

[[/images/building-blocks.png]]

To fully understand the process of building an app it’s important to grasp the different Jumpstarter building blocks.

<a name="app"></a>
**App**

An app is the end product of your work. When you create a new app you can add information such as title, description, icon and price. As a developer you decide if the app should be published or not. When the app is published it is visible and available for purchase in your developer profile. You can always decide to unpublish a published app.

The App consists of containers that comes in two forms to help you with development and maintenance; Assembly and Instances. To control what version of the code your containers are using you create and select snapshots.

**The Assembly**

Each App has one Assembly. This is your factory floor where all your application development takes place. It’s actually a virtual machine that you have SSH and HTTP access to. Here you install your technology stack and upload, write and maintain your code.

Your changes in the Assembly won't be automatically be pushed to your customers, you can safely upload or edit your code base. To test the code you can create a snapshot and create a new test instance of your app whenever you’ve made changes to it.

Important note: An Assembly will be turned off six hours after you start it but you can just start it again at any time. You may have up to 16 assemblies, if you need more than that you may contact us and describe what you want to do and we can increase the limit. All assemblies run on one core share. If you need more resources for testing please contact us and we will give you more resources.

<a name="snapshot"></a>
**Snapshots**

As previously stated, when you make changes to your Assembly source code they will not appear immediately in the App's Instances. First you need to create a snapshot, which basically just is a snapshot of the current code base in your Assembly. Old snapshots that are no longer used by any instance will be automatically deleted. One snapshot per assembly can be marked as "Default Snapshot" and when that happens all instances that are set to use the "Default Snapshot" will automatically be restarted and updated.

<a name="instance"></a>
**Instance**

In Jumpstarter we like to think of the concept of an app as something that can be cloned into an Instance. This is the object that the customer owns, in the mobile app world this would be the installed version of the app in the customers device.

An Instance is a much like an Assembly, but the difference is that it can never modify the code it runs since it’s using a read only snapshot of your Assembly. Once the Instance is created its persistent data directory `/app/state` (explained later) is empty.

By default all Instances are accessible by everyone over HTTP but only you as a developer can access them using SSH. Instances also defines how much hardware resources that should be reserved, most apps will probably use the minimum, one core share. The customer pays for the recurring costs of having the instance running and they can choose to add more resources than the developer recommends for their instance. By default users are not presented with these values.

Instances will generally only reboot where we are performing maintenance tasks or when you decide to change its snapshot, however it can be rebooted at any time and should be built for that.

<a name="test"></a>
**Test instance**

When you integrate your app to Jumpstarter you probably want to try it out and check the user experience. This is when a Test Instance is handy. They will appear just as if you have subscribed to your own app but the big difference is that they are free. However, you can only have 16 in total and they are automatically shutdown after three hour s.

As a developer you decide what snapshot the test instance should run. You have the control to set a different snapshot for every test instance. If you tell the instance to use the "Default snapshot" they will automatically restart and update when you flag another snapshot as default.

<a name="test"></a>
**Commercial instance**

For every user that starts a trial or buys your app Jumpstarter will start a Commercial instance for them with the Default snapshot.

As a developer you decide what snapshot the Commercial instance should run. While most of the time you will probably run the Default snapshot you still have the control to set a different snapshot for every instance. This is great for test purposes since you can test on one commercial instance to see that everything works before you push the update to everyone.

<a name="recipes"></a>
### Recipes and the Jumpstarter Console

To make it easier for you as a developer to deploy your code, Jumpstarter provides you with a powerful concept called `recipes`. What recipes do is that they let you define how your app should be deployed in a deterministic way so that each revision of the app is reproducible. In other words, just like cooking, you let the assembly follow a recipe for how your app is deployed.

Paired with the recipe approach is our tool `Jumpstarter Console` or `jsc` for short. The tool is written for uploading your recipes and performing deployment tasks. For more information about recipes and jsc see [here](Creating-your-first-App-on-Jumpstarter#Development).

<a name="fs"></a>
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


<a name="init"></a><a name="daemons"></a>
**Instance Init Script - /app/code/init**

On Jumpstarter you can decide yourself which technology stack to use. Since we don't know what you are using we can't start everything for you. To solve this, you can define all processes inside `/app/code/init` which will run every time an Instance starts. This makes sure that everything you need for your app to run starts as it should.

TO make things easier for you we have a small init system written in Node.js available on Github in our [js-init repository](https://github.com/jumpstarter-io/js-init). Is is easy to configure and use right out of the box.

<a name="techstack"></a>
### Technology Stack and system stability

Because we don't want to break your apps and still be able to upgrade our system we made the decision to not guarantee a working user space. We guarantee that the Linux kernel is working, filesystems and sytem calls will always work. We do not currently guarantee any form of libc,
or other system call wrapping libraries.

By using the command `jumpstart` you can install and update the available technology stacks. Read more about the [jumpstart command](jumpstart).

If you want to use something that is not available from `jumpstart` you can
compile it yourself and put it in your container.This can be achieved by statically linking in at least libc, or equivalent. And making sure that the standard safe paths for libs, `/lib` `/usr/lib` etc are not considered. Since that is something you probably don't want to do it's better if you contact us at team@jumpstarter.io and we can look into providing it through `jumpstart` instead.

<a name="submit"></a>
### Publish your App

When you feel ready and you have tested your app thoroughly then you can publish your app and make it available to the world. When the app is published it is visible and available for purchase in your developer profile. You can always decide to unpublish a published app.

Jumpstarter does not guarantee any quality checks or screen applications or developers. The platform is open to anyone that wants to develop web applications. We prefer that you ask a lot of questions and ask for advice before you publish your app.

We have also gathered a few guidelines, please read them here [Publish an app on Jumpstarter](Publish an app on Jumpstarter).

<a name="hardware"></a>
### Hardware

Because the instances have dedicated hardware they cost a significant amount to keep running. While we have a very efficient platform that we host them on we can't give the same resources to all apps because the need varies too much from app to app and user to user. 

Our solution to the problem of minimizing wasted hardware and overpaying customers is to let you, the developer, come up with an appropriate default reservation size for your app. This means that you set the baseline for how much resources your app need to be functional. We are working on letting users upgrade their subscription when and if they feel like it. If the user feels that the baseline resources are enough for their usage they will pay your list price, otherwise they will pay list price plus the cost of extra resources. 

These are the resources that you are able to specify for your app:

| Resource           | Description |
|----------------------------|---------------------------------|
| Core share | Our computation and working memory hybrid unit, each core share is a 32th of a modern CPU with 160MB of physical RAM |
| Storage | The size of /app/state/. This can only be increased. |
| Disk IO | Storage IO volume in size per month. |
| Internet IO | Internet IO volume in size per month. |

Currently it's not possible to specify your application requirements in the developer panel but it's in the pipeline and will be deployed shortly.


<a name="revshare"></a>
### Revenue sharing

On Jumpstarter all users pay a monthly fee for all their apps, a fee that is decided by you as a developer. In order for us to allow users to allocate more resources if they need and not affect either your share or ours, we first deduct the hardware cost for the instance before we calculate the revenue share. We are only interested in covering the costs for the hosting, so we don't make any money there.

So, for every user that pays for your app we calculate your share like so: `(Monthly app price - Baseline hardware cost) * Your share`

To make sure we give all users a grace period in case of e.g. insufficient funds on their card we will bundle and pay your share 30 days after we've collected the money from the users as long as the amount exceeds $100. The money will be paid with bank transfer to your bank account (IBAN number required).
