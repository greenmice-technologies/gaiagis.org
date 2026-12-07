---
title: "Layers"
description: "Add data to the map, order it, and work with each layer."
translationKey: "editor-layers"
weight: 50
appScreen:
  - "/project/:id/editor?panel=layers"
  - "editor:import"
contentStatus: verified
verifiedAgainst: "099b57a6"
---

Open the **Layers** panel from the strip on the left of the [editor](workspace-editor.md).

The box at the bottom of the panel does two things: it adds layers and it searches the ones you have. A new workspace opens with the OpenStreetMap base map from the layers library.

## Add a layer

Select the box at the bottom of the panel to open the add menu. An empty panel also has an **Add layer** button.

- **Empty Layer** — a new layer to draw on
- **Layer Group** — a group to organize layers
- **Layer from Pictures** — one point per photo, placed from the GPS position stored in the photo. While it works, a window blocks the editor and shows how many photos are done, what is happening to the current one (reading its metadata, finding its address, uploading, saving the layer) and about how long is left. Gaia looks up one address per second, so a large set takes a few minutes; keep the tab open. **Cancel** stops it without creating the layer; photos already uploaded stay in the workspace's storage.
- **Add XYZ** — a tiled base map from a URL
- **Add Vector Tiles** — a vector tile source from a URL (a MapTiler map link, with or without `style.json`, works). The print preview needs a raster URL; if it shows "Invalid key", enter a raster tiles URL in the dialog. A new tile layer is placed below the data layers and becomes the visible base map. The API key in a URL is hidden in the dialog; select the field to read or edit the full URL.
- **Query layer** — a layer from a query on your data

Below these, the menu offers **Base maps** to add with one click and the layers of the library. The paperclip in the box (**Browse**) adds files from your computer.

## Import files

1. Select the paperclip in the box (**Browse**), and choose your files.
2. The **Import data** window lists each file and the layers found in it, with the number of features and the coordinate system.
3. Untick the layers you do not want. Change the coordinate system if Gaia did not detect the right one.
4. Select **Add to map**. The button shows how many layers are selected, for example **Add to map (3)**.

With two or more layers selected, tick **Group layers** to add them as one group. Use **Browse** to add more files before you finish. If a layer cannot be converted, its row shows **Error**; hover over it to read the reason, and for a raster select its format to change it and retry.

Gaia reads GeoJSON, KML, KMZ, GPX, TopoJSON, IGC and the vector and raster formats that GDAL supports, such as Shapefile, GeoPackage and GeoTIFF. A ZIP file is opened and its content is imported. A table (CSV or Excel) without geometry becomes a point layer when it has latitude and longitude columns, for example `lat` and `lon`.

## Paste data

Paste GeoJSON, KML, GML or WKT into the box at the bottom of the panel:

1. A text editor opens with the data. Check it, then select **Save**.
2. Give the layer a name.
3. In **Import data**, select **Add to map**.

To add a file from the web, paste its address into the box and press Enter.

## Work with a layer

Each row in the panel has:

- A handle to drag the layer up or down in the list.
- A checkbox to show or hide the layer.
- The name. Select it to rename the layer.
- The opacity, as a percentage.
- **Style** — see [Styles](styles.md).
- **Attribute table** — see [Attribute table](attribute-table.md).
- A funnel, when a filter is applied. Select it to edit the filter.
- **Layer actions**, a menu whose entries depend on the kind of layer.

| Entry | Available on |
| --- | --- |
| **Zoom to layer** | Layers whose extent is known |
| **Attribute table**, **Reproject**, **Export** | Vector, WFS and raster layers |
| **Filter** | WFS and WMS layers |
| **Image & bounds** | Raster layers; see [Images and georeferencing](raster.md) |
| **Publish**, **Clone**, **Copy** | Vector, WFS, raster and WMS layers |
| **Diff** | Vector layers; see [Compare two layers](#compare-two-layers) |
| **Create Annotation Layer** | Vector and WFS layers |
| **Add to Notebook**, **Create Atlas** | Layers made from pictures |
| **Move to group** | Every layer except groups |
| **Delete** | Every layer |

**Publish** puts an independent copy of the layer in the library, visible to every user of your installation. The copy is not linked to your layer: later changes do not reach it.

**Clone** freezes a WFS or WMS layer into a snapshot (a GeoJSON layer or an image). **Copy** duplicates a WFS or WMS layer as it is: the copy keeps the same type and stays connected to the OGC endpoint, so you can, for example, give it a different CQL filter. On a vector or raster layer, **Copy** makes an independent copy of the data. A copy is named like the original with `_copy`.

On a tile layer, **Edit tile source…** reopens the source dialog to change its name, URL, raster URL and attributions, and **Clone** adds a hidden copy named "(copy)".

On a vector tile layer, **Edit style…** opens the same **Style** panel as for other layers. Instead of GeoStyler rules, the list shows the provider's style layers, grouped by source layer (water, roads, places…; background and effects without a source layer appear under **Background and effects**). Each row has a visibility checkbox, a colour swatch when the fill or line colour is fixed, the layer name, and **ƒ** when a value is driven by an expression. Select a row to open that layer with the same label and control rows as the symbolizer editors, where colours, sizes, opacity and zoom range are edited, and expressions are written as JSON or replaced with a fixed value. Changes show on the map as you make them and are saved automatically. The provider's style is never modified: reset on a row, or **Reset all changes** at the top of the panel, goes back to it.

The print preview and PDF export still use the provider's own raster tiles, so they do not show these style changes.

## Atlas from pictures

On a **Layer from Pictures**, **Create Atlas** opens a wizard. Its optional **Add context text** switch (off by default) sends each photo's coordinates and shooting time through the Gaia server to Open-Meteo and Wikipedia, and drafts a text per page from templates: when the photo was taken and the light of the day, the weather then (Open-Meteo reanalysis, indicative at about 25 km), and the Wikipedia lead when an article matches the place name. Each page ends with a **Sources** line. A photo that already has a description keeps it; all texts stay editable in the print layout afterwards.

## Compare two layers

**Diff** on a vector layer opens a submenu. **WFS source (updated)** appears when the layer was cloned from a WFS layer: it compares the layer with the current source and lets you save a merged copy. Below it are the other layers of the workspace you can compare with: WFS layers and GeoJSON vector layers, and, when the layer comes from a WFS type, only those of the same type. When you compare with another layer, your layer is on the left and the other layer is on the right. Select the arrow (←) in the margin of a changed block on the right to copy that change into your layer, or edit the left side by hand, and select **Save merged copy** to replace the data of your layer with the result. Its style, options and WFS source are not changed, and the other layer is not touched.

The **Diff** window has two views, chosen with the switch at the top right: **Readable** (the default) lists only the features that differ, each with a label, a status (**Changed**, **New** or **Only here**) and a button to use the other side's version, and **Code** shows the two GeoJSON files side by side. In the readable view you can filter by status, search by name or ID, open a feature to see which fields changed, and apply all the listed changes at once. The two views edit the same result, so **Save merged copy** works from either.

## Groups

A group is a row with a folder icon; its layers are listed under it. Add one with **Layer Group** in the add menu, or move a layer into a group with **Move to group** in its actions menu.

- Select the folder icon to close or open the group.
- The checkbox of a group shows or hides every layer in it. When you turn on a layer inside a hidden group, the group turns on again and the other layers keep their state. Turning off the last visible layer of a group turns the group off.
- The actions menu of a group has **Clone group**, **Copy group** and **Delete**.

**Clone group** adds a new group, named like the original with `_copy`, and a copy of each layer in it. Each copy keeps the visibility and the place in the order of the layer it came from, and its name ends in `_copy` too. Vector, WFS, raster and WMS layers are copied. Other kinds of layer are left out, and the message at the end says how many. A large group can take a few seconds, because each layer is copied in turn.

**Copy group** does the same, except that WFS and WMS layers are copied as they are and stay connected to their endpoint instead of becoming snapshots. Vector and raster layers are cloned as with **Clone group**.

## The layer you are editing

Drawing and editing tools write to one layer at a time. The map toolbar shows its name beside the pencil, and you choose another layer from that menu. In the Layers panel the same layer has a pencil mark and an accent along its left edge, and its attribute table shows an **Editing** label. Point at a layer name to read it in full.
