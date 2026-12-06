# Evidence: Trace how ODF distributes a cloned VM disk across nodes

| Statement | Source |
|---|---|
| 3 nodes, 24 OSDs, 8 per node, 100 cloned VMs | Output of `show-node-distribution.sh` quoted in the original page |
| One disk is 4 MiB objects spread over every node | Output of `show-vm-placement.sh` quoted in the page; [Ceph placement groups](https://docs.ceph.com/en/latest/rados/operations/placement-groups/) |
| 20 GiB disk uses 5.20 GiB (26%) | Same output |
| CRUSH places replicas on different hosts | [Ceph CRUSH maps](https://docs.ceph.com/en/latest/rados/operations/crush-map/); the replica count in the diagram label is not stated (page text says "replicas") |
| 5.20 GiB is unique to the traced clone | `show-vm-placement.sh` takes `used_size` from `rbd du` of the clone image and prints "Only X is unique to this VM"; the page's pool-activity text says the output came from the drift phase |
