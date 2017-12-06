[Least Load](https://plugins.jenkins.io/leastload)

This plugin overrides the default Load Balancer behavior and assigns jobs to nodes with the least load.

插件改写了jenkins默认的负载均衡，并且把任务分配到负载最小的nodes结点上

By default Jenkins tries to allocate a jobs to the last node is was executed on. This can result in nodes being left idle while other nodes are overloaded. This plugin overrides the default behavior and assigns jobs to nodes with the least load. The least load is defined as a node that is idle or the one with the most available executors.

默认的会把jobs任务分配到最近执行过的节点上，这就导致一些nodes累死累活的，而另一些nodes却几乎始终空闲着。
Least Load插件改写了jenkins默认的负载均衡，并且把任务分配到负载最小的nodes结点上。
这里的最小负载就是说node节点是空闲的，或者这个节点上又相对较多空闲可执行者。
