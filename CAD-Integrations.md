# CAD Integrations

EasyPDM works from inside **SolidWorks**, **FreeCAD**,
**SolidCraft** and **MitCad**. Each adds the same two operations inside the CAD program, with the same
browser-driven flow (in FreeCAD from an **EasyPDM** menu and toolbar, in SolidWorks from an
**EasyPDM** tab, see [below](#the-easypdm-menu)):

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

- **[SolidWorks](https://github.com/pawelcel/EasyPDM-SolidWorks-Addon)** — an add-in with an EasyPDM tab and a document
  panel, the macros it runs and the drawing sheet, in their own repository (moved out of
  EasyPDM after 0.9.0), with [a wiki of its own](https://github.com/pawelcel/EasyPDM-SolidWorks-Addon/wiki); the macros are live-tested on
  SolidWorks 2024 and 2026, the add-in on SOLIDWORKS 2024 SP5.
- **[FreeCAD](https://github.com/pawelcel/EasyPDM-FreeCAD-Addon)** — an add-on with an EasyPDM workbench, in its own repository,
  with [a wiki of its own](https://github.com/pawelcel/EasyPDM-FreeCAD-Addon/wiki) showing where everything is;
  live-tested on FreeCAD 1.1 with its native Assembly workbench.
- **[SolidCraft](https://github.com/pawelcel/EasyPDM-SolidCraft-Addon)** — in its own repository: a plugin plus the EasyPDM SolidCraft companion, SolidCraft 0.60 or later: [installing step by step on its wiki](https://github.com/pawelcel/EasyPDM-SolidCraft-Addon/wiki/Installation).
- **[MitCad](https://github.com/pawelcel/EasyPDM-MitCad-Addon)** — in its own repository: a small program with an icon in the system tray, MitCad 0.94 or later: [installing step by step on its wiki](https://github.com/pawelcel/EasyPDM-MitCad-Addon/wiki/Installation).

The FreeCAD add-on comes from [its repository](https://github.com/pawelcel/EasyPDM-FreeCAD-Addon) through FreeCAD's Addon Manager.
The SolidWorks add-in and its compiled macros come from [its releases](https://github.com/pawelcel/EasyPDM-SolidWorks-Addon/releases)
(installing step by step: [its wiki](https://github.com/pawelcel/EasyPDM-SolidWorks-Addon/wiki/Installation)), and the SolidCraft companion for Windows and Linux from [its releases](https://github.com/pawelcel/EasyPDM-SolidCraft-Addon/releases) (up to EasyPDM 0.9.0
both were attached to EasyPDM's releases), and the MitCad program for Windows and Linux from
[its releases](https://github.com/pawelcel/EasyPDM-MitCad-Addon/releases).

## The EasyPDM menu

- **FreeCAD** — the **EasyPDM workbench**, an add-on with [its own wiki](https://github.com/pawelcel/EasyPDM-FreeCAD-Addon/wiki): add
  `https://github.com/pawelcel/EasyPDM-FreeCAD-Addon` under Edit → Preferences → Addon Manager →
  Custom repositories and install **EasyPDM** from Tools → Addon manager, then restart. Its menu
  and toolbar hold Upload, Download, the lock and Log in / Log out; a **document panel** beside
  the model tree shows the item you have open and, for an assembly, which components have a
  newer file in EasyPDM — and Upload refuses to send work built on those. Texts follow
  FreeCAD's language (English, Polish, German).

  ![The EasyPDM workbench in FreeCAD: its menu, its toolbar and the document panel](https://raw.githubusercontent.com/wiki/pawelcel/EasyPDM-FreeCAD-Addon/images/workbench.png)

- **SolidWorks** — the **EasyPDM add-in**, with [its own wiki](https://github.com/pawelcel/EasyPDM-SolidWorks-Addon/wiki): an **EasyPDM** tab in the
  CommandManager with Upload, Download, Lock and Log in/out, and a **document panel** in the
  Task Pane like FreeCAD's — the item you have open and, for an assembly, which components have
  a newer file in EasyPDM; Upload refuses to send work built on those. Texts follow SOLIDWORKS'
  language. Without the add-in, the four macro commands can still go on toolbar buttons
  (Tools → Customize → Commands → Macro; the
  [README](https://github.com/pawelcel/EasyPDM-SolidWorks-Addon#an-easypdm-toolbar) lists which
  procedure goes on which button).

  ![SolidWorks with the EasyPDM tab and the document panel in the Task Pane](https://raw.githubusercontent.com/wiki/pawelcel/EasyPDM-SolidWorks-Addon/images/panel-part.png)
- **SolidCraft** — Upload / Download / Folder / Report a problem / Log in / Log out in the **Plugins** group of the
  Model ribbon (SolidCraft 0.60 or later), see [its wiki](https://github.com/pawelcel/EasyPDM-SolidCraft-Addon/wiki).
- **MitCad** — Upload / Download / Report a problem / Folder / Log in in the menu of the EasyPDM icon
  in the system tray, working on the design open in MitCad (0.94 or later), see
  [its wiki](https://github.com/pawelcel/EasyPDM-MitCad-Addon/wiki).

### Logging in through the browser

**Log in** never asks the CAD program for your password. It shows a code and opens EasyPDM in
the browser, where you are logged in (or log in first); EasyPDM shows which program asks and
the same code, and **Allow** signs the program in. It then holds its own token, listed under
[Settings → Users](Settings#users) like any macro login and revocable there. Allow only a
request whose code matches the one your program shows. EasyPDM also shows the address of the
computer that asked, in red when it is not the computer you approve it on. Upload and Download start the same
sign-in by themselves when there is no valid login. Servers older than 0.9 do not know this;
the macros' login with login and password still works for them.

![EasyPDM asking whether to let a program sign in](images/device-login.png)

## Upload and Download in detail

- **Assemblies**: the components are shown up front as a tree. Only the main file asks
  where it goes; its components follow the tree from the CAD program and join its project as
  BOM positions. Components already in EasyPDM and still in work are updated in the same run
  (CAD file, and STEP/PDF if you want them); released or under-review ones are named once and
  left alone.
- **One browser tab for all the forms**: a new component's form appears in the EasyPDM tab
  you already have open, one after another, instead of a new tab and an OK click for each.
  With no browser open the macro falls back to opening one.
- **Drawings** are matched to their model by the models their views point at, not by file
  name; a drawing of something never uploaded offers to send that model first.
- **Name, mass and material travel with the document.** SolidWorks writes the
  item's name into the `EasyPDM_Name` property for title blocks, and both fill in the mass and
  material, which also start the browser's Material field off filled in (a material EasyPDM
  has never seen joins the catalog). FreeCAD computes a part's mass from its volume and the
  density of its material at upload, and names the part's solid and an assembly's links after
  their items.
- **Download** of an assembly fetches its whole component tree and opens the main file; a
  current drawing, if there is one, is saved next to it without being opened.

## Shared behavior worth knowing

- **PDM link tracking**: once a document is uploaded, it remembers which PDM item it belongs
  to (SolidWorks: a custom file property; FreeCAD: its label, the record name with the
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
block on each — for **FreeCAD** (TechDraw templates), **SolidWorks** (sheet formats) and
**SolidCraft** (drawing templates, see [SolidCraft](#solidcraft)).

▶️ The whole path from the PDM onto the drawing, shown in FreeCAD: [video 7 of the series](https://youtu.be/ZJiMQNJRsB0).

### Where the sheets are

> **SolidWorks** — not attached to the releases; they live in the
> [EasyPDM-SolidWorks-Addon repository, in `templates`](https://github.com/pawelcel/EasyPDM-SolidWorks-Addon/tree/main/templates).
> Download the two files of each size you use, put them in one folder and add that folder under
> Tools → Options → File Locations (*Sheet Formats* and *Document Templates*).
>
> **FreeCAD** — they come with the add-on, nothing to download: in its folder
> `freecad/EasyPDM/templates/` inside FreeCAD's `Mod` folder (TechDraw → Insert page using
> template, then find that folder), also in
> [the add-on's repository](https://github.com/pawelcel/EasyPDM-FreeCAD-Addon/tree/main/freecad/EasyPDM/templates).

| Size | SolidWorks sheet format | SolidWorks drawing template | FreeCAD TechDraw template |
|---|---|---|---|
| A3 | [EasyPDM_A3_Landscape.slddrt](https://github.com/pawelcel/EasyPDM-SolidWorks-Addon/raw/main/templates/EasyPDM_A3_Landscape.slddrt) | [EasyPDM_A3_Landscape.drwdot](https://github.com/pawelcel/EasyPDM-SolidWorks-Addon/raw/main/templates/EasyPDM_A3_Landscape.drwdot) | [EasyPDM_A3_Landscape.svg](https://github.com/pawelcel/EasyPDM-FreeCAD-Addon/raw/main/freecad/EasyPDM/templates/EasyPDM_A3_Landscape.svg) |
| A2 | [EasyPDM_A2_Landscape.slddrt](https://github.com/pawelcel/EasyPDM-SolidWorks-Addon/raw/main/templates/EasyPDM_A2_Landscape.slddrt) | [EasyPDM_A2_Landscape.drwdot](https://github.com/pawelcel/EasyPDM-SolidWorks-Addon/raw/main/templates/EasyPDM_A2_Landscape.drwdot) | [EasyPDM_A2_Landscape.svg](https://github.com/pawelcel/EasyPDM-FreeCAD-Addon/raw/main/freecad/EasyPDM/templates/EasyPDM_A2_Landscape.svg) |
| A1 | [EasyPDM_A1_Landscape.slddrt](https://github.com/pawelcel/EasyPDM-SolidWorks-Addon/raw/main/templates/EasyPDM_A1_Landscape.slddrt) | [EasyPDM_A1_Landscape.drwdot](https://github.com/pawelcel/EasyPDM-SolidWorks-Addon/raw/main/templates/EasyPDM_A1_Landscape.drwdot) | [EasyPDM_A1_Landscape.svg](https://github.com/pawelcel/EasyPDM-FreeCAD-Addon/raw/main/freecad/EasyPDM/templates/EasyPDM_A1_Landscape.svg) |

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

A value too long for its field — a long name, drawing number or company — is set in smaller
lettering until it fits, down to 1.8 mm; short values keep their size.

**Assembly drawings** (FreeCAD add-on 0.9.9 with EasyPDM 0.9.4 or later) also get a **parts
list** on their first sheet, above the processes table: number, drawing number, manufacturer /
standard, order numbers and quantity of each direct component, with the name's translations under the drawing number in a multilingual
project. The numbers are the components' positions in the assembly's structure in EasyPDM, so
reordering them there renumbers the list. It is 156 mm wide; a row grows when
its text needs more lines, and when the list would reach the revisions table or the top of the
frame it continues in a column to its left. The **balloons** on the drawing get the same
numbers: each balloon is set to the number of the component its arrow points at, whatever was
typed into it, and a balloon on something not in the list keeps its text.

![An assembly drawing: balloons 1–4 on the views and the parts list above the processes table](images/drawing-sheet-parts-list.png)

![The parts list with manufacturer, standard and order numbers, the processes table and the title block, with German translations](images/drawing-sheet-parts-list-detail.png)

### SolidWorks

1. Once: take the ready sheet formats (`.slddrt`) and drawing templates (`.drwdot`) for A3,
   A2 and A1 from [`templates` in EasyPDM-SolidWorks-Addon](https://github.com/pawelcel/EasyPDM-SolidWorks-Addon/tree/main/templates), put them in a folder and add it under Tools → Options → File
   Locations. (The setup macro `EasyPDMSheetFormat.bas` builds the same files on a new drawing
   with an empty sheet format, if you ever need them rebuilt.)
2. Start drawings from the EasyPDM template. When you **upload a drawing**, the Upload macro
   fills in the title block before it saves the drawing and exports its PDF — the same fields
   as in FreeCAD (drawn by and approved by come later, into the PDF), plus the processes
   table, the revision table and the logo. Uploading again
   replaces them (they are the features "EasyPDM processes", "EasyPDM revisions" and "EasyPDM
   logo" in the FeatureManager tree).
3. Uploading a part or assembly never exports a PDF: the item's PDF is its drawing.

Details are in the [SolidWorks README](https://github.com/pawelcel/EasyPDM-SolidWorks-Addon#drawing-sheet-with-the-title-block).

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
in the [add-on's documentation](https://github.com/pawelcel/EasyPDM-FreeCAD-Addon/blob/main/docs/README.md#drawing-sheet-with-the-title-block).

## SolidCraft

SolidCraft (0.60 or later) gets **Upload / Download / Folder / Report a problem / Log in / Log out** as buttons in
the **Plugins** group of the Model ribbon, through a plugin and the **EasyPDM SolidCraft
companion**, a small program beside SolidCraft that does the talking to the server (SolidCraft
plugins have no network access). Installing it, step by step with screenshots:
**[its wiki](https://github.com/pawelcel/EasyPDM-SolidCraft-Addon/wiki/Installation)**.

From SolidCraft 0.66, drawings get the same EasyPDM title block as the FreeCAD and SolidWorks
sheets: the companion writes A3, A2 and A1 templates, fills the block in on every upload and
download, and sends the first drawing as the item's PDF, stamped on review and release like the
others — [Drawings on its wiki](https://github.com/pawelcel/EasyPDM-SolidCraft-Addon/wiki/Drawings).

![SolidCraft's Model ribbon with EasyPDM's Upload, Download, Folder, Report a problem, Log in and Log out in its Plugins group](images/solidcraft-plugins-ribbon.png)

## MitCad

MitCad (0.94 or later) has no plugins, so EasyPDM comes as a small program beside it, **EasyPDM for
MitCad**, with an icon in the system tray: **Upload**, **Download**, **Report a problem**, **Folder…**
and **Log in…** in its menu work on the design open in MitCad's window. Linked designs go up as items
of their own with the BOM, and a downloaded assembly names its components after their EasyPDM files.
EasyPDM's title block on MitCad drawings is not there yet; the first drawing goes up as the item's
PDF. Installing it, step by step with screenshots:
**[its wiki](https://github.com/pawelcel/EasyPDM-MitCad-Addon/wiki/Installation)**.

![MitCad with an assembly downloaded from EasyPDM: the components in its tree carry their EasyPDM numbers and revisions](images/mitcad-window.png)
