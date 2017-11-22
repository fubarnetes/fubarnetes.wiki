Fubarnetes consists of the following components:

* **[[overlord]]** is a process supervisor daemon.  
  It runs programs, restarts and/or kills them if necessary and keeps track of their standard input/output.
* **[[nydus]]** is a torrent-like distributed _resource_ management tool.  
  It is used to share disk images, files, and other block storage assets redundantly in the cluster.
  * It keeps resource descriptors in a distributed hash table. These are used to keep track of which _resources_ are available on which host.
  * It keeps track of dedicated storage pools on each host
  * It distributes resources among the hosts in the cluster according to their required redundancy level while keeping the used storage space as even as possible among storage pools.
  * It keeps a reference list for resources. While resources must be stored on hosts that use them, they are only stored on other hosts for redundancy purposes. Once a resource is in-use by sufficient hosts, a host storing it for redundancy may delete it to to free up space.
* **[[hatchery]]** is an incremental build system.
  * It uses a set of _blueprints_ to build a number of intermediate incremental _layers_.
  * _Layers_ can be applied on top of each other. Each _layer_ is exported as a resource via **nydus**.
  * A _stack_ of _layers_ can be assembled to an _artifact_, e.g. a disk image, that is then exported as a resource via **nydus**.
  * It exposes all _artifacts_ and _layers_ it possesses the _blueprints_ necessary to build as virtual resources via **nydus** and builds them on request.