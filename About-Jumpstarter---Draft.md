Read more about the team and our history on our [Team page][team].

##Technology - Under the hood
Jumpstarter is built on the premise to create an easy-to-use next generation hosting platform that is fast, scalable, reliable and cost-efficient. That is not done over night. We reached our goal by combining cutting edge technology with great hardware, based on two years of research and development. On top, we built a customized cloud infrastructure software in C (from the ground up) that makes it all connected and a web client that our users can interact with. By doing so we are giving the power of the cloud to anyone.

Usually it takes hours (sometimes days) to setup and configure a cloud server for your web project. On top of that you also have to spend time and energy on making sure it's secure and maintained. With Jumpstarter you can set up a server in less than 1 second and from then on we will make sure the operating system and technology stack is up to date, monitored and secure. This way you as a developer can focus on building great projects and forget about infrastructure. We are experts in cloud infrastructure so you don't have to be. Jumpstarter is perfect if you don't want to spend time and money or if you simply don't have the experience to set up a cloud yourself. Our secret ingredients are our custom built [Architecture](#architecture) and [File System](#filesystem).

Benefits:
* Single instance
* Distributed filesystem that is durable and highly available
* Instant failover
* Vertical Autoscaling
* Instantly push updates to all projects

We run our cloud infrastructure on top of Amazon AWS and our data center is located in Ireland.

<a name="architecture" />
##Architecture

![Jumpstarter Architecture](https://raw.github.com/wiki/jumpstarter-io/help/images/architecture.png)

This image shows a simplified version of our architecture

* **Load balancers** - Distributes load evenly between routing servers
* **Routing** - Our routing proxy keeps track on which hosting server the project is currently running and routes the traffic accordingly.
* **Hosting servers** - Computing unit where the project is running and serves the visitor.
* **File System** - The project's files is stored on a securely distributed and highly available file system. No matter on which hosting server the project is running it can always access it's own files from anywhere in the cluster.

<a name="filesystem" />
#File System

Your files and database is stored in a Ceph cluster. Ceph is a distributed object storage system. We are leveraging its block device capability to give each project three disks with 10GB storage capacity, one each for DB, www and local files (/home, /var/log and /var/run). All your data is replicated across three availability zones to minimize risk of data loss and downtime.

It is possible to take snapshots of you projects* in case you regret an update and want to revert changes quickly. The cloning ability allows you to quickly make a copy of your project to make changes or use it as a base for a completely new project.

\* upcoming feature

#Security, maintenance and monitoring

Every project is assigned their own secure and isolated virtual server inside the Jumpstarter cluster. A project can't affect or access other projects within the infrastructure, simply because we don't store any information about the cluster on the hosting servers. This design is implemented to ensure reliability and to prevent back doors.

We automatically update the technology stacks and the operating system when a security update (minor) is available and when stable releases are available. However, we will not update the technology stack (major) in your existing projects if it threatens compatibility with your code.

Our internal logging system keeps track of the status of the cluster and all the projects in real time. It makes sure that the cluster is well balanced and that every project gets the resources it needs. If not, directed allocation occurs automatically and the project is moved to a larger server with enough available capacity. This happens without downtime and require no configuration from the user. When more servers is needed in the cluster (in any layer), our cloud software sets up more. Our logging systems allow us to stay proactive and we will get notified if something unusual happens, 24 hours a day and seven days a week.

##Technology Stacks
We currently support PHP and MySQL but we will add more as soon as possible.

**PHP and MySQL**
All projects come with the latest release of nginx, php, mariadb. Check out our [php.ini](http://phpini.onjumpstarter.io/) for more in depth information.

[team]:http://jumpstarter.io/team