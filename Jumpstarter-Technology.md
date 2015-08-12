##Technology - Under the hood

Jumpstarter is built on the premise to create an easy-to-use next generation hosting platform that is convenient, flexible, fast, scalable, reliable and cost-efficient. That is not done over night. We reached our goal by combining cutting edge technology with great hardware, based on two years of research and development. On top, we built a customized container infrastructure software in C (from the ground up) that makes it all connected and a web panel that our users can interact with. By doing so we are giving the power of the cloud to anyone.

Usually it takes hours (sometimes days) to setup and configure a cloud server for your web project. On top of that you also have to spend time and energy on making sure it's secure and maintained. With Jumpstarter you can set up a server in less than 1 second and from then on we will make sure the operating system is up to date, monitored and secure. This way you as a developer can focus on building great projects and forget about infrastructure. We are experts in cloud infrastructure so you don't have to be. Jumpstarter is perfect if you don't want to spend time and money or if you simply don't have the experience to set up a cloud yourself. Our secret ingredients are our custom built [Architecture](#architecture), [Container Abstraction](#container) and [File System](#filesystem).

Benefits:

* Faster start - Provisioned in 1 second
* Single instance
* Distributed filesystem that is durable and highly available
* Instant failover

Thanks to our next-generation technology we are able to offer the convenience of shared hosting and the quality of a VPS. We run our own cloud infrastructure and our data center is located in Sweden.

<a name="architecture" />
##Architecture

* **Load balancers** - Distributes load evenly between routing servers
* **Routing** - Our routing proxy keeps track on which hosting server the project is currently running and routes the traffic accordingly.
* **Hosting servers** - Computing unit where the project is running and serves the visitor.
* **File System** - The project's files is stored on a securely distributed and highly available file system. No matter on which hosting server the project is running it can always access it's own files from anywhere in the cluster.

<a name="container" />
#Container Abstraction

In the past two years the interest and usage of container-based solutions has grown rapidly. They represent a new approach to virtualization that is quickly becoming mainstream thanks to its clear advantages over previous architectures. Our team was able to forsee this development which gave Jumpstarter a head start.

The idea is to create lightweight partitioning within the Kernel of the operating system to achieve completely independent and isolated instances, the containers. RAM is allocated more efficiently because several containers can share a single machine and the same system kernel while maintaining isolation which also allows them to start instantly. Performance is improved since only one operating system takes care of the hardware calls.

The bottom line is that Jumpstarter will keep the operating system up to date for you, so you can focus on your code and content. All your sites gets their own container with the following benefits:

* Efficient and secure.
* A very high level of security and performance.
* Containers isolate applications from each other and the underlying infrastructure while providing an added layer of protection for the application.
* Jumpstarter containers spin up and down in seconds making it easy to scale at any time by allocating more resources during peaks.


We are actively following the development of the [Open Container Initiative](https://www.opencontainers.org/).

<a name="filesystem" />
#File System

Your files and database is stored in a Ceph cluster. Ceph is a distributed object storage system. We are leveraging its block device capability to give each site reliable storage. All your data is stored with three replicas across our cluster to minimize risk of data loss and downtime.

#Security, maintenance and monitoring

Every project is assigned their own secure and isolated container on a virtual server inside the Jumpstarter cluster. A site can't affect or access other sites within the infrastructure, simply because we don't store any information about the cluster on the hosting servers. This design is implemented to ensure reliability and to prevent back doors.

We automatically update the operating system when a security update is available and when stable releases are available. However, we will not update the technology stack in your existing projects if it threatens compatibility with your code. You can update the technolgy stack yourself by using our jumpstart package manager.

Our internal logging system keeps track of the status of the cluster and all the projects in real time. It makes sure that the cluster is well balanced and that every site gets the resources guaranteed. If not, directed allocation occurs automatically and the site is moved to a server with enough available capacity. This happens without downtime and require no configuration from the user. When more servers is needed in the cluster (in any layer), our cloud software sets up more. Our logging systems allow us to stay proactive and we will get notified if something unusual happens, 24 hours a day and seven days a week.

##Technology Stacks

We currently support PHP and SQLite.

**PHP and MySQL**

All projects come with the latest release of nginx, php, SQLite.
