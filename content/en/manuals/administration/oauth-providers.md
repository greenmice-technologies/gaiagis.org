---
title: "OAuth providers"
description: "Let people sign in with an account from another service."
translationKey: "oauth-providers"
weight: 20
appScreen:
  - "/admin/oauth-providers"
contentStatus: verified
verifiedAgainst: "b865d80d"
---

Open **Administration**, then **Access**, then **OAuth Providers**.

A provider lets people sign in with an account they already have elsewhere. The list is empty until you add one.

## Before you start

Register your Gaia with the provider, which gives you a client ID and a secret. The redirect address to declare there is the address of your Gaia followed by `/api/oauth2/callback/` and the **Code** you will give the provider here, for example `https://maps.example.org/api/oauth2/callback/google`.

## Add a provider

Select **Create a new OAuth Provider** and fill in:

- **Code** and **Name** — how the provider is identified and shown
- **Icon URL** — the picture on its sign-in button
- **Client ID** and **Client Secret**
- **Authorization URI**, **Token URI**, and **User Info URI**
- **Scopes**, for example `openid email profile`
- **Email attribute**, **Name attribute**, and **Picture attribute** — where to find these values in what the provider returns
- **Enabled** — whether the provider appears on the sign-in page

Code, name, client ID, client secret, authorization URI and token URI are required.

Select **Save**. When you save a provider that already exists, a confirmation says whether people can sign in with it afterwards, and that the change applies to every user as soon as you save.

The list can be searched, sorted and filtered by **Enabled**, and the menu of a provider opens or edits it.
