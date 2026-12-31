[SplatHub](../../README.md) / User guide · [Русский](../ru/guide.md)

# SplatHub user guide

**First visit.** Open a scan from a link or select it in your [SplatHub](https://splathub.ru) project list. Wait for the scene to load. Click the floor near the object, drag with the left mouse button to look around, then select the ruler to measure a distance. If you lose your bearings, choose **Reset view** («Сбросить вид»).

For BIM and project settings, use a computer with a dedicated graphics card, a mouse with a scroll wheel and an up-to-date version of Chrome, Edge or Yandex Browser. Tools depend on the scan type, device, permissions and organization settings. In view mode some changes last only until you close the page. Russian labels in parentheses help you locate controls in the interface.

| Task | Sections |
| --- | --- |
| Explore a scan | [1. Viewer and saved views](#1-viewer-and-saved-views) · [2. Navigation](#2-navigation) · [3. Capture path](#3-capture-path) |
| Check dimensions | [4. XYZ coordinates](#4-xyz-coordinates) · [5. Level and scale](#5-level-and-scale) · [6. Distances](#6-distances) · [7. Areas](#7-areas) |
| Compare design and site conditions | [8. BIM and construction review](#8-bim-and-construction-review) · [9. Sections and clipping box](#9-sections-and-clipping-box) · [14. Compare scans](#14-compare-scans) |
| Share findings | [10. Video flythrough](#10-video-flythrough) · [11. Annotations](#11-annotations) · [12. Locations and portals](#12-locations-and-portals) · [13. Defects](#13-defects) |
| Get help | [15. Mobile controls](#15-mobile-controls) · [16. Troubleshooting](#16-troubleshooting) |

## 1. Viewer and saved views

Select a tool on the toolbar. The hint at the bottom shows the controls, and the side panel displays settings and results. If the scene looks blurry while moving, stop the camera and allow more detail to load.

- Use **Auto** («Авто») while moving. If movement stutters, try 50% or 70% where available.
- For a screenshot, choose **Maximum detail** («Макс. детали (стоп-кадр)»). In navigation mode a short right-click toggles this still-frame setting.

### Save and share a viewpoint

1. In edit mode, position the camera and aim it at the subject.
2. Open **Views** («Виды») and choose **Add view from current camera** («Добавить вид из текущей камеры»). Use a descriptive name such as “Door opening from corridor”.
3. Select the card to return to this viewpoint. To replace it, choose **Update from current camera** («Обновить из текущей камеры»). Add a second view to keep both positions.
4. Choose **Copy link to view** («Копировать ссылку на вид»). The recipient needs access to the scan. Copying a link leaves permissions unchanged.

If you know the camera and target coordinates, see [Links to a specific position](camera-links.md).

## 2. Navigation

Finish placing points before moving. When a tool is active, clicking the scene may place a point.

| Action | Free navigation controls |
| --- | --- |
| Approach a location | Click the floor or ground nearby |
| Look around | Drag with the left mouse button |
| Move forward, back, left or right | W, S, A or D respectively |
| Move up or down | E or Q |
| Move faster | Hold Shift while moving or increase the speed multiplier |
| Move closer or farther away | Scroll the mouse wheel |
| Pan | Hold down the wheel and drag |
| Examine an object from several sides | Enable **Orbit around point** («Вращение вокруг точки») and choose a pivot |

**Avatar.** On a computer, select the person icon. Move with W, A, S and D, hold Shift to run and press Space to jump. Click the floor to walk to a point or double-click to run there. Keyboard movement cancels the automatic walk. Select the avatar icon again to exit. Where scan geometry is incomplete, the avatar may pass through obstacles.

**Floor map.** In edit mode, open **Settings → Navigation map → Create map** («Настройки» → «Навигационная карта» → «Создать карту»). Click the floor of the desired level and select **Show map** («Показать карту»). The marker shows the camera position and direction. Click the map to move, drag it to pan and scroll to zoom.

## 3. Capture path

1. Open **Settings → Capture path** («Настройки» → «Траектория съёмки»). If the scan includes a trajectory, a line and capture positions appear.
2. Examine an area near the path. Select the same control to hide it. If the data is unavailable, ask the owner whether the trajectory was supplied with the scan.

## 4. XYZ coordinates

1. Select **XYZ → Add points** («Добавлять точки»). Pause over a surface to read coordinates in metres. Z points up.
2. Click the surface to record a point. Repeat as needed. Press Esc or choose **Stop placing points** («Остановить постановку»).
3. In **Points** («Точки»), tick two rows to see ΔX, ΔY, ΔZ, horizontal distance and straight-line distance. Use ΔZ for elevation change.
4. Rename the points. With edit access, choose **Save** («Сохранить»). Copy the list or select **DXF** to export.

Check the coordinate system before sharing points. If **XYZ** offers a coordinate selector, your choice applies to copied points and DXF exports.

- **Scan** («Скан») takes the scan’s alignment and scale into account.
- **View** («Вид») gives coordinates for [camera links](camera-links.md) and BIM model placement.
- **World** («Мир») is available after georeferencing with ground control points (GCPs). Check a known point before sharing the coordinates.

## 5. Level and scale

These settings change the scan position or size for other users. Check them before adding annotations or aligning models. **Read the warnings about data that will reset or may move.** If the operation requires removing registrations, a map or saved comparisons, agree on this with the project owner.

### Check for tilt

1. Pick two widely spaced XYZ points on a floor that should be level. Compare ΔZ. Repeat across the first direction, keeping each pair clear of steps and ramps.
2. Open **Settings → Level scan** («Настройки» → «Выравнивание скана»). If a calculation is available, compare the current and predicted height differences. Choose **Preview** («Посмотреть вариант») and examine several parts of the floor.
3. If the result fits, choose **Apply calculated level** («Выровнять скан по расчёту») or **Save selected option** («Сохранить выбранный вариант»), depending on the proposal. If some areas get worse, cancel the preview and investigate the slope.

**Manual method.** Select **Level manually** («Выровнять вручную»). Pick three points forming a wide triangle on a single level surface. You can add a fourth point on the same plane. Their mean elevation becomes Z = 0. Check the warnings, select **Apply** («Применить») and repeat your checks after the scan reloads.

### Correct the scale

1. Use the ruler to measure a clearly visible span of known length.
2. Open **Settings → Scan scale** («Настройки» → «Масштаб скана»). Select that measurement, enter the actual length in metres in **«Реальный размер, м»** and choose **Apply** («Применить»).
3. After the page reloads, measure another known length. If the dimensions disagree, check the units, endpoints and reference lengths.

## 6. Distances

1. Find a viewpoint with a clear view of both endpoints. Select the ruler icon.
2. Place points A and B on the surface using the magnified view. A line appears in the scene and its length appears in **Measurements** («Замеры»).
3. Keep measuring or press Esc. Choose metres or millimetres. For a sloping span, distinguish its full length from its components along the axes.
4. Rename the measurements and choose **Copy** («Копировать»). The eye icon hides a line temporarily. **Clear** («Очистить») removes the entire list.

The ± value estimates uncertainty in point placement. Check capture and registration accuracy separately. If an edge is blurred or obscured, change the viewpoint and repeat the measurement.

## 7. Areas

1. Select **Measure area** («Измерить площадь»). Place at least three vertices in order, keeping the edges from crossing.
2. Click the first vertex, press Enter or select **Close polygon** («Замкнуть»). Before closing, Backspace removes the last point and Esc cancels the unfinished outline.
3. Check the outline from the side and above. Drag misplaced vertices to update the result.
4. For material on a slope, use surface area in m². For its horizontal projection, read **Plan** («План»). P is the perimeter and Δh is the elevation range across the vertices.
5. Choose **Copy** («Копировать») to take the results with you. Measurements made via a public link are temporary.

## 8. BIM and construction review

### Compare a design with the scan

1. On a computer, open **BIM** and enable the required layers for the floor. Wait for loading to finish. See [Data formats](formats.md) for model preparation.
2. Toggle **BIM** and **3DGS** to see the design, scan or overlay. Adjust opacity and edges under **Display** («Отображение»).
3. Hold Alt and click a BIM element. Check its dimensions and available properties. Attributes depend on the source model and how it was prepared.

### Align the scan and model

Decide which object should move. **Align BIM model to scan** («Выровнять модель BIM по скану») sets an individual adjustment for a model. **Align scan to this BIM model** («Выровнять скан по этой модели BIM») establishes shared registration for layers without individual adjustments. Check other layers before saving shared registration.

- **Automatically.** If **Automatic BIM alignment** («Автопривязка BIM к скану») is available, run it for the selected model. In the preview, compare corners, openings and slabs at opposite ends of the floor. Check whether the shared coordinate frame will be saved. Confirm the result or cancel the preview.
- **Using point pairs.** In the alignment panel, select **Control points → Add point pair** («Привязка по опорным точкам» → «Добавить пару точек»). Pick a corner in the scan, then the same corner on the model. For full registration use at least three pairs distributed across the site. One pair gives translation only. Two pairs also allow rotation. Run the calculation.
- **Manually.** Adjust translation, rotation and, if necessary, scale. Compare the residuals for the pairs and check features you left out of the calculation. A small RMS value describes the fit at the selected pairs.

Save manual adjustments with **Save registration to project** («Сохранить привязку в проект») for the model or **Save scan position** («Сохранить положение скана») for shared registration.

### Check possible deviations

**Construction review** («Стройконтроль») **is in beta.** Platform administrators run checks and record acceptance decisions. When a saved result is available via a shared link, viewers can explore **Deviations** («Отклонения») and **Coverage** («Совпадение»). The maps have different [colour scales](features.md).

1. Wait for the scan and BIM layers to load. Keep only the layers you need visible and check that each one aligns with the scan. In **Construction review**, check the scope and eligible elements, including walls, columns, slabs and beams.
2. Set the tolerance in centimetres and select **Compare with scan** («Сравнить со сканом»). A tolerance changed after a run applies to the next check. Repeat the check after changing registration.
3. On the **Deviations** map, colour indicates the largest amount beyond tolerance across measured faces. Enable **Deviations only** («Только отклонения») and select a row in the possible deviations list. Compare the face offset with the tolerance and examine the face in the scan.
4. On **Coverage**, read the fraction of surface cells within tolerance on the best-matching side. Gaps in the scan lower this value too. When data is sparse, check neighbouring surfaces and registration. Colour alone cannot establish that an element is missing or defective.
5. In **Acceptance** («Приёмка»), select an element and record a decision. If unsure, choose **Defer** («Отложить») and add a comment. Review the decisions in **«Журнал приёмки»**. To export, choose **Download CSV** («Скачать CSV») or **«Отчёт / PDF» → «Печать / Сохранить PDF»**, then select **Save as PDF** in the print dialog.

## 9. Sections and clipping box

| Task | Steps |
| --- | --- |
| Expose one floor from above | Select **Sections** («Срезы») and lower the upper handle on the height scale. Raise the bottom handle to remove lower floors. Drag the middle to move the entire slice |
| Cut through a room | Select **New section** («Новый срез»). Pick two points to define a vertical plane. Drag A and B in edit mode |
| Keep one room visible | Enable **Clipping box** («Бокс обрезки»), fit the box faces to the room and choose **Hide outside** («Скрыть снаружи») |
| Remove an obstruction | Select **Hide inside** («Скрыть внутри») and fit the box around the obstruction |

Sections and the box can act together. To restore the full view, extend the height range, turn off vertical sections with the eye icons and disable the box.

## 10. Video flythrough

1. On a computer in edit mode, frame the first shot. Select **Video → Add point** («Видео» → «Добавить точку»).
2. Move the camera, aim at the next feature and add another point. A flythrough needs at least two points.
3. Check the sequence and transition times. Allow more time for longer distances. Choose a 16:9, 1:1 or 9:16 frame.
4. Choose **Preview** («Просмотр»). If the camera crosses a wall, add an intermediate point near the opening and preview again.
5. Select **Record MP4** («Запись MP4») and wait for the file to download. **Stop** («Стоп») interrupts playback or recording.

## 11. Annotations

Use an annotation to explain something in the scene. When a deadline, assignee and status matter, create a [defect](#13-defects).

1. Open **Annotations** («Аннотации»). For a point, select **+** and click a surface. For an area, select the polygon icon, trace the outline and press Enter to close it.
2. Enter a name, description and colour. Add photos, video or documents as needed. Adjust the card position and marker offset.
3. Select **Save** («Сохранить»). Open the list entry and check the viewpoint, readability and attachments. Drag markers into folders to group them.
4. In view mode, select markers in the scene or list. Use the card arrows to browse annotations.

## 12. Locations and portals

**To move between scans**, expand the site name at the top left and select a location. Wait for the next scan to load. Where a portal is configured, cross its transition line, for example in a doorway.

**To configure locations**, open **Settings → Locations → Add location** («Настройки» → «Локации» → «Добавить локацию») and select a scan from the same site. Edit the menu label and order. Removing a menu entry leaves the scan intact. Check recipient access to each location.

**To configure a portal**, open **Settings → Portals → Add portal** («Настройки» → «Порталы» → «Добавить портал»). Select the destination scan and choose **Create portal** («Создать портал»). Click twice to define the transition line. If you added a return portal, open the second scan and set the line on that side. Check both directions.

## 13. Defects

### Record an issue

1. In edit mode, select **Defect** («Дефект») and mark the location on the scan or BIM model. Frame the issue with enough surrounding detail to identify its location. For an additional view, move the camera and select **From current view** («Из текущего вида»).
2. Enter a title and description. Record what you found and how to verify the repair. Set the priority, status, assignee and deadline. Attach images or a PDF.
3. Review access. Enable **Public link** («Публичная ссылка») only for material approved for viewing without sign-in. Save the defect and copy the link. To log several issues, use **Save and add another** («Сохранить и добавить ещё»).

### Follow up

1. Open the **Defect register** («Дефектная ведомость»), select a site and filter by status or deadline. Use **Assigned to me** («Назначены мне») for your own tasks.
2. Select a row. Compare saved views with current conditions. Add a comment if available. External viewers without sign-in cannot comment.
3. If you can edit the record, update its status and save. Choose **CSV** to export the filtered list.

## 14. Compare scans

1. In the scan list choose **Compare** («Сравнить»), select two cards and open the comparison. Check names and dates. Scan A is on the left and B on the right.
2. Drag the vertical divider across the area of interest. First compare unchanged features such as column corners. If they differ, check alignment.
3. With the appropriate permissions, open **Alignment → Align automatically** («Совмещение» → «Совместить автоматически»). For manual registration, choose **+ Point** («+ Точка») and select a location on A, then the same location on B. Add at least three widely distributed pairs. A fourth pair at another elevation helps check rotation.
4. If the scans have the same scale, leave **Lock scale 1:1** («Жёсткий масштаб 1:1») enabled. Review pair errors, correct misplaced points and select **Align** («Совместить»).
5. Close the alignment panel and enable **Synchronize cameras** («Синхронизация камер») to examine the same area from the same position. The divider locks in the centre. Disable synchronization to move the divider again.
6. Choose **Share** («Поделиться»). Both scans must allow access by link for viewing without sign-in.

## 15. Mobile controls

Open the scan link and tap **Help** («Помощь»). Hints change when you rotate the device.

- **Portrait.** Tap the floor to move. Swipe with one finger to look around.
- **Landscape.** Use the circle on the left to move. Swipe on the right to turn the camera.
- **Both orientations.** Pinch or spread two fingers to move back or forward. Slide two fingers together to pan.

To measure, tap **Measure** («Замер»), hold a finger down until the magnifier appears, position the marker and release. Repeat for the second point. **Home** («Домой») restores the initial view.

## 16. Troubleshooting

| Symptom | What to check |
| --- | --- |
| The scene stays blurry or movement stutters | Stop the camera and wait for detail to load. For movement, disable still-frame mode and lower the quality |
| The camera is against a wall or outside the scan | Press S or select **Reset view** («Сбросить вид»). Click the floor for your next move |
| Part of the site is missing | Disable sections and the clipping box. Check visibility of the 3DGS scan and BIM layers |
| A tool is missing | Check the viewing mode, permissions and scan type. Use a computer for project settings |
| A link opens a different view | Check that the view was saved and still exists. Copy a fresh link from its card |
| No construction review result appears | Check layer visibility and registration. Choose **Refresh data** («Обновить данные») if available. Ask the administrator whether a check exists for this version |
| The scene fails to load | Save any available edits. Select **Reload scene** («Перезагрузить сцену»). If the error persists, tell the owner the time, browser version and error message |
