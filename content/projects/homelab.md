---
title: "Homelab"
date: 2024-12-31T14:12:57-05:00
draft: false
---

## TrueNAS Host

| Component              | Details                                                                 |
| ---------------------- | ----------------------------------------------------------------------- |
| CPU                    | AMD Ryzen 3 2200G @ 2528 MHz                                            |
| Motherboard            | Gigabyte GA-A320M-S2H (Rev 1.1)                                         |
| Memory                 | G.Skill 16GB DDR4                                                       |
| Boot disk              | Patriot P300 M.2 PCIe Gen 3 x4 256GB                                    |
| Redstore Pool (RAIDZ2) | 5x 2TB WD Red WDC WD20EFRX-68E (Passthru to Freenas VM)                 |
| Photos Pool            | 1x 2TB WD Red SSD                                                       |
| HBA                    | LSI Logic / Symbios Logic SAS2308 PCI-Express Fusion-MPT SAS-2 (rev 05) |

## Linux Server 1 (liquidwhite)

| Component          | Details                          |
| ------------------ | -------------------------------- |
| CPU                | Intel Core i7-4790k @ 4.00GHz    |
| Memory             | 16GB DDR3                        |
| Storage (/dev/sda) | SanDisk Ultra II 500GB           |
| Storage (/dev/sdb) | SanDisk SDSSDA24 240GB           |
| Future storage     | 2x 1TB WD Black WDC WD1003FZEX-0 |

### Virtual Machines

#### docker-04

| Component             | Details                                |
| --------------------- | -------------------------------------- |
| Memory                | 12.00 GiB [balloon=0]                  |
| Processors            | 4 (1 sockets, 4 cores) [host] [numa=1] |
| BIOS                  | Default (SeaBIOS)                      |
| Display               | Default                                |
| Machine               | Default (i440fx)                       |
| SCSI Controller       | VirtIO SCSI                            |
| Hard Disk (scsi0)     | local-lvm:vm-101-disk-0,size=200G      |
| Network Device (net0) | virtio,bridge=vmbr0,firewall=1         |

## Linux Server 2 (devb0x)

| Component | Details       |
| --------- | ------------- |
| CPU       | Intel Core i5 |
| Memory    | 8GB           |
| Storage   | ???           |

## Main Gaming PC

| Component   | Details                      |
| ----------- | ---------------------------- |
| CPU         | AMD Ryzen 9 7950X3d @ 4.2GHz |
| Memory      | G.Skill 32GB DDR5            |
| Motherboard | Gigabyte B650 Gaming X AX    |
| GPU         | NVIDIA GeForce RTX 4070 Ti   |
| Storage     | 1x Samsung 980 1TB           |
| Storage     | 1x Samsung 980 PRO 2TB       |

## Laptop

| Component | Details      |
| --------- | ------------ |
| CPU       | Apple M1 PRO |
| Memory    | 16GB         |
| Display   | 14in         |