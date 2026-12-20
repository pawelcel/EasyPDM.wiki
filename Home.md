# EasyPDM Wiki

EasyPDM is where your Parts and Assemblies get one, shared order for the whole team:
every item has its own number, revision, status and change history, and assemblies get
a ready-made bill of materials (BOM). No more `bracket_v3_FINAL_FOR_REAL.SLDPRT` on a
shared drive and the question "which version is the current one?". Macros, menus and a
plugin for **SolidWorks**, **FreeCAD**, **SolidCraft** and **MitCad** send and
fetch files straight from within the CAD program — everything else (the browser app, material/manufacturer
catalogs, BOM) works the same regardless of what you design in.

Want to try it before installing anything? There's a public demo, database reset daily:
**https://easypdmdemo.celmer.info/** — log in as `admin`, password `admin`.

## What it gives you

- **One number, one history** — every Part and Assembly gets an automatically assigned
  number no one else will ever get again, with a full history of who changed what, when,
  and which revision is current.
- **Instant bill of materials** — an assembly shows its own components with quantities,
  material, manufacturer, order numbers — ready to export to CSV.
- **Shared catalogs** — materials, processes, manufacturers, and clients, picked from a
  list instead of retyped by hand every time.
- **Documentation in several languages** — a project can be multilingual: item names and
  processes carry translations, and documents follow the project's main language.
- **Drawing sheets filled in for you** — in FreeCAD and SolidWorks the title block (name
  with translations, revision, material, processes, revision table, company logo) is filled
  in straight from EasyPDM, and who drew and who approved the drawing are written into its
  PDF when it goes to review and when it is released. An assembly drawing in FreeCAD gets a
  parts list, numbered as the structure in EasyPDM, and its balloons the same numbers.
- **Search across the whole company database**, not just the current project.
- **Item locking** — while you're working on something, no one else can overwrite your
  changes without your consent.
- **Who did what, in plain sight** — every file, revision, price and property change
  shows the first and last name of the person behind it.
- **Client verification** — a per-project record of what the client said about each
  released item, with the confirming e-mail attached, so "did they actually accept it?"
  stops being a question for someone's memory.
- **Notifications** — a bell icon shows what needs your attention.

## Video series

On YouTube, [the whole playlist](https://www.youtube.com/playlist?list=PLe2vSF7-ieUA):

1. [What a PDM is and why EasyPDM](https://youtu.be/OaqyJQCHkt4)
2. [Installation — Windows, Docker or Linux](https://youtu.be/ZwAWCJN9tWg)
3. [Projects and structure](https://youtu.be/ZB3pXQY6-e0)
4. [From CAD to PDM — the upload macro](https://youtu.be/vMQPxwWQrGc)
5. [A whole assembly — upload, download, update and drawings](https://youtu.be/vXHYbRlPu_s)
6. [Every field of a part — statuses, locks, materials and processes](https://youtu.be/JxMLm7bmuck)
7. [PDM → Drawing — the title block fills itself in](https://youtu.be/ZJiMQNJRsB0)
8. [BOM and documentation — the bill of materials nobody retypes](https://youtu.be/mJW8TSQ7EpU)
9. [Client — who you design for](https://youtu.be/hkTmkpIT-MA)
10. [Client verification and My work — who signed off, who does what](https://youtu.be/cAq8tcFrdJ8)

## Where to go next

- **[Installation](Installation)** — Windows, Linux (Docker or native), and first login.
- **[Using EasyPDM](Using-EasyPDM)** — projects, order documents, item kinds,
  statuses/revisions, locking, BOM, client verification, search — the day-to-day browser
  workflow.
- **[CAD Integrations](CAD-Integrations)** — installing and using the SolidWorks,
  FreeCAD, SolidCraft and MitCad integrations, the EasyPDM menus and the drawing sheets.
- **[Settings](Settings)** — every option under the gear icon, with screenshots.
- **[Technical Overview](Technical-Overview)** — architecture, data model, and API, for
  administrators and developers.

## Elsewhere

- [Source code and issue tracker](https://github.com/pawelcel/EasyPDM)
- [Releases](https://github.com/pawelcel/EasyPDM/releases) — the server installers
  for each version; the CAD integrations are released from their own
  repositories: [FreeCAD](https://github.com/pawelcel/EasyPDM-FreeCAD-Addon/releases),
  [SolidWorks](https://github.com/pawelcel/EasyPDM-SolidWorks-Addon/releases),
  [SolidCraft](https://github.com/pawelcel/EasyPDM-SolidCraft-Addon/releases),
  [MitCad](https://github.com/pawelcel/EasyPDM-MitCad-Addon/releases)
- [Changelog](https://github.com/pawelcel/EasyPDM/blob/main/CHANGELOG.md)

This wiki is a companion to the documentation shipped in the repository itself (the
`README.md`/`TECHNICAL.md` files, also available in Polish and German) — it summarizes
things and points you at the right place rather than duplicating everything, so it
won't go stale as the app evolves. When in doubt, the file in the repo is the
authoritative version.
