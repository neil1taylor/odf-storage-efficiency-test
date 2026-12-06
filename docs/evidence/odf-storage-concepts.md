# Evidence: Map VMware vSAN concepts to ODF storage on OpenShift

| Statement | Source |
|---|---|
| Concept mapping tables | Original page; an approximate mapping for orientation, not tested |
| Erasure coding chunk counts and overhead | [Ceph erasure coding](https://docs.ceph.com/en/latest/rados/operations/erasure-code/) |
| vSAN stripe and component sizes | Original page, vSAN side not cited (gap) |
| Aggressive and passive compression modes | [Ceph BlueStore configuration](https://docs.ceph.com/en/latest/rados/configuration/bluestore-config-ref/) |
| Example pool and StorageClass YAML | Original page; not applied to a cluster in this rewrite (gap) |
| Removed: "Recommendations" (use 2 or 3 replicas, enable compression, use aggressive mode) | Opinion without a vendor link; replaced by "Design trade-offs" stated as facts |
| ODF default pool has 3 replicas; 2 replicas only for an additional pool | [Red Hat ODF: Scaling storage](https://docs.redhat.com/en/documentation/red_hat_openshift_data_foundation/4.21/html-single/scaling_storage/scaling_storage), found 2026-12-06 through a search summary; not read in full, so a gap until quoted |
| Harness pool `nrt-2` has 2 replicas | `01-setup.sh` reads `ceph osd pool get $CEPH_POOL size`; 512 PG replicas over 24 OSDs in the storage-distribution output fits 256 PGs at size 2 |
