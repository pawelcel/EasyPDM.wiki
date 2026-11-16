# CAD Integrations

EasyPDM works from inside **SolidWorks**, **Autodesk Inventor**, **FreeCAD** and
**SolidCraft**. Each adds the same two operations inside the CAD program, with the same
browser-driven flow (in FreeCAD and SolidWorks from an **EasyPDM menu**, see
[below](#the-easypdm-menu)):

- **Upload** — send the active document to EasyPDM. Your browser opens (already logged
  in) and asks: new item, duplicate of an existing one (copies its properties, no
  files), or attach a new version to an already-existing item. You choose and confirm
  in the browser; the macro detects completion on its own and finishes the upload
  (renames the local file to the PDM number, attaches the file, optionally exports a
  STEP/PDF preview). For a whole assembly with new, not-yet-uploaded components, the
  macro detects them on its own and walks through each one before sending the main
  file — with the option to skip adding a component to any project at all if it should
  only exist as a BOM entry under the assembly.
- **Download** — fetch a Part/Assembly from EasyPDM, together with the entire component
  tree for an assembly, and open it directly in the CAD program.

Technical drawings (a `.SLDDRW`/`.idw`/`.dwg` or a FreeCAD TechDraw page) are recognized
and matched to the Part/Assembly they document automatically, uploaded as their own
attachment, and can optionally be exported to PDF.

## Installing

Each platform has its own detailed README in the repository, covering installation,
exact behavior, and anything version-specific worth knowing:

- **[SolidWorks](https://github.com/pawelcel/EasyPDM/blob/main/EasyPDM.SolidWorks/README.md)**
  — live-tested on SolidWorks 2026.
- **[Autodesk Inventor](https://github.com/pawelcel/EasyPDM/blob/main/EasyPDM.Inventor/README.md)**
  — live-tested on Inventor 2027.1; see its "Known risks" section for two Inventor-specific
  COM automation quirks worth knowing if you ever need to touch the macro's source.
- **[FreeCAD](https://github.com/pawelcel/EasyPDM-FreeCAD)** — an add-on with an EasyPDM workbench, in its own repository,
  with [a wiki of its own](https://github.com/pawelcel/EasyPDM-FreeCAD/wiki) showing where everything is;
  live-tested on FreeCAD 1.1 with its native Assembly workbench.
- **[SolidCraft](https://github.com/pawelcel/EasyPDM/blob/main/EasyPDM.SolidCraft/README.md)**
  — a plugin plus the EasyPDM companion program, SolidCraft 0.43 or later, see [SolidCraft](#solidcraft).

The FreeCAD add-on comes from [its repository](https://github.com/pawelcel/EasyPDM-FreeCAD) through FreeCAD's Addon Manager.
Everything else is attached to every [release](https://github.com/pawelcel/EasyPDM/releases):
the SolidWorks and Inventor macros (`.bas`, and the SolidWorks `.swp` compiled by hand), the
SolidWorks add-in, and the companion for Windows and Linux —
download the ones matching your CAD program and the version of EasyPDM your company runs.

## The EasyPDM menu

- **FreeCAD** — the **EasyPDM workbench**, an add-on with [its own wiki](https://github.com/pawelcel/EasyPDM-FreeCAD/wiki): add
  `https://github.com/pawelcel/EasyPDM-FreeCAD` under Edit → Preferences → Addon Manager →
  Custom repositories and install **EasyPDM** from Tools → Addon manager, then restart. Its menu
  and toolbar hold Upload, Download, the lock and Log in / Log out; a **document panel** beside
  the model tree shows the item you have open and, for an assembly, which components have a
  newer file in EasyPDM — and Upload refuses to send work built on those. Texts follow
  FreeCAD's language (English, Polish, German).

  ![The EasyPDM workbench in FreeCAD: its menu, its toolbar and the document panel](https://raw.githubusercontent.com/wiki/pawelcel/EasyPDM-FreeCAD/images/workbench.png)

- **SolidWorks** — *for testing in 0.9:* the add-in (`EasyPDM_SolidWorks_Addin_vX.zip`, installed with
  `install.cmd` as administrator, the compiled `.swp` macros beside it) adds an **EasyPDM**
  menu and toolbar that run the macros. Without it, the same four commands can be put on
  toolbar buttons from the macros (Tools → Customize → Commands → Macro); the
  [README](https://github.com/pawelcel/EasyPDM/blob/main/EasyPDM.SolidWorks/README.md#an-easypdm-toolbar)
  lists which procedure goes on which button.
- **Inventor** — the Upload macro's `LoginInBrowser` procedure can be run from Tools → Macros
  or a ribbon button.
- **SolidCraft** — Plugins → EasyPDM → Upload / Download / Log in / Log out (SolidCraft 0.43 or
  later), see [SolidCraft](#solidcraft).

### Logging in through the browser

**Log in** never asks the CAD program for your password. It shows a code and opens EasyPDM in
the browser, where you are logged in (or log in first); EasyPDM shows which program asks and
the same code, and **Allow** signs the program in. It then holds its own token, listed under
[Settings → Users](Settings#users) like any macro login and revocable there. Allow only a
request whose code matches the one your program shows. Servers older than 0.9 do not know
this; the macros' login with login and password still works for them.

![EasyPDM asking whether to let a program sign in](images/device-login.png)

## Shared behavior worth knowing

- **PDM link tracking**: once a document is uploaded, it remembers which PDM item it belongs
  to (SolidWorks/Inventor: a custom file property; FreeCAD: its label, the record name with the
  revision; SolidCraft: the design's metadata) — re-running Upload on the same file attaches a
  new version instead of asking again.
- **STEP/PDF export questions** are always asked *last*, after the macro has confirmed
  the upload can actually go through (e.g. after you've agreed to a new revision, or
  confirmed the item isn't locked) — so you're never asked to export something for an
  upload that then gets blocked or declined.
- **Login** is shared by a CAD program's macros and its add-on: each login gets its own
  token, separate from the browser and valid for a year, listed under Settings → Users with
  when it was last used and revocable one by one. Opening the browser from a macro logs the
  browser in too.
- **Allowed file types**: if an administrator limits the accepted file types (Settings →
  File storage), the list must include what the macros send — the page has a button that
  adds exactly those.

## Drawing sheets

EasyPDM comes with **A3, A2 and A1 landscape sheets** — an ISO 5457 frame with grid
references (numbers along the top and bottom, letters down the sides) and the same title
block on each — for **FreeCAD** (TechDraw templates) and **SolidWorks** (sheet formats).

### Where the sheets are

> **SolidWorks** — not attached to the releases; they live in the repository, in
> [`EasyPDM.SolidWorks/templates`](https://github.com/pawelcel/EasyPDM/tree/main/EasyPDM.SolidWorks/templates).
> Download the two files of each size you use, put them in one folder and add that folder under
> Tools → Options → File Locations (*Sheet Formats* and *Document Templates*).
>
> **FreeCAD** — they come with the add-on, nothing to download: in its folder
> `freecad/EasyPDM/templates/` inside FreeCAD's `Mod` folder (TechDraw → Insert page using
> template, then find that folder), also in
> [the add-on's repository](https://github.com/pawelcel/EasyPDM-FreeCAD/tree/main/freecad/EasyPDM/templates).

| Size | SolidWorks sheet format | SolidWorks drawing template | FreeCAD TechDraw template |
|---|---|---|---|
| A3 | [EasyPDM_A3_Landscape.slddrt](https://github.com/pawelcel/EasyPDM/raw/main/EasyPDM.SolidWorks/templates/EasyPDM_A3_Landscape.slddrt) | [EasyPDM_A3_Landscape.drwdot](https://github.com/pawelcel/EasyPDM/raw/main/EasyPDM.SolidWorks/templates/EasyPDM_A3_Landscape.drwdot) | [EasyPDM_A3_Landscape.svg](https://github.com/pawelcel/EasyPDM-FreeCAD/raw/main/freecad/EasyPDM/templates/EasyPDM_A3_Landscape.svg) |
| A2 | [EasyPDM_A2_Landscape.slddrt](https://github.com/pawelcel/EasyPDM/raw/main/EasyPDM.SolidWorks/templates/EasyPDM_A2_Landscape.slddrt) | [EasyPDM_A2_Landscape.drwdot](https://github.com/pawelcel/EasyPDM/raw/main/EasyPDM.SolidWorks/templates/EasyPDM_A2_Landscape.drwdot) | [EasyPDM_A2_Landscape.svg](https://github.com/pawelcel/EasyPDM-FreeCAD/raw/main/freecad/EasyPDM/templates/EasyPDM_A2_Landscape.svg) |
| A1 | [EasyPDM_A1_Landscape.slddrt](https://github.com/pawelcel/EasyPDM/raw/main/EasyPDM.SolidWorks/templates/EasyPDM_A1_Landscape.slddrt) | [EasyPDM_A1_Landscape.drwdot](https://github.com/pawelcel/EasyPDM/raw/main/EasyPDM.SolidWorks/templates/EasyPDM_A1_Landscape.drwdot) | [EasyPDM_A1_Landscape.svg](https://github.com/pawelcel/EasyPDM-FreeCAD/raw/main/freecad/EasyPDM/templates/EasyPDM_A1_Landscape.svg) |

These links are the current sheets; for the sheets of an older EasyPDM version, open the folder
at that version's tag (the release notes link it).

### FreeCAD

The FreeCAD add-on fills the sheet in from EasyPDM:

- **Upload** fills the sheet before it saves and sends the document, so the CAD file and
  the PDF in EasyPDM carry the current title block — all but **drawn by**, which stays empty
  (see [People in the PDF](#people-in-the-pdf)). If the document has an ordinary TechDraw
  page instead, Upload asks whether to put the EasyPDM sheet on it (its views stay) — on
  every upload, until the page has it. A document without a drawing page is left alone.
- **Download** refreshes the sheet after opening the file, so the CAD file shows the current
  people and dates too.
- **Refresh drawing sheet** (in the EasyPDM menu and the document panel) fills it in with the
  item's current data at any time, without uploading.
- To start a drawing with the sheet, insert one of the templates (in the add-on's
  `freecad/EasyPDM/templates/` folder, `EasyPDM_A3_Landscape.svg` and its A2/A1 siblings) via
  TechDraw → Insert page using template; the next upload fills it in.

What the title block shows: **drawn by** (whoever last sent the item for review) and
**approved by** (whoever released it), each with the date and only for the current
revision; the item's **name** with its translations in a multilingual project; drawing
number, revision, material, mass, company name and logo, scale and sheet number. Above it,
a **processes table** grows upward and wraps long descriptions; in the top-right corner a
**revision table** lists revisions from B on. Either table appears only when there is
something to show. Labels follow the project's main language — see
[Settings → Language](Settings#language) and [Settings → Company](Settings#company).

![The title block filled in from EasyPDM: a project in Polish with English and German translations](images/drawing-sheet-title-block.png)

### SolidWorks

1. Once: take the ready sheet formats (`.slddrt`) and drawing templates (`.drwdot`) for A3,
   A2 and A1 from [`EasyPDM.SolidWorks/templates`](https://github.com/pawelcel/EasyPDM/tree/main/EasyPDM.SolidWorks/templates) (at the tag of the version your server
   runs; the release notes link it), put them in a folder and add it under Tools → Options → File
   Locations. (The setup macro `EasyPDMSheetFormat.bas` builds the same files on a new drawing
   with an empty sheet format, if you ever need them rebuilt.)
2. Start drawings from the EasyPDM template. When you **upload a drawing**, the Upload macro
   fills in the title block before it saves the drawing and exports its PDF — the same fields
   as in FreeCAD (drawn by and approved by come later, into the PDF), plus the processes
   table, the revision table and the logo. Uploading again
   replaces them (they are the features "EasyPDM processes", "EasyPDM revisions" and "EasyPDM
   logo" in the FeatureManager tree).
3. Uploading a part or assembly never exports a PDF: the item's PDF is its drawing.

Details are in the [SolidWorks macros README](https://github.com/pawelcel/EasyPDM/blob/main/EasyPDM.SolidWorks/README.md#drawing-sheet-with-the-title-block).

### People in the PDF

**Drawn by** is whoever sends the current revision for review — the person who finished the
drawing and passed it on answers for it — and **approved by** whoever releases it. Neither is
known when the drawing is uploaded, and a released item cannot be uploaded again, so EasyPDM
writes them into the drawing's PDF at the status change: drawn by with its date when the item
goes to In review, approved by with its date when it is released (components moved along
with an assembly included), in the sheet's own lettering. Whatever the fields showed is
replaced. This works for a PDF exported from an EasyPDM sheet in FreeCAD or SolidWorks; any
other PDF is left as it is.

### Custom templates

A custom template works too, as long as its fields use the same `pdm_*` names. Details are
in the [add-on's documentation](https://github.com/pawelcel/EasyPDM-FreeCAD/blob/main/docs/README.md#drawing-sheet-with-the-title-block).

## SolidCraft

SolidCraft plugins have no network access, so the integration has two parts: the **EasyPDM
plugin**, whose menu entries leave each action as a request in an outbox folder in Documents,
and the **EasyPDM companion**, a small program on the same computer that does the talking to
the server — exactly the way the FreeCAD and SolidWorks integrations do. It needs **SolidCraft
0.43** or later: Upload saves and exports through SolidCraft's file commands, and only 0.43's
install dialog can grant a plugin those.

Setting it up, once per computer (from `EasyPDM_Companion_…_vX.zip` in the release, which holds
the plugin too):

1. `easypdm-companion login --server http://your-server:port` — allow the sign-in in the
   browser.
2. `easypdm-companion setup-solidcraft` — prepares the plugin for this computer as
   `Documents/EasyPDM/easypdm-solidcraft.zip`.
3. In SolidCraft: Plugins → **Install plugin…**, pick that file, and in the install dialog allow
   **Reading and writing files** and choose the `Documents/EasyPDM/outbox` folder for
   “outbox”. It then shows under Preferences → Plugins:

   ![SolidCraft Preferences → Plugins with the EasyPDM plugin installed and turned on](images/solidcraft-plugin-installed.png)

4. `easypdm-companion autostart` — the companion starts in the background whenever you log
   in and reports each outcome as a desktop notification. (Or keep `easypdm-companion watch`
   running in a terminal to see what it does.)
5. For downloads to open in SolidCraft: Preferences → Assistant → *Agents through MCP* →
   **Let AI agents connect**.

   ![SolidCraft Preferences → Assistant, Let AI agents connect turned on](images/solidcraft-let-agents-connect.png)

Then, under **Plugins → EasyPDM** — and as buttons in the **Plugins** group of the Model ribbon:

![SolidCraft's Plugins menu with EasyPDM's Upload, Download, Log in and Log out, and the same as buttons on the ribbon](images/solidcraft-plugins-menu.png)

- **Upload** — the item of a new design is created or picked in the browser (an assembly is
  proposed as an Assembly); after that the design remembers its item, and SolidCraft's part
  number and revision show the EasyPDM record name and revision. The design goes up as
  `<record name>.<revision>.sc` with a STEP, a preview with a transparent background and the
  mass. A released item gets a new revision only with a comment (the Comment field of the
  Upload form).
- **Download** — pick the item in the browser; its current design lands in
  `Documents/EasyPDM/designs` and opens in SolidCraft.
- **Log in / Log out**.

Both show in the browser's transfer panel file by file, and the companion brings the browser
window to the front when it hands a request to an EasyPDM tab that is already open.

**Assemblies**: when a design links other designs (Insert Design), Upload sends each of them
first as an item of its own — new ones are created or picked in the browser as components,
released ones are used as they are — then the assembly, with SolidCraft's quantities as its
BOM. Download brings the assembly and its linked designs into one folder, and the links work.
Components living inside one design are not split into items.

Not there yet: SolidCraft has no drawing workspace, so there is no title block or drawing PDF
for it.

