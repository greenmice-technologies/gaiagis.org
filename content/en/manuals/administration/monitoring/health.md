---
title: "Health"
description: "Check that the application and the services it depends on are running."
translationKey: "health"
weight: 20
appScreen:
  - "/admin/health"
contentStatus: verified
verifiedAgainst: "b865d80d"
---

Open **Administration**, then **Monitoring**, then **Health**. The page is titled **Health Checks**.

It lists the application and the services it depends on, such as **Database**, **Email** and **Disk space**, each with its status: `UP`, `DOWN`, `OUT_OF_SERVICE` or `UNKNOWN`. The menu of a row opens its details. The refresh button at the top checks again.

## When there is nothing to show

- If the application reports no health checks, the page says **No health checks available**.
- If the check fails, the page says that health could not be checked and offers **Try again**. If an earlier result was already on screen, it stays, and a message warns that it may be out of date.
