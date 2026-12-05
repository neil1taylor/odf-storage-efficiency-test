# Evidence: Compare linked clones on VMware, ODF and IBM Cloud storage

| Statement | Source |
|---|---|
| VMware linked clones use a snapshot base disk and a delta disk | Original page text; vendor behaviour, not tested in this repository |
| ODF CSI clone creates an RBD snapshot and a CoW child image | Original page text; [Ceph RBD layering](https://docs.ceph.com/en/latest/rbd/rbd-snapshot/); `03-measure-storage.sh` records clone parents |
| `cdi.kubevirt.io/cloneType` is `csi-clone` or `copy` | Original page text; harness reads it in `03-measure-storage.sh`; [CDI clone doc](https://github.com/kubevirt/containerized-data-importer/blob/main/doc/clone-datavolume.md) |
| VPC Block CSI driver has no CSI volume clone; snapshot restore is a full copy | Original page text; not re-checked against current IBM docs in this rewrite (gap) |
| VPC Block volumes cannot attach to bare metal workers | [IBM Bare Metal Server FAQ](https://cloud.ibm.com/docs/vpc?topic=vpc-bare-metal-server-faq), cited in original |
| FlashCopy is CoW and exposed through `block.csi.ibm.com` | Original page text; not tested here (gap) |
| "About 0% efficiency gain" on VPC storage | Derived from the full-copy statement; the harness was not run on VPC storage (gap) |
| Removed: VMware recommendation to limit chain depth | No source link; replaced by a plain statement |
