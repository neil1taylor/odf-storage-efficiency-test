---
layout: default
title: Measure VM clone storage efficiency on ODF and compare it
---

# Measure VM clone storage efficiency on ODF and compare it

A test harness measures how OpenShift Data Foundation stores 100 cloned VMs as they drift from a golden image, and compares it with VMware linked clones.

![The harness builds a golden image, makes 100 clones, writes drift and produces an efficiency report](images/index.drawio.svg)

[Download the diagram](images/index.drawio.svg) (SVG with the editable draw.io source embedded). Scripts 02, 04 and 05 run in order inside the cluster, and script 06 reads the results.

1. Golden image. 2. Clones. 3. Drift. 4. Report.


## Terms used in this page

- **ODF**: OpenShift Data Foundation. Red Hat's storage for OpenShift, built on Ceph.
- **Ceph RBD**: RADOS Block Device. The Ceph block volume that backs each VM disk.
- **CoW**: copy-on-write. A clone shares data with its source and stores only the blocks it changes.
- **Golden image**: the template VM disk that the clones copy.
- **Drift**: unique data each clone writes after cloning.

## Pages in reading order

1. [Compare linked clones on VMware, ODF and IBM Cloud storage](clone-comparison.html): how each platform makes a clone and what it costs in storage.
2. [Map VMware vSAN concepts to ODF storage on OpenShift](odf-storage-concepts.html): ODF terms for readers who know vSAN.
3. [Trace how ODF distributes a cloned VM disk across nodes](storage-distribution.html): where the data of a cloned VM sits in a 3-node cluster.
4. [Analyse Ceph compression in the ODF clone efficiency test](compression-analysis.html): what the compression chart shows and what the three savings layers contribute.

## Example report

- [Storage efficiency report](example_report.html): output from a 100-clone test run.

## Next steps

Read the first page, then run the harness from the [odf-storage-efficiency-test repository](https://github.com/neil1taylor/odf-storage-efficiency-test), whose README lists the prerequisites and the scripts in run order.
