## Introduction

### What is Jumpstarter?
Jumpstarter is a next-generation hosting platform which makes it super fast and really easy to create and launch websites. It’s based on an entirely reinvented file system technology, making the platform extremely fast, highly scalable and easy to use.

Jumpstarter uses innovative technology to provide a user experience that is frictionless and offers multiple benefits over traditional hosting. Benefits are:
* Faster to start.
* Doesn’t require building and maintaining automatic deploy scripts.
* No errors when automatic deploy fails.
* No hassle from dealing with operating systems, all configuration files you need to change can be modified through our helpful interface.
* Impossible to break the platform, only your own files are writable.
* No need to spend time writing a distributed application.
* The cluster adapts to give your application more resources when you need it. Will transparently move your application to more capable hardware during traffic spikes without interruption.

## The Jumpstarter Technology
### Our Core
The core of Jumpstarter consists of three layers. The real time Routing layer transfers the traffic to the right destination with minimal interruption. The hosting layer is responsible for starting completely isolated containers for each project that is launched on Jumpstarter and the Storage layer is built to assure that your data stays safe using replication and durability.

### The Single State Model
At the core of JS is the single state model, your running application state is not distributed so you don’t have to worry about automated deploys that could fail or adapting your application logic to the infrastructure and special clustered database solutions. Instead the layers themselves dynamically adapt to the needs of the individual projects.

### Peak Protection
Jumpstarter uses a mechanism that tracks if projects are overloaded. When this happens our cloud will instantly react by automatically taking intelligent decisions that changes the allocation, for example by moving the project to servers with more available capacity. Switching servers is usually associated with running deploy scripts and minutes of downtime. On Jumpstarter it will all happen without disruption, since we can spin up new projects lightning fast.
Another core innovation that makes Jumpstarter unique is a fair queuing system that prevents your site from being overloaded with parallel requests. It means that your users won’t get error messages and your site will not become unresponsive.