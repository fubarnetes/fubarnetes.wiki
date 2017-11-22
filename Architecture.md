Fubarnetes consists of the following components:

* **[[overlord]]** is a process supervisor daemon.  
  It runs programs, restarts and/or kills them if necessary and keeps track of their standard input/output.
* **[[nydus]]** is a torrent-like distributed _resource_ management tool.
* **[[hatchery]]** is an incremental build system.
  * It uses a set of _blueprints_ to build a number of intermediate incremental _layers_.
  * _Layers_ can be applied on top of each other. Each _layer_ is exported as a resource via **nydus**.
  * A _stack_ of _layers_ can be assembled to an _artifact_, e.g. a disk image, that is then exported as a resource via **nydus**.
  * It exposes all _artifacts_ and _layers_ it possesses the _blueprints_ necessary to build as virtual resources via **nydus** and builds them on request.