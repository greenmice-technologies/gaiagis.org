---
title: Home
description: Analyse geographic data with SQL, design the map, and publish or print the result from one workspace with Gaia GIS, the self-hosted web GIS.
translationKey: home
contentStatus: canonical-en
build:
  list: never
---

<section id="overview" class="chapter">

<p class="kicker">Product</p>

## From geographic data to work people can use

Gaia GIS gives data analysts and teams one browser workspace to prepare geographic data, explore questions, and deliver the results. Build a map, explain the findings in a notebook, and produce the page or printed sheet your audience needs.

Run Gaia on your own infrastructure, with access managed through your organization. Your map, analysis, and supporting files stay together as the project develops.

### Start with the result you need

<ul class="cards">
<li><strong>An analysis to explain.</strong> Use a notebook to bring the question, visual evidence, and conclusions into one document.</li>
<li><strong>A map to distribute.</strong> Build a layout for a report, presentation, or printed sheet.</li>
<li><strong>A project to publish.</strong> Prepare a public workspace page that brings the map and notebook together.</li>
</ul>

[See completed examples](/en/use-cases/)

</section>

<section id="layers" class="chapter">

<p class="kicker">Layers</p>

## Turn the data you have into the map you need

Gaia GIS brings geographic files, coordinate tables, and external map services into a browser workspace. Inspect the data, correct features, and choose how each layer tells its part of the story.

<figure>
<img class="screenshot" src="/images/home/style.webp" width="1400" height="939" alt="A Gaia GIS map of Europe styled in classes, with the list of value ranges beside it" loading="lazy" decoding="async">
<figcaption>A map styled in classes, with its value ranges.</figcaption>
</figure>

### Start with your existing files

Import common vector and raster formats, including Shapefile, GeoPackage, GeoJSON, KML, GPX, and GeoTIFF. Turn a CSV or Excel table with latitude and longitude columns into a point layer to see where your records are located.

Add layers from external WMS or WFS services when you need reference data alongside your own. Gaia consumes those services; it does not publish WMS or WFS endpoints.

### Work on the map and the data behind it

Draw and edit points, lines, and areas. Open the attribute table to filter records, select features, and update values. Moving between geometry and attributes helps you understand what each feature represents before you use it in an analysis or report.

You can also georeference a scanned map or image to position it alongside other geographic layers.

### Make the important differences visible

Choose colors, symbols, and labels, apply styling rules, or group values into classes. Show ranges, distinguish categories, and give readers a visual key to the data. Changes appear on the map as you work.

Import and export styles in SLD, QGIS, and Mapbox formats. Styling tools are still being refined, so check the appearance of imported styles against your source.

### Put the map to work

Use your layers in a [notebook](#notebook) to explain the findings, or in a [print layout](#print) to prepare a sheet for distribution. Export workspace data as GeoPackage when the next step belongs in another tool.

See how [the Northhaven workspace](/en/use-cases/aviation-chart/) layers routes, point symbols, and translucent airspace sectors on one map.

[Follow the layers tutorial](/en/tutorials/02-layers/) · [Read the styling guide](/en/manuals/workspaces/styles/)

</section>

<section id="notebook" class="chapter">

<p class="kicker">Notebook</p>

## Give your map a story readers can follow

A map can reveal a pattern. The explanation makes that pattern useful. Gaia GIS notebooks bring your question, analysis, and conclusions into one document alongside the map, so readers can understand both what you found and how you reached it.

<figure>
<img class="screenshot" src="/images/product/notebook.webp" width="1380" height="930" alt="A Gaia GIS notebook beside its map, with text, a scatter chart, and the block menu" loading="lazy" decoding="async">
<figcaption>A notebook beside its map.</figcaption>
</figure>

### Keep the analysis close to the explanation

Use SQL queries to explore your data and present the results as a table, map, or chart. Add text to explain the question, the method, and what the result means. Include map layers and snapshots wherever geographic context helps the reader.

Build an analytical brief, a project report, or a public explanation without separating the narrative from the workspace that supports it.

### Choose the evidence your reader needs

- **Tables** let readers inspect the values behind a finding.
- **Maps** show where features and patterns occur.
- **Charts** make comparisons and distributions easier to read.
- **Snapshots** capture a particular map view for your explanation.

Combine these with headings, images, lists, and attachments to give the document a clear path from question to conclusion.

### Review before you publish

Save named revisions at meaningful stages and restore an earlier version when needed. Create a preview link to let someone review a draft before you publish it. Anyone with that link can access the preview, so share it with the intended reviewers.

### Deliver the findings in the right format

Publish a public workspace page for readers to explore, export the notebook as HTML, or create a PDF for a report or handover. Choose the format that fits how your audience will use the work.

See the [Natural Earth notebook example](/en/use-cases/population-notebook/) for the query, map, and results from a sample dataset.

[Read the notebook guide](/en/manuals/workspaces/notebook/) · [Explore sharing and export](/en/manuals/workspaces/share-and-export/)

</section>

<section id="print" class="chapter">

<p class="kicker">Print</p>

## Make your map ready for the handover

A finished map needs enough context to stand on its own. Gaia GIS helps you turn a workspace into a sheet for a report, presentation, or printed reference, with the legend, scale, and explanation your audience needs.

<figure>
<img class="screenshot" src="/images/use-cases/northhaven-chart.webp" width="1357" height="961" alt="A map sheet exported from Gaia GIS, with a map frame, scale bar, and symbols on fictional geography" loading="lazy" decoding="async">
<figcaption>A sheet exported from a print layout, on fictional geography.</figcaption>
</figure>

### Build the page around the map

Start with the default layout or arrange your own in the layout editor. Add map frames, legends, scale bars, and north arrows, then complete the sheet with text, images, tables, charts, and shapes.

Keep the title, map, and supporting information together so the exported page remains understandable away from the editor.

### Choose PDF or GeoPDF

Export a PDF for sharing and printing, or choose GeoPDF to retain geographic information for use in compatible software. Set the export resolution to suit the intended output.

For a report that needs a longer written explanation, pair your map sheet with a [notebook](#notebook) exported as HTML or PDF.

### Produce a set from one frozen edition

When a delivery includes several sheets, freeze a version of your data and layouts, then produce multiple prepared layouts in one run. The job uses those frozen inputs, keeping that delivery tied to the edition you selected even as work continues.

Use this workflow for a set of project maps, location sheets, or other deliverables that need to belong to the same edition.

See the [Northhaven en-route chart](/en/use-cases/aviation-chart/) for a finished example and download the GeoPDF.

[Read the print layout guide](/en/manuals/print-layouts/) · [Request access](#access)

</section>

<section id="workspaces" class="chapter">

<p class="kicker">Sharing</p>

## One home for the map and the work behind it

Gaia GIS workspaces keep a project's map, layers, notebook, print layouts, and supporting files together. Return to the analysis with its context intact, and choose how to deliver the finished work.

### Work within your organization

Access follows organization membership and roles. Viewers can read, members can edit content, and admins and owners can manage visibility and membership. A private workspace is available within its organization according to those roles; private does not mean visible only to its creator. Instance administrators also retain administrative access.

### Decide when the work becomes public

Public visibility and publication are separate choices. A workspace must be both **Public** and **Published** to appear in the public catalog and be available on its public page. Setting it to Public while it is still a draft does not publish it.

For a review before publication, create a preview link. Treat that link as access to the draft and share it only with the people you want to review it.

### Match the handover to the audience

<ul class="cards">
<li><strong>Public workspace page.</strong> Share the map and notebook with readers outside your organization.</li>
<li><strong>Notebook as HTML or PDF.</strong> Deliver the explanation and analysis as a document.</li>
<li><strong>Print layout as PDF or GeoPDF.</strong> Deliver a composed map sheet.</li>
<li><strong>Map as GeoTIFF.</strong> Take a georeferenced map image into another workflow.</li>
<li><strong>Data as GeoPackage.</strong> Continue working with your geographic data in compatible tools.</li>
</ul>

See [the Natural Earth workspace](/en/use-cases/population-notebook/) for a map and an analytical notebook built around the same data.

[Read the workspace guides](/en/manuals/workspaces/) · [Learn how sharing works](/en/manuals/workspaces/share-and-export/)

</section>

<section class="why">

## Why Gaia GIS

<ul>
<li><strong>One project, in one place.</strong> Layers, queries, notebooks, and print layouts stay together in a workspace.</li>
<li><strong>On your infrastructure.</strong> You run the installation and manage its users and stored data.</li>
<li><strong>Standard formats.</strong> Import GeoPackage, Shapefile, GeoJSON, or GeoTIFF, and take your data out as GeoPackage.</li>
</ul>

</section>

<section id="access" class="chapter">

<p class="kicker">Request access</p>

## Run Gaia GIS on your infrastructure

Gaia GIS runs on your computer or your organization's servers, and people work with it through a browser. Your organization manages the installation, its users, and its stored data. There is no hosted service to sign up for.

Administrators can set the application name, logo, and colors to suit the organization using it. Standard import and export formats help you use Gaia alongside your existing tools.

### Ask for access

The application packages are not available for public download. Access is given on request.

**[Request access by email](mailto:info@greenmice.it?subject=Gaia%20GIS%20access%20request)**

Write to [info@greenmice.it](mailto:info@greenmice.it) and tell us:

- what kind of data you work with, and the result you want to produce
- where you plan to run Gaia GIS
- how many people will use it

<details id="network">
<summary>Network requirements</summary>

Feature Spotlight, in the attribute table, asks public services for context about a feature: OpenStreetMap Nominatim for the place name of a point, Open-Meteo for weather, and Wikipedia and Wikidata for the articles. The context on the dashboard, and the context text of a photo atlas, use these services too. The Gaia server makes these requests, so it needs outbound HTTPS access to `nominatim.openstreetmap.org`, `api.open-meteo.com`, `archive-api.open-meteo.com`, `*.wikipedia.org` and `query.wikidata.org`. In the user's browser, the satellite view and the planisphere load map tiles from `server.arcgisonline.com` and `tile.openstreetmap.org`, the dashboard map loads tiles from `tile.openstreetmap.org`, and article pictures come from `*.wikimedia.org`. Without that access the affected cards report that they are unavailable, and attribute editing keeps working. Articles open in a window inside the editor, which frames `https://*.wikipedia.org` in the user's browser; the default content security policy allows it, and if you set your own policy, add that host to `frame-src`, otherwise the window stays empty and the article is still available through **Open in new tab**.

Each user can make 120 Spotlight requests per minute (opening one feature, or turning on the dashboard context, makes three, plus one more for the text of the nearby articles); change the limit with `APPLICATION_FEATURE_SPOTLIGHT_RATE_LIMIT_PER_MINUTE`, where `0` removes it. Set `APPLICATION_FEATURE_SPOTLIGHT_ENABLED=false` to turn Spotlight off, and `APPLICATION_FEATURE_SPOTLIGHT_USER_AGENT` to identify your installation, with a contact address, to those services.

</details>

### Create your first workspace

Once Gaia GIS is running, set the application name, logo, and colors in Settings, then start with a small dataset and a clear output in mind: a map, an analytical notebook, or a printed sheet.

**[Follow the first workspace tutorial](/en/tutorials/01-first-workspace/)** · [Browse the documentation](/en/manuals/)

</section>

<section id="faq" class="chapter">

<p class="kicker">FAQ</p>

## Common questions

<details>
<summary>What can I use Gaia GIS for?</summary>

Use Gaia GIS to prepare geographic data, build and style maps, explain findings in a notebook, and produce pages or files for others to use. It is designed around the path from source data to a map, an analytical document, or a printed sheet. [Explore the product](#overview).

</details>

<details>
<summary>Do I need to install software on every user's computer?</summary>

Gaia is installed on a computer or server; users then access that installation through a browser. The application packages are given [on request](#access).

</details>

<details>
<summary>Is there a hosted version?</summary>

No. Gaia is self-hosted. You or your organization operate the installation and manage the infrastructure, access, and stored data.

</details>

<details>
<summary>Can I use existing geographic data?</summary>

Yes. Import formats such as GeoPackage, Shapefile, GeoJSON, KML, GPX, and GeoTIFF. CSV and Excel tables with latitude and longitude columns can become point layers. You can also consume external WMS and WFS services; Gaia does not publish those services itself.

</details>

<details>
<summary>Do I need SQL to use Gaia?</summary>

You can import data, edit and style maps, write notebook text, and prepare print layouts through the interface. SQL is used for notebook query blocks when you want to explore data and show the results as tables, maps, or charts.

</details>

<details>
<summary>Can I keep a project private?</summary>

Yes. A private workspace is accessible within its organization according to membership roles, with administrative access retained by instance administrators. It is not a personal workspace visible only to its creator. Public visibility alone does not publish a draft: a workspace must also be Published to be available publicly.

</details>

<details>
<summary>Can someone review my work before I publish it?</summary>

Yes. You can create a preview link for a draft. Anyone with that link can access the preview, so share it only with the intended reviewers. Named revisions let you save milestones and restore an earlier version.

</details>

<details>
<summary>What can I deliver to someone who does not use the editor?</summary>

Publish a public workspace page, export a notebook as HTML or PDF, or create a map sheet as PDF or GeoPDF. You can also export the map as GeoTIFF and the workspace data as GeoPackage. [Compare sharing and export options](#workspaces).

</details>

<details>
<summary>Who manages the data in an installation?</summary>

The person or organization operating it manages its accounts, workspaces, and stored files. Connections to external map or identity services depend on the configuration and services you choose. Administrators can point the application's legal and support links to their own pages in Settings.

</details>

<details>
<summary>Is self-hosted the same as open source?</summary>

No. Gaia GIS is distributed for self-hosted installation; the application source code is not public. Access to the application packages is given [on request](#access).

</details>

<details>
<summary>Where can I find help?</summary>

Follow the [tutorials](/en/tutorials/) for a first workflow, consult the [guides](/en/manuals/) for individual tools, or [contact us](#contact) about your use case or installation.

</details>

</section>

<section id="contact" class="chapter why">

<p class="kicker">Contact</p>

## Tell us what you want to do with your data

Evaluating Gaia GIS for a project or preparing an installation? Write to [info@greenmice.it](mailto:info@greenmice.it) with your question. Write to us as well to request access, to ask what the product can do, or to report anything unclear in the guides.

To help us understand your needs, include the kind of data you work with, the result you want to produce, and where you plan to run Gaia. For an installation question, mention the step you reached and any error message, with passwords and other secrets removed.

If you already have an installation, the [guides](/en/manuals/) explain the main workflows.

<details id="about">
<summary>Company details</summary>

Greenmice Technologies S.r.l., based in Rome, Italy, publishes Gaia GIS and this website.

- Company: **Greenmice Technologies S.r.l.**
- Address: Piazzale delle Provincie 8, 00162 Rome, Italy
- Mobile: <a href="tel:+393283615959">+39 328 3615959</a>
- VAT ID: 14580451004
- Share capital: EUR 50,000.00 fully paid

</details>

</section>
