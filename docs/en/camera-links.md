[SplatHub](../../README.md) / Camera links · [Русский](../ru/camera-links.md)

# Open a 3D scan at a specific viewpoint

To show a contractor one connection or opening, share a saved view. If you already know the camera and target coordinates, include them in the URL. Both methods respect the scan's access settings.

## Who can open the link?

**Share** («Поделиться») gives you a link to the scan. To show a specific location, copy the link from the saved view card. Copying a link leaves access permissions unchanged.

If the recipient is outside the project team, confirm that you have permission to share the scan publicly. For guest access, the owner or organization administrator can enable **Public link access** («Публичный доступ по ссылке») under **Share**. Anyone with the link can then open the scan.

## Share a saved view

1. Open the scan in editing mode and frame the area of interest.
2. Add a view in **Views** (Виды). Give it a name your team can find, such as “Duct near the stairs”.
3. On the view card, select **Copy view link** (Копировать ссылку на вид). Check the recipient's access before sending it.

The path is `/view/{projectId}?view={viewId}`. Updating the same saved view changes the viewpoint for everyone using its link. Deleting the view removes the camera position associated with that link.

## Set the camera position and target

Start with the scan URL copied from SplatHub. Append two parameters to the `/view/{projectId}` path. These coordinates are illustrative.

`/view/{projectId}?pos=3,0,1.6&target=0,0,1`

| Parameter | Meaning | Example |
| --- | --- | --- |
| `pos` | Camera location | X = 3 m, Y = 0 m, Z = 1.6 m |
| `target` | Point the camera looks at | X = 0 m, Y = 0 m, Z = 1 m |

The camera faces decreasing X and looks slightly down. Z is relative to the coordinate origin. If the floor is at Z = 12 m, use Z = 13.6 m for an eye height of 1.6 m above that floor.

- Read both points in **XYZ**. Enter X, Y, Z in metres, with Z pointing up.
- If XYZ has a coordinate selector, choose **View** («Вид») for both `pos` and `target`. If there is no selector and XYZ displays world coordinates, send a saved view link instead.
- Separate values with commas and use a decimal point for fractions.
- Choose two different points. If the URL already has query parameters, append the next one with `&`. A valid `pos` and `target` pair takes precedence over `view`.

## If the scan opens at the wrong angle

Check the scan ID and make sure each point has three numbers and the two points differ. Invalid coordinates trigger a warning. A valid saved view in the URL is used as a fallback. Otherwise the scan opens at its usual starting position. Camera links leave the project's default starting view unchanged.

[User guide](guide.md) · [Video examples](videos.md)
