# wbr-procurecon-page-sections-2026

The 2026 rebrand of WBR's ProcureCon event sites: a new base template, redesigned page sections, a generator for event listings, and the sponsorship opportunities page rolled out across six ProcureCon events.

| Folder | What it is |
|---|---|
| `base-template/` | Rebranded ProcureCon base page and stylesheets |
| `you-need-section/` | "You need" section: two design options, a side-by-side comparison, and the final rebuild |
| `events-generator/` | Tool that builds the upcoming-events section from live event pages (v1 and v2), with a small PHP fetch proxy |
| `opportunities-page/original/` | The opportunities page before the rebrand |
| `opportunities-page/template/` | The rebranded opportunities page template |
| `opportunities-page/outputs/` | The template filled in for each event: cs, it, marketing, mro, travel, west |
| `full-event-page/` | A complete rebranded event page, split into CMS content blocks |

Built with HTML, CSS, JavaScript/jQuery and Bootstrap for WBR's in-house CMS (2026).

**Notes**
- Images and logos load from CMS paths (`/UploadedFiles/...`), so they only appear on the live event sites, not when the files are opened locally.
- `events-proxy.php` fetches any URL it is given; it is meant for local/internal use and would need an allowlist before being deployed publicly.
