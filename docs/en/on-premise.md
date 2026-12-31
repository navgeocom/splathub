[SplatHub](../../README.md) / On-premises deployment · [Русский](../ru/on-premise.md)

# Running SplatHub on premises in an air-gapped network

You can run SplatHub on your own servers without internet access. Team members follow an internal link to explore 3D Gaussian Splatting (3DGS) scans, take measurements and compare site conditions with a BIM model. All they need to view a scan is a browser connected to your internal network.

[![Viewing a scan on an internal network](../../media/air-gap.webp)](../../media/air-gap.mp4)

[Watch the air-gapped deployment overview · 0:35, Russian captions](../../media/air-gap.mp4)

## Server requirements

**No server GPU is required** to view prepared scenes. The graphics card on each user's workstation determines how smoothly they can navigate a scan.

| Resource | Pilot | Production planning |
| --- | --- | --- |
| CPU | At least 4 vCPUs | Start with 8 vCPUs |
| Memory | At least 8 GB | Start with 8 GB and size for concurrent users |
| Storage | SSD, preferably NVMe | NVMe SSD recommended |
| Network interface | 1 Gbps | Start with 1 Gbps and size for peak traffic |

Supported x86-64 server operating systems include Astra Linux, RED OS, Debian 11 and 12, and Ubuntu 22.04 LTS or later. Confirm your OS version and any extra resources needed to process source files before the pilot.

## Workstations

| Component | Baseline | Recommended |
| --- | --- | --- |
| Memory | 8 GB | 16 GB |
| Graphics | Dedicated GPU with 4 GB of VRAM | 8 GB of VRAM for large scenes |
| Browser | WebGL 2.0 with hardware acceleration enabled | A current version of Chrome, Chromium, Edge or Yandex Browser |

If your team uses remote desktops or VDI, test navigation in a typical remote session at the screen resolution your team uses.

## Network and storage

- **Bandwidth.** Allow about 100 Mbps per user opening a scene at the same time. For example, five people opening scans simultaneously would need about 500 Mbps in total.
- **Time to first navigation.** With local storage and a 100 Mbps connection, a typical session takes about 5–10 seconds before you can move around the scan. Scene size, server load and network latency affect this estimate.
- **Archive size.** Across previous projects, prepared scenes averaged about one tenth the size of the original LAS, LAZ or PLY files for the same sites. Check a sample of your own scans before sizing the archive. For example, 500 prepared scenes at 400 MB each require about 200 GB, plus space for BIM models and spare capacity.
- **Corporate storage.** You can use an S3-compatible storage system inside your network instead of local disks. Discuss this option with the SplatHub team before deployment.

## Working with BIM

The base air-gapped deployment supports prepared **GLB** layers. We are testing support for reading **NWD, RVT and IFC** files through [BIM Lab](bim-lab.md) in air-gapped environments. Adding a selected part of a model to a SplatHub scene as a separate layer is still in development.

| Format | How to work with the model |
| --- | --- |
| [**GLB**](formats.md) | Add a prepared model as a layer in SplatHub and align it with the scan. |
| **NWD** (Navisworks) | Explore a federated model in BIM Lab and select the discipline you need. |
| **RVT** (Revit) | Find an element in BIM Lab and review its available parameters. |
| **IFC** | Browse the building structure in BIM Lab and check the element properties included in the export. |

Separate SplatHub tests used BIM files **up to 2.5 GB**. Upload limits in an air-gapped deployment depend on file format and configuration and may be lower. Include one of your largest project models in the pilot.

## User access

In the base configuration, your organization’s administrator creates accounts and assigns roles. Integration with Active Directory (AD), other LDAP directories or single sign-on (SSO) requires prior agreement.

For a sizing estimate, [contact the SplatHub team](mailto:splathub@ngcm.ru) with the number of concurrent users, archive size, file formats and largest file sizes.

[Features](features.md) · [User guide](guide.md) · [Video library](videos.md)
