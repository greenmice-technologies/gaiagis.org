---
title: "My workspaces"
description: "The list of your workspaces: create, find, and open them."
translationKey: "my-workspaces"
weight: 10
appScreen:
  - "/project"
  - "/project/new"
contentStatus: verified
verifiedAgainst: "099b57a6"
---

Select **My workspaces** in the sidebar. The list is the workspaces of the organization marked **Current**. Switch organization to see the workspaces of another one you belong to. Instance administrators see the workspaces of every organization.

## Create a workspace

Select **Create a new Workspace**. Gaia creates a private draft, named **Unnamed Workspace #** followed by a number, and opens it in the [editor](workspace-editor.md). You rename it later, in [Workspace settings](workspace-settings.md).

Select **Import workspace** to open a workspace file (`.gaia.zip`) exported from this Gaia or another one. Gaia creates the workspace and opens it in the editor. If the file is not a valid workspace package, a message says so. The imported name can match the original. The address (slug) is new.

If you belong to more than one organization, creating or importing first shows a dialog that names the organization where the workspace will be created.

## Find a workspace

- **Search workspaces...** filters the list by name.
- Filters narrow it by status (**Published**, **Draft**, **Archived**), visibility (**Public**, **Private**), language, category and tags. Category and tags appear once some exist.
- **Sort** orders the list by name, status, visibility or language.
- **List** and **Grid** switch between compact rows and cards.

Each workspace shows its status, its visibility and the date of the last change. At the bottom of the list you can change how many workspaces are shown and move between pages.

## Open a workspace

Select a workspace to open it in the editor. In **List**, the menu at the end of each row has **View**, **Open editor**, **Export**, **Duplicate**, and **Delete**. The cards in **Grid** have no menu.

**Duplicate** asks you to confirm, then makes a private copy of the workspace — layers, files, layouts, assets, and resources — and opens that copy in the editor.

## Delete workspaces

Select **Delete** in the menu of a row, or tick the checkboxes of several workspaces, in **List** or **Grid**, and select **Delete** above the list. The checkbox above the list selects every workspace on the page. Gaia asks you to confirm. A deleted workspace cannot be restored.

Only admins and owners of the organization can delete a workspace.

## Move a workspace to another Gaia

On a row, open the menu and select **Export**. Gaia downloads a `.gaia.zip` file with the notebook, the layers, the styles, the print layouts, and the files stored in the workspace. Remote connections (WMS, WFS, tiles) stay as links to the original server.

On the other Gaia, select **Import workspace** and choose that file.
