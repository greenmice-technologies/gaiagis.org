---
title: "Connections"
description: "Connect to external WMS and WFS servers and add their layers."
translationKey: "editor-connections"
weight: 80
appScreen:
  - "/project/:id/editor?panel=endpoints"
contentStatus: verified
verifiedAgainst: "099b57a6"
---

Open the **Connections** panel from the strip on the left of the [editor](workspace-editor.md).

A connection is an external map server. Gaia reads WMS and WFS services; it does not publish them.

## Add a connection

1. Paste the address of the server into the box at the bottom of the panel (**Filter or paste URL...**), and select the **Add connection** suggestion, which shows the type Gaia detected. You can also select **+** in the box to start from a blank form.
2. Enter a **Name**, check the **URL** and the **Type** (WMS, WFS, WCS, HTTP or OTHER).
3. Select **Save**.

The box can also list **Shared connections**. Selecting one adds a copy of it to the workspace.

Adding a connection only adds a **source** to the workspace. Nothing appears on the map yet. Open the connection and select a layer to add it to the map. Only WMS and WFS can be browsed; other types are stored only.

If saving fails, the dialog says so and keeps what you typed.

## Authentication

A connection can sign in to the remote server. Set **Authentication** to **Basic**, **Header**, or **Query parameter** and enter the secret. Gaia stores the secret encrypted and does not show it again. Leave the secret blank when you edit the connection to keep the saved one.

Layers you add after authentication is set are requested through Gaia, which attaches the secret; the secret stays on the server. A layer already on the map stays as it was until you add it again.

Those layers load only for signed-in users who can open the workspace. On a published public workspace that means every signed-in user of your installation, so use an account on the remote server that has access only to data you are willing to show them. Visitors without an account do not see these layers.

## Find, edit and delete

The box at the bottom also filters the connections of the workspace by name, address or type. Each row has buttons to edit and delete the connection. Gaia asks you to confirm a deletion; layers already added to the map stay.

## When a connection does not load

If the server cannot be read, the connection shows the reason, with **Retry** and **Edit connection**. Edit opens the dialog with the saved values, so you fix the address without adding the connection again.
