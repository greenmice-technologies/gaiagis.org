---
title: "History and versions"
description: "Save versions of a workspace, go back to one, share a preview, and produce layouts in a batch."
translationKey: "editor-history"
weight: 110
appScreen:
  - "/project/:id/editor?panel=history"
  - "editor:production"
contentStatus: verified
verifiedAgainst: "099b57a6"
---

Open the **History** panel from the strip on the left of the [editor](workspace-editor.md).

## Save a version

Select **Save version**. Gaia asks for a version name, which is required and unique in this workspace. For a **Public** workspace the dialog also has **Publish this version**, off until you turn it on; for a private one it tells you to set the workspace to Public first. When it is on, choose the files to produce with that version: HTML, Geospatial PDF, and GeoTIFF. Confirming stores the workspace as it is now and adds the version to the list, with the date and the name of who saved it. With publish on, the button reads **Publish** and that version becomes the published one.

A version is a snapshot kept in the list. It is separate from **Save** in the top bar, which stores your current work. In the list, **Live** marks the published version, and the files produced with a version are links under its name.

## Go back to a version

Open the menu on a version:

- **Restore** brings that version back into the editor. It replaces what you are editing now. The confirmation names the version and its date, and warns that unsaved changes are lost: save a version first to keep the current state.
- **Delete** removes the version and its files. Gaia asks you to confirm; it cannot be undone.

## Preview link

**Copy preview link** creates a link to the current draft, before you publish, and copies it. Anyone with the link can open it without an account. If the browser refuses to copy, the message shows the link so you can copy it by hand.

The preview link is not the published link. The published link is in this same view, under **Publish**, and only works once the workspace is Published and Public.

The workspace needs a **Slug** first. Set it in [Workspace settings](workspace-settings.md).

## Production

At the top of the panel, switch between **History** and **Production**. **History** lists versions and holds **Publish**. **Production** prepares saved layouts, freezes a version, and produces the outputs in one run. The History list marks that version **Frozen**. To save the map or the notebook to a file, open the **Export** panel. See [Share, preview, and export](share-and-export.md).

**Prepare templates**

1. Tick the layouts to include.
2. Optionally type a **Version name**.
3. Select **Prepare and freeze selected templates**.

**Produce a frozen version**

1. **Choose a frozen version**.
2. Optionally list the **Required labels**, separated by commas, and the **Maximum suppressed labels**.
3. Check the line under the options: it names the frozen version and the number of layouts that will be produced. **Start production (N)** stays disabled until a version and at least one prepared layout are chosen.
4. Select **Start production**.

**Follow a run**

Each run shows how many outputs are ready (for example *2 of 4 outputs ready*) and, when some failed, how many are *to recover*, above the status of every layout. Open **PDF** or **Quality report** on a finished layout. When a run ends with errors, **Resume unfinished outputs** produces only the missing ones. While a run is active the list refreshes by itself, and **Cancel** stops the run; once it ends the refresh stops.
