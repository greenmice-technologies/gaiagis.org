---
title: "Metrics"
description: "See how the application uses memory, threads and the processor, and how its requests perform."
translationKey: "metrics"
weight: 25
appScreen:
  - "/admin/metrics"
contentStatus: verified
verifiedAgainst: "b865d80d"
---

Open **Administration**, then **Monitoring**, then **Metrics**.

The page, titled **Application Metrics**, shows how the application is running:

- **JVM Metrics** — memory, threads (**Expand** opens the thread dump) and, under **System**, uptime, start time, processor use, system load and open files
- **Garbage collections**
- **HTTP requests (time in millisecond)** — how many requests returned each status code, and how long they took
- **Endpoints requests (time in millisecond)** — the count and average time for each endpoint
- **Cache statistics** and **DataSource statistics**, when the application reports them

Use it to see whether the application is under load. To change what the application writes to its logs, use [Logs](logs.md).

While the figures load, the page says it is updating. If they cannot be loaded, it says so and offers **Try again**. Use the refresh button at the top to update the figures.
