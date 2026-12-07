---
title: "Users"
description: "Create accounts, and change who can sign in and what they can do."
translationKey: "users"
weight: 20
appScreen:
  - "/admin/user-management"
contentStatus: verified
verifiedAgainst: "b865d80d"
---

Open **Administration**, then **Access**, then **User management**. The page is titled **Users**.

The list shows each account with its login and email, whether it is **Activated**, its profiles, its organizations, its language and the date it was created. Search by login, filter the list, or change its order with **Sort**.

## Create a user

Select **Create a new user** and fill in:

- **Login** and **Email**
- **First name** and **Last name**
- **Language**
- **Profiles** — what the user may do. See [Authorities](authorities.md).
- **Organizations** — the organizations the user joins, as a member

Select **Save**. The account is active at once, and Gaia emails the person a link to choose their password, so your installation needs working email. Every user also gets a personal organization.

## Edit a user

Open the menu of a user and select **Edit**. Select **Save** when you are done. If the change touches access — activating or deactivating the account, its profiles, or its organizations — a confirmation lists what changes and says it applies to this user across the whole platform. Select **Save** to confirm, or **Cancel** to leave the user as it was.

Removing an organization here removes the user from it. Organizations you keep leave the user's role unchanged.

## From the list

The menu of a user also activates or deactivates the account, immediately and without a confirmation, and deletes it. You cannot deactivate or delete your own account.

An account that is not activated cannot sign in.
