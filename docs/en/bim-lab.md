[SplatHub](../../README.md) / BIM Lab · [Русский](../ru/bim-lab.md)

# BIM Lab in SplatHub

BIM Lab is a browser-based BIM viewer. Browse the model tree, find a part of the building, examine it in 3D and read the available element properties.

**Planned integration.** You will be able to select part of a model in BIM Lab and add it as a separate layer to a SplatHub scene. This integration is in development.

## Example for a site team

A mechanical engineer needs to check the ductwork above a second-floor corridor. The coordinated model includes the architecture, structure and building services for every floor. The engineer needs only one section of the ventilation system.

1. Open the model in BIM Lab and find the floor or system in the tree. The names and hierarchy depend on the source project.
2. Select a branch, examine it in 3D and check the equipment tags in the element properties.
3. Once the integration is available, the engineer will be able to add that selection to SplatHub as a ventilation layer and compare duct positions with the walls and openings visible in the scan.

## Models to explore

- **NWD** for reviewing a coordinated Navisworks model and selecting its sections.
- **RVT** for exploring a Revit model and its available element parameters.
- **IFC** for browsing the building structure, categories and properties included in the export.

Available formats depend on the module version. Selecting a branch leaves the original project unchanged.

**Working with layers today.** Add a prepared GLB file or use the BIM upload options available for your project. Align the layer with the scan and adjust its visibility in the scene.

**[Air-gapped deployments](on-premise.md).** The base configuration supports prepared GLB layers. We are testing NWD, RVT and IFC support in BIM Lab for isolated networks.

[File formats](formats.md) · [BIM workflow in the user guide](guide.md)
