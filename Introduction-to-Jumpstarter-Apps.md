[[/images/logo-jumpstarter.jpg]]
<a name="techstack"></a>
### Technology Stack and system stability

Because we don't want to break your apps and still be able to upgrade our system we made the decision to not guarantee a working user space. We guarantee that the Linux kernel is working, filesystems and sytem calls will always work. We do not currently guarantee any form of libc,
or other system call wrapping libraries.

By using the command `jumpstart` you can install and update the available technology stacks. Read more about the [jumpstart command](jumpstart).

If you want to use something that is not available from `jumpstart` you can
compile it yourself and put it in your container. This can be achieved by statically linking in at least libc, or equivalent. And making sure that the standard safe paths for libs, `/lib` `/usr/lib` etc are not considered. Since that is something you probably don't want to do it's better if you contact us at team@jumpstarter.io and we can look into providing it through `jumpstart` instead.

<a name="hardware"></a>
### Hardware

Because the instances have dedicated hardware they cost a significant amount to keep running. While we have a very efficient platform that we host them on we can't give the same resources to all apps because the need varies too much from app to app and user to user. 

Our solution to the problem of minimizing wasted hardware and overpaying customers is to let you, in conversation with us, come up with an appropriate default reservation size for your app. This means that you can define the baseline for how much resources your app need to be functional. If the users feel that the basic plan isn't enough they can always upgrade to a bigger plan with more resources later on.

These are the resources that are available for each app:

| Resource           | Description |
|----------------------------|---------------------------------|
| Core share | Our computation and working memory hybrid unit, each core share is a 32th of a modern CPU with 160MB of physical RAM |
| Storage | The size of /app/state/. This can only be increased. |
| Disk IO | Storage IO volume in size per month. |
| Internet IO | Internet IO volume in size per month. |


<a name="revshare"></a>
### Licence fee and Revenue sharing

On Jumpstarter all users pay a monthly fee for all their apps, a fee that is determined by the cost of the hardware reservation for the app and also a licence fee that is decided by you as the developer. The licence fee can be set to anything from $0 to $999 usd (whole dollars only).

Each month we charge the user for the full cost of the app (plan cost + licence fee) and then reserve the licence fee for you to be paid at a later date. For instance if the plan price is $7 and the licence fee is $2, we'll charge the user $9 and reserve (licence fee * rev share) for you. Currently the revenue share is set to be 100% for the developer, which means that in this scenario you'd get $2.

To make sure we give all users a grace period in case of e.g. insufficient funds on their card we will bundle and pay your share 30 days after we've collected the money from the users as long as the amount exceeds $100. The money will be paid with bank transfer to your bank account (IBAN number required).

