# BCAA

Static viewer for the Wharton BCAA documents. There is no build step. Cloudflare Pages publishes the repository root.

## Tabs

| Tab | File | Hash |
| --- | --- | --- |
| Final report | [report.html](report.html) | `#report` |
| Elevator pitch IPS | [elevator-pitch-ips.html](elevator-pitch-ips.html) | `#pitch` |
| Trading notes analysis | [trading-notes.html](trading-notes.html) | `#notes` |
| Our client | [our-client.html](our-client.html) | `#client` |

[index.html](index.html) is the shell. Each document is a self-contained HTML file shown in an iframe. The rail labels use [Jost](https://fonts.google.com/specimen/Jost).

## Deploy

Connect the private repo in **Workers & Pages → Create → Pages → Connect to Git**. Grant the Cloudflare GitHub app access to this repository if it does not appear.

| Setting | Value |
| --- | --- |
| Production branch | `main` |
| Framework preset | None |
| Build command | leave empty |
| Build output directory | `/` (use `.` if the form rejects `/`) |

A private GitHub repo does not make the Pages URL private. `*.pages.dev` is public unless Cloudflare Access is enabled.

## Update a document

Replace the matching HTML file, commit, and push to `main`. Pages redeploys from that push.
