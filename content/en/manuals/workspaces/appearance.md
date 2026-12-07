---
title: "Theme"
description: "Workspace colours, fonts and chart palette used by public pages, charts and new layers."
translationKey: "editor-appearance"
weight: 75
appScreen:
  - "editor:design-tokens"
contentStatus: verified
verifiedAgainst: "099b57a6"
---

Select **Design** in the strip on the left of the [editor](workspace-editor.md). The **Theme** panel sets the theme of the workspace: brand colours, fonts, corner radius, chart colours and the default colours of new map layers. The theme is used by the public page, by charts in the editor and in the HTML export, and by new map layers. Existing layers keep their style.

## Start from a base colour

**Base colour** is the colour of the workspace. Lists and a cover without a picture use it. It is edited only here.

- Choose a **Harmony** (**Analogous**, **Monochrome**, **Complementary**, **Split-complementary** or **Triadic**) and select **Generate palette**. The base colour becomes the primary colour, and the other colours, chart colours and layer colours follow from it.
- **Brand** generates the palette from the primary colour, or from the colour of the application when the workspace has none.
- **From image** takes the colours from a picture you choose.

## Adjust the theme

- **Primary**, **Secondary**, **Accent**, **Background**, **Surface**, **Text**, **Muted** and **Border** colours. The **×** beside a colour clears it.
- **Heading font**, **Body font** and **Monospace font**.
- **Corner radius (rem)**, from 0 to 3.
- **Chart colors**, up to 12.
- **Layer fill**, **Layer outline**, **Line** and **Label** for new map layers.

## Save

Changes are a draft until you select **Save theme**, the check in the panel header. **Revert changes** beside it goes back to the saved theme. Charts preview the draft; new layers keep the last saved theme until you save.

Only admins and owners of the organization can change the theme. Other people see the panel read-only.

## Print layouts

A new print layout starts from these colours and fonts when they are set. The **Styling** tab of Layout Studio adjusts the kit of that layout, and **Use workspace appearance** copies the theme into it again. If you change the theme after creating a layout that used it, that tab says so and offers **Update kit from workspace**. The pages change only when you select **Apply to document**.
