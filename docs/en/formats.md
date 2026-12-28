[SplatHub](../../README.md) / File formats · [Русский](../ru/formats.md)

# 3D scan and BIM file formats in SplatHub

A scan shows the site on the survey date. A BIM layer adds the design for comparison. You can measure a scan without adding a BIM model.

## Choose an upload method

| Your data | How to open it in SplatHub | What to check |
| --- | --- | --- |
| **LCC** from XGRIDS | Upload the project folder | A classic scene needs `meta.lcc`, `index.bin` and `data.bin` |
| **LCC2** | Select the folder containing the `.lcc2` file and its data folders | Keep the original file names and directory structure |
| **PLY** or **SOG** containing 3D Gaussian Splatting data | Where conversion is enabled, select PLY/SOG and prepare an LCC2 scene | Check the up direction and cropping in the preview |
| **GLB** | Add the model as a BIM layer | Check units, alignment and the properties available for individual elements |
| **IFC** | Select the BIM source file if IFC conversion is available for your site | Check the model tree and a few element properties after processing |
| **RVT** (Revit), **NWD** and **NWC** (Navisworks) | Use the conversion options configured for your project or supply a prepared GLB | Confirm support for the file version and model content before uploading |

## Why does my LCC2 scene fail to open after upload?

The `.lcc2` file describes the scene. The data used to display it lives in subfolders. Copy the complete folder from one export and preserve its layout. Renaming files or combining two surveys in the same folder can break the references. If you uploaded only the description file, select the entire original folder and try again.

## Can I upload any PLY file?

PLY can store point clouds, meshes or Gaussian splats. This workflow requires a compatible **3DGS** export. Renaming a file containing only XYZ points and colours cannot supply the missing splat attributes. Check the export type in the application that produced the scene.

## How do I prepare a BIM model for comparison?

1. Check the floor and design revision.
2. Add the model. The upload dialog lists the preparation options available for your installation.
3. Verify scale and alignment at several widely spaced reference points, such as column corners and openings.
4. Open an element's properties. Available attributes depend on the source model and export. Check any categories and element IDs your team needs before sharing the layer.

See [BIM Lab](bim-lab.md) for the planned workflow for selecting a subset of a model for a scan.

[User guide](guide.md) · [Design and scan videos](videos.md)
