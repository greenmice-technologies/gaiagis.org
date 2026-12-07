---
title: "Configuration"
description: "Read the configuration the application is running with."
translationKey: "configuration"
weight: 30
appScreen:
  - "/admin/configuration"
contentStatus: verified
verifiedAgainst: "b865d80d"
---

Open **Administration**, then **Monitoring**, then **Configuration**.

The page shows the configuration of the running application:

- **Spring configuration** — the properties grouped by prefix, with the number and names of the properties in each group
- Below it, each property source with its keys. Values are masked, so secrets are not shown

**Filter (by prefix)** narrows the first list, and **Sort** orders it. The page is read-only: to change a value, change the configuration of the installation and restart.

If the configuration cannot be loaded, the page says so and offers **Try again**.
