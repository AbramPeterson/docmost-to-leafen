# Docmost to Leafen Converter

Convert a **Docmost Markdown space export** into a **native Leafen archive**, directly in your browser.

Keep your nested notes organized, bring their attachments along, and optionally give parent pages folder icons—all without uploading your notes to a conversion service or an AI chat.

**One HTML file. No installation. No accounts. Local conversion.**

## Why this tool exists

Docmost exports notes as Markdown files, folders, attachments, and a `docmost-metadata.json` file. A generic Markdown or ZIP importer may not understand how these pieces belong together.

For example, a parent note can be represented by both `Video Notes.md` and a `Video Notes/` directory. If an importer creates a page for each independently, the result can include repeated page names, separate content and navigation pages, and misplaced attachments.

This converter reads Docmost’s metadata and builds explicit Leafen pages and parent relationships. A note becomes one page, with its content and children kept together.

> This is a Docmost-to-Leafen migration tool. It does not create a Notion export, and it is not a general converter for arbitrary Markdown ZIPs.

<img width="863" height="1014" alt="Documost to Leafen GUI" src="https://github.com/user-attachments/assets/5fbd8201-4363-48cd-b318-b14a623e444c" />

## What it does

- Creates one Leafen page for each exported Docmost note.
- Reconstructs parent/child relationships and sibling order from Docmost metadata.
- Includes original page creation and modification timestamps in the archive.
- Converts supported Markdown into Leafen blocks: headings, paragraphs, formatted text, lists, checkboxes, quotes, tables, code blocks, and more.
- Bundles local images and file attachments and connects recognized references to them.
- Converts recognized internal note links into Leafen page references.
- Places attachments not referenced by a note under **Additional attachments**, when needed.
- Optionally assigns a **📁 icon** to pages containing subpages.
- Checks the generated archive’s stream checksums, attachment checksums, page hierarchy, and block references before offering the download.
- Shows a local conversion report with counts and detected limitations.

## Structure examples

These are simplified examples. Actual names and nesting depend on your export.

### Original Docmost export

The downloaded ZIP may contain:

- **`docmost-metadata.json`** — page identities, parent relationships, ordering, and timestamps.
- **`Video Notes.md`** — the content of the parent note.
- **`Video Notes/`**
  - **`Random video notes.md`** — the content of a nested parent note.
  - **`Random video notes/`**
    - `Install Docker.md`
    - `Add to Nginx.md`
    - Associated attachment directories, if present.
- **`files/`** — attachment directories may also appear here or beside nested notes.

Docmost attachment paths may include leading or repeated slashes. The converter normalizes paths for lookup without extracting the ZIP onto your filesystem.

### Problematic generic import

An importer that handles the Markdown files and matching directories independently can produce something like:

- **Video Notes** — a page created from the Markdown file.
- **Video Notes** — a separate page created from the directory.
  - **Random video notes** — a page created from its Markdown file.
  - **Random video notes** — a separate page created from its directory.
    - Install Docker
    - Add to Nginx
- Attachment folders or files appearing as unrelated content.

The repeated names make navigation confusing. The parent note’s content may be separated from its children.

### Converted Leafen hierarchy

The converter uses Docmost’s metadata to produce:

- **📁 Your Space**
  - **📁 Video Notes** — parent note content and its children belong to one page.
    - **📁 Random video notes**
      - Install Docker
      - Add to Nginx

Folder icons are optional. These are Leafen pages with subpages, rather than filesystem folders. Each note keeps its own converted content, with its recognized images and attachments attached to that note.

### Generated archive structure

The output ZIP uses Leafen’s native archive layout:

| Entry | Purpose |
| --- | --- |
| `leafen/entities.ndjson` | Pages, content blocks, and their relationships. |
| `leafen/files.ndjson` | Attachment names, types, offsets, sizes, and checksums. |
| `leafen/files.bin` | Bundled attachment bytes. |
| `leafen/archive.json` | Format information, counts, checksums, and conversion limitations. |

The converter currently writes **Leafen archive format version 10**. Do not unzip or rearrange these entries before importing.

## Privacy: your notes stay on your PC during conversion

The downloaded HTML file contains the interface and converter source. Once you open it locally:

1. You select a ZIP from your computer.
2. Your browser reads and converts it in memory.
3. Your browser generates a new ZIP.
4. You save that ZIP to your computer.

The converter has:

- **No server or upload endpoint.**
- **No AI or external API calls.**
- **No analytics or tracking scripts.**
- **No external JavaScript libraries loaded from a CDN.**
- **No cookies, localStorage, or IndexedDB used to save your notes.**
- A Content Security Policy that blocks network connections from the page with `connect-src 'none'`.

You can disconnect from the internet after downloading the tool and still run the conversion. Your original Docmost export is read, not modified.

**Importing the result into Leafen is a separate step:** that sends the archive to the Leafen installation you choose. If you want the notes to remain on your PC throughout the process, import into Leafen running on that PC. Importing into a NAS, remote server, or hosted Leafen instance sends the notes there.

The downloaded archive contains your notes and attachments and is not encrypted by this tool. Handle it as you would the original export.

## How to run it

### 1. Download the converter

Download **`Docmost_to_Leafen_Local.html`** from this repository.

If GitHub displays the source code, use **Download raw file**. Save the actual HTML file, rather than the surrounding GitHub page.

### 2. Open it locally

Double-click the downloaded HTML file, or use **Open with → Google Chrome / Microsoft Edge**.

The browser address should begin with `file:///` when you open the downloaded copy.

There is no application to install, no command to run, and no local web server to start. Use a current Chrome or Edge browser.

### 3. Export a Docmost space

In Docmost:

1. Open the space you want to move.
2. Choose **⋯ beside Pages → Export space**, or **Space Settings → Settings → Export**.
3. Select **Markdown**.
4. Enable **Include attachments**.
5. Download the ZIP and leave it intact.

Repeat this process for each Docmost space you want to convert.

### 4. Convert the ZIP

In the local converter:

1. Choose your Docmost export ZIP.
2. Leave **Give pages containing subpages a 📁 icon** enabled, or turn it off.
3. Click **Convert locally**.
4. Wait for conversion and validation to finish.
5. Review the local report.
6. Click **Download Leafen archive**.

The output filename ends in `_Leafen_Import.zip`.

### 5. Import into Leafen

1. Open your target Leafen workspace.
2. Go to **Settings → Workspace → Import → Leafen**.
3. Select the converted ZIP.
4. Review the import prompts and complete the import.

An empty workspace accepts an archive directly. A workspace that already contains pages may open Leafen’s migration flow. Follow the prompts rather than replacing your existing workspace.

Check a few nested pages, images, attachments, and code blocks before deleting an earlier import or removing anything from Docmost.

## What does not transfer completely

| Item | Behavior |
| --- | --- |
| Comments and edit history | Not reconstructed from the Markdown export. |
| Original authors, members, and permissions | Not migrated. |
| Complex layouts, embeds, and diagrams | May need adjustment after import. |
| Hashtags | Retained as text; no structured tag property is created. |
| Links to specific headings | Recognized note links may resolve to the page instead of its heading. |
| Unrecognized internal links | May remain as links or text; automatic reconstruction is not guaranteed. |
| XML attachments | Receive a `.txt` suffix, such as `config.xml.txt`, without changing their bytes. |
| Empty or unsupported attachment types | May be excluded and counted in the report. |

A successful validation confirms structural and checksum checks. It does **not** guarantee that every exported feature will look identical in Leafen. Review important content after importing.

## Requirements and limits

- A current **Chrome or Edge** browser.
- A Docmost **Markdown space export ZIP** containing `docmost-metadata.json`.
- Enough available memory to process the export and generated archive.
- A Leafen version that accepts the generated native archive format.

There are no npm packages, Python packages, browser extensions, or API keys to install.

Encrypted ZIPs and ZIP64 archives are not supported. This version expects Docmost metadata and cannot infer the original hierarchy from an arbitrary collection of Markdown files.

The conversion engine was checked against a Docmost export containing **174 notes and 293 attachments**, plus a small nested-note example. Leafen import appearance still requires checking in the target installation.

## Troubleshooting

| Problem | What to check |
| --- | --- |
| No `docmost-metadata.json` found | Export a complete Docmost space as Markdown. Select the original export ZIP. |
| Markdown files do not match the metadata | Re-export the space. Avoid renaming, deleting, or rearranging entries before conversion. |
| Missing pictures or attachments | Re-export with **Include attachments** enabled, then inspect the conversion report. |
| Large export fails or the tab closes | Close other memory-heavy tabs and try a smaller export. |
| Repeated pages after importing again | A new import may create another copy. Check the previous import and Leafen’s destination options. |
| Leafen refuses the generated archive | Check your Leafen version and the exact error. Future format changes may require a converter update. |
| A page looks different from Docmost | Check the original note against its converted content. Markdown does not represent every Docmost feature. |

If you report a bug, share the error and a small example made with dummy notes. Do not attach your private workspace export to a public issue.

## Credits and license

Built using import-toolbox code from [Leafen](https://github.com/leafen-org/leafen), adapted to read Docmost metadata and run as a standalone local browser utility.

This combined converter is distributed under **AGPL-3.0-only**. The HTML includes the unminified JavaScript source, attribution, and license text.

This is an independent migration utility, not an official Docmost or Leafen product.
