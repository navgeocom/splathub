# SplatHub

**English** · [Русский](README.ru.md) · [splathub.ru](https://splathub.ru) · [User guide](docs/en/guide.md) · [Video library](docs/en/videos.md)

SplatHub is a browser-based 3D Gaussian Splatting (3DGS) viewer for construction and engineering teams. Walk through a captured site, measure a clearance, compare a scan with a BIM model and send a colleague a link to the exact viewpoint.

SplatHub opens **PLY** and **SOG** files containing Gaussian splats, as well as **LCC** and **LCC2** project folders. It reads **SPZ** files as part of an LCC2 project.

[![A 3D scan and an IFC model of the same floor shown side by side](media/design-vs-built.webp)](media/design-vs-built.mp4)

[**Watch the 26-second comparison**](media/design-vs-built.mp4) · The same floor as captured on site and as designed in IFC. Look above the corridor to compare the ducts.

## What do you want to do?

| Task | Start here |
| --- | --- |
| Upload a 3DGS scan and share it by link | [Choose a file or folder](docs/en/formats.md) · [Watch the upload demo](media/formats.mp4) |
| Measure distance, height or area and export XYZ points to DXF | [Measurement tools](docs/en/guide.md#4-xyz-coordinates) |
| Overlay BIM on a scan and review possible deviations | [Alignment and construction checks](docs/en/guide.md#8-bim-and-construction-review) |
| Compare progress between two survey dates | [Compare scans](docs/en/guide.md#14-compare-scans) |
| Assign an issue and return to it later | [Defects and follow-up](docs/en/guide.md#13-defects) |
| Share a saved view or open a scan at XYZ coordinates | [Camera links and URL examples](docs/en/camera-links.md) |
| Add a GLB layer or explore NWD, RVT and IFC models | [BIM formats](docs/en/formats.md) · [BIM Lab](docs/en/bim-lab.md) |
| Run SplatHub on premises in an air-gapped network | [Server and workstation requirements](docs/en/on-premise.md) · [Video](media/air-gap.mp4) |

## Supported 3D Gaussian Splatting formats

| Format | What to upload |
| --- | --- |
| PLY | One 3DGS file or all parts of one scene in the same coordinate system |
| SOG | A standalone SOG file |
| SPZ | The full LCC2 project folder containing the SPZ files |
| LCC | The XGRIDS project folder |
| LCC2 | The export folder with all subfolders |

[Scan upload checklist](docs/en/formats.md) · [Watch a 24-second PLY upload demo](media/formats.mp4) · [Fly through a scan](media/overview.mp4)

## From a colour on the model to a site decision

The **construction checks beta** compares walls, columns, slabs and beams with the aligned scan. The two maps answer different questions. **Deviations** shows how far a measured surface falls outside tolerance. **Match** shows how much of a surface agrees with the scan. A wall hidden by materials can have low coverage even when it is in the right place.

[Read the colour key and worked example](docs/en/features.md#automated-construction-checks-beta) · [Watch the demo](media/construction-control.mp4). The final weekly chart is a concept illustrated with sample data.

## About this documentation

[Full feature list](docs/en/features.md) · [User guide](docs/en/guide.md) · [Video library](docs/en/videos.md)

Available tools depend on your version, account permissions and deployment. The guide includes Russian control labels so you can find them in the interface. This repository contains documentation and media only.

**NAVGEOCOM** · [SplatHub](https://splathub.ru) · [splathub@ngcm.ru](mailto:splathub@ngcm.ru)
