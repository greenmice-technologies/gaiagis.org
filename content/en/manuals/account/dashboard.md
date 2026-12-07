---
title: "Dashboard"
description: "Your starting page: add data, return to a workspace, switch organization, and see the context of a place."
translationKey: "dashboard"
weight: 10
appScreen:
  - "/"
contentStatus: verified
verifiedAgainst: "099b57a6"
---

The dashboard is the first page you see after signing in. To return to it, select **Dashboard** in the sidebar.

## At a glance

Beside the greeting, four figures show **Workspaces**, **Layers**, **Assets**, and **Storage**. Select **Workspaces** to open [My workspaces](../workspaces/my-workspaces.md). When storage has a limit, a small bar shows how much of it is used.

## Add data from the dashboard

The box under the header reads **Paste GeoJSON, KML, GML or WKT, or attach a file…**.

1. Paste your data, or select the paperclip to choose one or more files.
2. Under **Add to**, select **New workspace**, or pick one of your workspaces. Type in **Search workspaces…** to find it by name.

Gaia opens the [editor](../workspaces/workspace-editor.md) of that workspace and imports the data there. See [Layers](../workspaces/layers.md).

## Your workspaces

Switch the list between three views:

| View | What it lists |
| --- | --- |
| **Recent** | Workspaces you created, last changed first. Selecting one opens the editor |
| **Drafts** | The ones among yours that are still drafts. Selecting one opens the editor |
| **Published** | Published workspaces, including those other people created. Selecting one opens the [viewer](../workspaces/workspace-viewer.md) |

Each view shows up to five workspaces of the current organization. For instance administrators, **Published** covers every organization.

- **Search workspaces…** above the list: type a name and press Enter to open [My workspaces](../workspaces/my-workspaces.md) filtered by it.
- **View all** opens the full list, with the same filter for **Drafts** and **Published**.
- **Create a new Workspace** creates a workspace and opens it in the editor. If you belong to more than one organization, a dialog first names the organization where the workspace will be created. Select **Create here** to continue, or **Change organization** to open [My organizations](../organizations/my-organizations.md) and switch.

## First visit

Until there is a workspace to show, the list is replaced by **Get started**, with three steps: create a workspace, add your data, and publish. Select **Create a new Workspace** to begin, or **Follow the tutorial** to open the [first workspace tutorial](/en/tutorials/01-first-workspace/).

## Context of a place

The sparkles button beside the greeting turns on the context of a place. It is off until you select it, and your browser then remembers the choice. Gaia asks the browser for your position and shows the weather, the local time, and the name of the place.

Select the place name, or **Set a place**, to search for another place. **Use my location** goes back to your own position.

When there are Wikipedia articles around the place, **Nearby** appears. Open it to browse them:

- Select an article to read it in a window. **Dismiss suggestion** removes one you do not want.
- **Show on map** places the articles on a map. Move the map and select **Search this area** to add the articles of that area.
- **New context workspace** creates a workspace with a base map and a layer of points for the articles.

These features use public services outside your installation. See [Network requirements](/en/#network).

## My organizations

Up to five of the organizations you belong to, with your role in each. The one you are working in is marked **Current**; select **Switch** on another to work there. **View all** opens [My organizations](../organizations/my-organizations.md).
