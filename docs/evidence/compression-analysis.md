# Evidence: Analyse Ceph compression in the ODF clone efficiency test

| Statement | Source |
|---|---|
| Counters `compress_under_bytes` and `compress_bytes_used` | `03-measure-storage.sh`, `ceph df detail --format json` |
| Progression table and 50% ratio | Original page; results of the 100-clone run (`results/summary.csv`, not in the repository) |
| Compression saved 10.76 GB of 524 GB stored (about 2%) | Arithmetic from the progression table |
| Thin provisioning 1,496 GB, CoW 474 GB | Original page; 2,020 GB minus 524 GB stored; the 474 GB derivation is not shown in the source (gap) |
| Removed: the cumulative "unique data" column (50 GB, 39 GB) | It contradicted the 524 GB stored figure, which already includes CoW sharing |
| Removed: "5:1 or better" for logs and the forecast of higher ratios in production | No source; replaced with a plain statement |
