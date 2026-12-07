# ODF Storage Efficiency Test

This repository holds a set of shell scripts that measure how OpenShift Data Foundation (ODF) stores cloned virtual machines (VMs), and five pages that explain the method and the results. The scripts create a golden VM image, clone it to many VMs, write unique data into each clone to simulate drift, and report the storage that Ceph really uses at each stage against what full copies would use. The pages compare ODF copy-on-write clones with VMware linked clones and with IBM Cloud storage.

This is not an IBM product and it is not IBM documentation. It is the work of one author.

## Terms used in this page

- **ODF:** OpenShift Data Foundation, Red Hat storage for OpenShift, built on Ceph.
- **Ceph RBD:** the Ceph block volume that backs each VM disk.
- **Copy-on-write (CoW) clone:** a clone that shares data with its source and stores only the blocks it changes.
- **Golden image:** the template VM disk that the clones copy.
- **Drift:** unique data that each clone writes after cloning.

## Status

- The scripts were run on one lab cluster: Red Hat OpenShift on IBM Cloud with ODF 4.19, three bare metal workers and 24 disks. The test cloned a 20 GB Fedora Cloud disk to 100 VMs. The page `docs/example_report.html` is the report from that run.
- The result is one measurement on one cluster. Run the scripts on your own cluster before you rely on a number.
- The scripts need a Ceph RBD StorageClass that supports CSI clones. Check this first, as the Validating Clone Type step below shows.

## Requirements

| Requirement | Notes |
|---|---|
| `oc` command-line tool | Signed in to the cluster with an account that can create namespaces, VMs and DataVolumes |
| ODF | With a Ceph RBD StorageClass |
| OpenShift Virtualization | The `kubevirt.io/v1` API must be available |
| Containerized Data Importer (CDI) | Included with OpenShift Virtualization |
| `python3` and `bc` | Used for the report and for arithmetic |

The scripts create a namespace and many VMs, so they use real cluster storage and time. Delete the test resources when you finish with `07-cleanup.sh`.

## Use

```bash
git clone https://github.com/commsology/odf-storage-efficiency-test.git
cd odf-storage-efficiency-test
vi 00-config.sh        # StorageClass, Ceph pool, image URL, clone count
./01-setup.sh          # checks the prerequisites and deploys the Ceph toolbox
./02-create-golden-image.sh
./04-clone-vms.sh      # default: 100 clones in batches of 20
./05-simulate-drift.sh
./06-generate-report.sh
./07-cleanup.sh
```

Results are written to `results/`. `00-config.sh` sets the StorageClass and pool names to the lab values `nrt-2-rbd` and `nrt-2`. Change both to match your cluster before you run anything. `08-run-all.sh` runs the whole sequence. `03-measure-storage.sh` records a measurement point and is called by the other scripts. `show-node-distribution.sh` and `show-vm-placement.sh` show where the data of the clones sits.

## Validating clone type

For a valid result, CDI must use CSI-level clones, not host-assisted copies. After cloning, run this command. Every clone must show `csi-clone`:

```bash
oc get dv -n vm-storage-test -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.metadata.annotations.cdi\.kubevirt\.io/cloneType}{"\n"}{end}'
```

If any clone shows `copy`, the StorageClass does not support CSI cloning, and the results do not show copy-on-write behaviour.

## What is here

| Path | Holds |
|---|---|
| `00-config.sh` to `08-run-all.sh` | The test scripts |
| `show-node-distribution.sh`, `show-vm-placement.sh` | Helper scripts that show data placement |
| `docs/` | Five pages and the example report |
| `docs/images/` | Diagrams, as draw.io SVG files that you can open and edit in draw.io |

## Read it on the site

The pages, formatted for reading, are at [www.commsology.com/guides/odf-storage-efficiency](https://www.commsology.com/guides/odf-storage-efficiency/).

## Licence and contributions

The content and the scripts are licensed under Apache-2.0 (see `LICENSE`). Pull requests are not accepted, because this repository is published from a private source and the next publish would overwrite them. Contact details are on [www.commsology.com](https://www.commsology.com).
