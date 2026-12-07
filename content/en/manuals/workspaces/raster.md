---
title: "Images and georeferencing"
description: "Place a scanned map or an image on the map, adjust it, and export it."
translationKey: "editor-raster"
weight: 65
appScreen:
  - "editor:raster"
contentStatus: verified
verifiedAgainst: "099b57a6"
---

Add the image from [Import](layers.md) in the Layers panel. A file that carries its own georeference is placed where it says. Otherwise Gaia tells you to align it with the georeferencer.

To open the tools, open the menu of a raster layer and select **Image & bounds**. The panel shows a preview of the image, its **Bounds**, its size, and the coordinate system of the map.

The icons at the top are **Georeference**, **Zoom to bounds**, **Download source**, **Export raster**, and **Edit image**.

## Georeference an image

1. Select **Georeference**. The image is on the left, and the **Reference** map on the right. Use **Search place…** to move the reference map.
2. Click a point on the image, then the same place on the reference map. This is one control point.
3. Add at least one more. The image is then previewed on the reference map.
4. Select **Apply** to move the image in the workspace. **Cancel** leaves it as it was.

**Similarity** is on at first: the image is moved, rotated, and scaled by the same amount in both directions. Turn it off and use three or more points to let the two directions scale separately. **Undo last point** removes the last control point.

## Adjust by numbers

Under **Transform**, set **Rotation**, the center, and the scale of the image. Under **Crop (px)**, give the part of the image to keep, in pixels. A value is applied when you leave its field.

## Edit the image

**Edit image** opens an image editor. When you save there, the edited image replaces the one the layer shows.

## Export

**Export raster** saves the layer as **GeoTIFF**, **PNG**, **JPEG**, or **GIF**. Select the format and the **Target projection**, then **Export**. To get the original file instead, use **Download source**.
