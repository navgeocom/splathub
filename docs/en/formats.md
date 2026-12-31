[SplatHub](../../README.md) / File formats · [Русский](../ru/formats.md)

# 3D scan and BIM file formats in SplatHub

You only need a 3DGS scan to explore the site and take measurements. Add a BIM model to compare the scan with the design. If **PLY / SOG** is missing from the upload dialog, check access with your administrator.

## Choose an upload method

| Your data | How to open it in SplatHub | What to check |
| --- | --- | --- |
| **PLY** | Choose **PLY / SOG** and select one 3DGS file or all parts of a single scene together | Check the joins, vertical axis and crop area in the preview |
| **SOG** | Choose **PLY / SOG** and select a standalone SOG file | If the SOG file belongs to an LCC2 project, leave it in its original folder and upload the whole project |
| **SPZ** | Select the LCC2 project folder containing the SPZ files | Standalone SPZ uploads are unavailable |
| **LCC** from XGRIDS | Upload the entire project folder | Make sure it includes `meta.lcc`, `index.bin` and `data.bin` |
| **LCC2** | Select the folder containing the `.lcc2` file and all subfolders | Keep the original file and folder names |
| **GLB** | Add the model as a BIM layer | Check units, alignment and the properties available for individual elements |
| **IFC** | Select the BIM source file if IFC conversion is available for your site | Check the model tree and a few element properties after processing |
| **RVT** (Revit), **NWD** and **NWC** (Navisworks) | Use the conversion options configured for your project or supply a prepared GLB | Confirm support for the file version and model content before uploading |

## How to upload a scene split across several PLY files

If your software exported one floor as `floor_01.ply` through `floor_10.ply`, select all ten files in one upload. There is no need to merge them first.

1. Start a scan upload in your project, choose **PLY / SOG** and drag all parts into the upload area.
2. Check the file names against your export, name the scan and open **Preview** («Предпросмотр»).
3. Check that the walls meet and the floor is level. All parts must use the same coordinate system. If walls appear twice, check alignment in the software that exported the scene.
4. Select **Next** («Далее»), then **Prepare scan** («Подготовить скан»). Open the scan in your project once processing finishes.

Upload surveys from different dates as separate scans so you can [compare them](guide.md#14-compare-scans).

## Why does my LCC2 scene fail to open after upload?

Select the entire folder from a single export, including all subfolders and any SPZ or SOG files. Keep the original file names. If you only received a `.lcc2` file, ask the sender for the complete folder.

## Can I upload any PLY file?

Choose a PLY export containing **3D Gaussian Splatting** data. A point cloud with only coordinates and colours or a polygon mesh will not work. Check the export type in the application that created the scan.

## How do I prepare a BIM model for comparison?

1. Check the floor and design revision.
2. Add the model. The upload dialog lists the preparation options available for your installation.
3. If the scan and model use different coordinate systems, try automatic BIM alignment where available. Check column corners and openings at opposite ends of the floor before saving. If they do not match, cancel the preview and [align using control points](guide.md#8-bim-and-construction-review).
4. Open an element's properties. Available attributes depend on the source model and export. Check any categories and element IDs your team needs before sharing the layer.

See [BIM Lab](bim-lab.md) for the planned workflow for selecting a subset of a model for a scan.

[User guide](guide.md) · [Video library](videos.md)
