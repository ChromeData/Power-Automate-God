# 05 · Weekly giving digest

**Before:** Each week a person exported the recent gifts, looked up every donor, campaign, fund and appeal by hand, pasted it all into the report template and sent the file around.

**After:** The flow runs every Thursday afternoon. It pulls the week's gifts, turns every id into a readable name, builds a dated report from the template, saves it to the owner's cloud drive and emails the owner the link. If there are no gifts, it stops quietly. If anything breaks, the owner gets an alert.

```mermaid
flowchart TD
    A[Thursday afternoon] --> B[Pull recent gifts]
    B --> C{Any gifts?}
    C -- no --> Z[Stop, no file, no email]
    C -- yes --> D[New dated copy of the template]
    D --> E[For each gift, one at a time:<br/>donor, campaign, fund, appeal,<br/>soft credit, fundraiser, custom fields]
    E --> F[Spreadsheet script adds the row]
    F --> H[Email the owner the link and gift count]
    A -. any failure .-> X[Alert the owner]
```

## How it works

**Ids become names.** The gift list mostly holds ids. For each gift the flow looks up the donor, campaign, fund, appeal, soft-credit donor and fundraiser, and only when that id is present. Each name resets before every gift, so one gift's name never leaks into the next row.

**A script writes the rows.** A spreadsheet script owns the layout and the business rules. For example, it reads the gift's custom fields to decide the corporate-card column. The flow passes data in. It never formats cells.

**One gift at a time.** The loop runs in order, not in parallel, because every row goes into the same workbook.

**Private until reviewed.** The report is named by date and stays in the owner's own drive. Nothing is written to the shared library, so no one else is notified by a library alert. The owner reviews it before sharing.

**The link comes to you.** The email gives the gift count and opens the report straight in the browser.

**Settings, not edits.** The template path, output folder and recipient are flow parameters. Moving the template or adding a recipient doesn't mean rewiring steps.

**Failures reach a person.** If the main branch fails or times out, the owner gets an email that points to the run.

## Parts, by role
Donor database · cloud spreadsheet and spreadsheet script · document library · email · scheduled flow
