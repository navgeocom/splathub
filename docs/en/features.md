[← SplatHub](../../README.md) · [Русский](../ru/features.md)

# SplatHub features

[Open SplatHub](https://splathub.ru) to explore a photorealistic 3D scan in a browser, overlay a BIM model and send a colleague a link to a specific location. Available tools depend on your permissions, system configuration and project data.

## Viewing and navigation

- **Large 3D Gaussian Splatting (3DGS) scenes.** The viewer loads detail as the camera moves. Explore scenes, make cuts and take measurements on phones and tablets.
- **Moving around a site.** Fly freely, look around in first person, click a destination or walk with an avatar to judge the scale of a space.
- **Orientation.** Use an overhead map or floor plan, an axis indicator and the scanner operator’s path when the project includes it.
- **Locations and portals.** Move between floors, buildings or rooms from a menu or directly in the scene.
- **Sections and clipping box.** Make horizontal and vertical cuts. Isolate a region or hide everything inside the box.

## Measurements and coordinates

- Measure distance and elevation differences and calculate the area inside a closed outline.
- Read XYZ coordinates at a location, label points, save or copy the point list and export labelled points to DXF.
- Set the vertical axis using a reference plane such as a floor and calibrate scale against a known length.
- Georeference the scan using ground control points (GCPs).

Check scale and alignment before taking engineering measurements. Accuracy depends on the original survey and the visibility of the surface.

## Comparing design and site conditions

| Task | Available tools |
| --- | --- |
| Align BIM with the scan | Where enabled, automatic alignment can match a scan and a model that use different coordinate systems. Check the result in the preview before saving. For manual alignment, match pairs of points or adjust position, rotation and scale. |
| Check installation work | Overlay BIM layers, change their color and opacity and apply shared or separate section planes. |
| Locate an element | Hide unrelated floors, categories or systems and open element properties when the model includes this information. |
| Compare survey dates | Align two scans automatically or manually and explore them from the same viewpoint. Drag the divider, make a shared horizontal cut and measure either side independently. |

## Automated construction checks (beta)

SplatHub compares visible **walls, columns, slabs and beams** in aligned BIM layers against the scan. Choose a tolerance from 1 to 10 cm before running a check. The viewer highlights elements to help engineers decide where to look first. Running checks and recording acceptance decisions require platform administrator access.

**Colors depend on the view.** The Deviations view shows the largest amount by which a measured face exceeds the selected tolerance. The Match view shows the share of surface patches within tolerance on the side with the best match.

| Color | Deviations | Match |
| --- | --- | --- |
| Green | Within tolerance | 90% or more |
| Yellow | Up to 1 cm over tolerance | 75% to under 90% |
| Orange | More than 1 cm and up to 3 cm over tolerance | 50% to under 75% |
| Red | More than 3 cm over tolerance | Under 50% |
| Gray | No reliable measurement | No rating |
| Purple | Free space confirmed at the element’s design location | Not used |

For example, a measured deviation of 5 cm with a tolerance of 3 cm exceeds the limit by 2 cm. The element appears orange in the Deviations view.

- **Review deviations.** Filter the model to elements outside tolerance, select an entry in the list and jump to the measured face.
- **Record acceptance decisions.** An engineer can accept an element, mark it as unbuilt, flag an issue or defer the decision. Eligible elements support batch acceptance. Review the summary and decision history or undo a decision.
- **Reports.** Export results as CSV, preview a report and print it or save it as PDF using the browser’s print dialog.
- **Share results.** When a scene is shared and saved results are available for the current alignment, recipients can explore the Deviations and Match views in read-only mode.

Gaps in the scan can lower the match percentage. Where elements are close together, a measurement may pick up a neighboring surface. An engineer reviews the scan before accepting the work.

## Annotations and issues

- **Annotations.** Attach text, photos, video, audio and documents to points or areas on a surface. Organize markers into folders, choose icons and adjust the distance from the surface.
- **Issues.** Each issue retains its location and viewpoint. Assign an owner, set a deadline and priority, add attachments and discuss corrective work.
- **Issue register.** Filter by site, status, due date and assignee. Export a CSV for spreadsheet use. When email is configured, recipients can receive assignment and status notifications.

## Links and video

- [Link to coordinates or a saved view](camera-links.md) to open the desired camera angle. You can also copy a direct link to an issue.
- Public sharing allows viewing without an account. To share a comparison publicly, enable public access for both scans.
- Record a flythrough along camera keyframes as an MP4 in 16:9, 1:1 or 9:16. Full HD recording is also available. Display an organization logo in the viewer or on the avatar.

## Uploads and access

- **[Scan formats](formats.md).** Select a PLY or SOG file containing Gaussian splats, or an LCC or LCC2 project folder. Include SPZ files in their original LCC2 folder.
- **BIM layers.** Add a GLB model. Support for IFC, RVT, NWD and NWC uploads depends on your project settings.
- **Project files.** Drag and drop folders, resume interrupted uploads and download original files individually or as an archive with the appropriate permissions.
- **Team access.** Group scans by site, building and floor. Assign team members and manage viewing and editing rights. Organization administrators can review storage use, error logs and email logs.
- **Deployment options.** Use the cloud service or [run SplatHub on premises in an air-gapped network](on-premise.md). Feature availability and corporate sign-in options depend on the configuration.

[User guide](guide.md) · [BIM Lab](bim-lab.md)
