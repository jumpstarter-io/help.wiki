Read more about the team and our history on our [Team page][team].

##Technology - Under the hood
Jumpstarter is built on the premise to create an easy-to-use next generation hosting platform that is fast, scalable, reliable and cost-efficient. That is not done over night. We reached our goal by combining cutting edge technology with great hardware, based on two years of research and development. On top, we built a customized cloud infrastructure software in C (from the ground up) that makes it all connected and a web client that our users can interact with. By doing so we are giving the power of the cloud to anyone.

Usually it takes hours (sometimes days) to setup and configure a cloud server for your web project. On top of that you also have to spend time and energy on making sure it's secure and maintained. With Jumpstarter you can set up a server in less than 1 second and from then on we will make sure the operating system and technology stack is up to date, monitored and secure. This way you as a developer can focus on building great projects and forget about infrastructure. We are experts in cloud infrastructure so you don't have to be. Jumpstarter is perfect if you don't want to spend time and money or if you simply don't have the experience to set up a cloud yourself. Our secret ingredients are our custom built [Architecture](#architecture) and [File System](#filesystem).

Benefits:
* Single instance
* Distributed filesystem that is durable and highly available
* Instant failover
* Vertical Autoscaling

We run our cloud infrastructure on top of Amazon AWS and our data center is located in Ireland.

<a name="architecture" />
##Architecture

[![IMAGE ALT TEXT HERE](https://raw.github.com/wiki/jumpstarter-io/api/images/architecture.png)](https://raw.github.com/wiki/jumpstarter-io/api/images/architecture.png)

This image shows a simplified version of our architecture and different roles.

**Load balancers** - Distributes load evenly over our routing layers 
**Routing** - Our routing proxy keeps track on what hosting server the project is currently running and routes the traffic inside our cluster.
**Hosting servers** - Where the project is currently running.
**File System** - The project's files is stored on a securely distributed and highly available file system. No matter on which hosting server the project is running it can access it's own files.

<a name="filesystem" />
#File System

* Distributed filesystem that is durable and highly available
* Push updates
* CEPH. Redundant over 3 availability zones.

#Security, monitoring and maintenance
We always automatically update the technology stack and the operating system when a security update (minor) is available and when stable releases are available. However, we will not update the technology stack (major) in your existing projects if it threatens compatibility with your code.

Monitoring - pro active.

##Technology Stacks
We currently support PHP and MySQL but we will add more as soon as possible.

**PHP and MySQL**
All projects come with the latest release of nginx, php, mariadb. Check out our [php.ini](http://phpini.onjumpstarter.io/) for more in depth information.

[team]:http://jumpstarter.io/team