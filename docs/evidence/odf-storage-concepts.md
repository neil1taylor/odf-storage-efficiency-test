# Evidence: Map VMware vSAN concepts to ODF storage on OpenShift

| Statement | Source |
|---|---|
| Concept mapping tables | Original page; an approximate mapping for orientation, not tested |
| Erasure coding chunk counts and overhead | [Ceph erasure coding](https://docs.ceph.com/en/latest/rados/operations/erasure-code/) |
| vSAN stripe and component sizes | Original page, vSAN side not cited (gap) |
| Aggressive and passive compression modes | [Ceph BlueStore configuration](https://docs.ceph.com/en/latest/rados/configuration/bluestore-config-ref/) |
| Example pool and StorageClass YAML | Original page; not applied to a cluster in this rewrite (gap) |
| Removed: "Recommendations" (use 2 or 3 replicas, enable compression, use aggressive mode) | Opinion without a vendor link; replaced by "Design trade-offs" stated as facts |
