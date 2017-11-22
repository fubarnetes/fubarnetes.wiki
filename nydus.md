# nydus
is a torrent-like distributed _resource_ management tool.

## High level overview

It is used to share disk images, files, and other block storage assets redundantly in the cluster.
  * It keeps resource descriptors in a distributed hash table. These are used to keep track of which _resources_ are available on which host.
  * It keeps track of dedicated storage pools on each host
  * It distributes resources among the hosts in the cluster according to their required redundancy level while keeping the used storage space as even as possible among storage pools.
  * It keeps a reference list for resources. While resources must be stored on hosts that use them, they are only stored on other hosts for redundancy purposes. Once a resource is in-use by sufficient hosts, a host storing it for redundancy may delete it to to free up space.

## Resources
Resources are endpoints implementing an API. Each resource is described by a resource descriptor. Resources implement one of the following interfaces:
* Block storage // backed by [[hatchery]]
* (list is not complete)

## Resource descriptor
Resource descriptors are distributed among nodes in a cluster using the [raft consensus protocol](https://raft.github.io/)