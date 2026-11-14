# CAD Integrations

EasyPDM ships ready-made macros for **SolidWorks**, **Autodesk Inventor**, and
**FreeCAD**. All three add the same two operations inside the CAD program, with the
same browser-driven flow:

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

## Installing each macro

Each platform has its own detailed README in the repository, covering installation,
exact behavior, and anything version-specific worth knowing:

- **[SolidWorks](https://github.com/pawelcel/EasyPDM/blob/main/EasyPDM.SolidWorks/README.md)**
  — live-tested on SolidWorks 2026.
- **[Autodesk Inventor](https://github.com/pawelcel/EasyPDM/blob/main/EasyPDM.Inventor/README.md)**
  — live-tested on Inventor 2027.1; see its "Known risks" section for two Inventor-specific
  COM automation quirks worth knowing if you ever need to touch the macro's source.
- **[FreeCAD](https://github.com/pawelcel/EasyPDM/blob/main/EasyPDM.FreeCad/README.md)**
  — targets FreeCAD's native Assembly workbench.

Macro files themselves (`.bas` / `.FCMacro`) are attached to every
[release](https://github.com/pawelcel/EasyPDM/releases) — download the ones matching
your CAD program and the version of EasyPDM your company runs.

## Shared behavior worth knowing

- **PDM link tracking**: once a document is uploaded, the macro remembers which PDM
  item it belongs to (SolidWorks/Inventor: a custom file property; FreeCAD: read back
  from the server by file name) — re-running Upload on the same file attaches a new
  revision instead of asking again.
- **STEP/PDF export questions** are always asked *last*, after the macro has confirmed
  the upload can actually go through (e.g. after you've agreed to a new revision, or
  confirmed the item isn't locked) — so you're never asked to export something for an
  upload that then gets blocked or declined.
- **Login** is shared across all three macros: each macro login gets its own token,
  separate from the browser and valid for a year, listed under Settings → Users with when
  it was last used and revocable one by one. Opening the browser from a macro logs the
  browser in too.
- **Allowed file types**: if an administrator limits the accepted file types (Settings →
  File storage), the list must include what the macros send — the page has a button that
  adds exactly those.

## Drawing sheets

EasyPDM comes with **A3, A2 and A1 landscape sheets** — an ISO 5457 frame with grid
references (numbers along the top and bottom, letters down the sides) and the same title
block on each — for **FreeCAD** (TechDraw templates) and **SolidWorks** (sheet formats).

### FreeCAD

The FreeCAD macros fill the sheet in from EasyPDM:

- **Upload** fills the sheet before it saves and sends the document, so the CAD file and
  the PDF in EasyPDM always carry the current title block. If the document has an ordinary
  TechDraw page instead, Upload asks whether to put the EasyPDM sheet on it (its views stay)
  — on every upload, until the page has it. A document without a drawing page is left alone.
- **Download** refreshes the sheet after opening the file. A released item cannot be
  uploaded again, so this is how "approved by" reaches a drawing sent before release.
- To start a drawing with the sheet, insert one of the templates (attached to every release
  as `EasyPDM_FreeCad_A3_Landscape_v….svg` and its A2/A1 siblings) via TechDraw → Insert
  page using template; the next upload fills it in.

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

1. Once: run the setup macro `EasyPDMSheetFormat.bas` on a new drawing with an empty sheet
   format at A3, A2 or A1. It draws the same sheet and saves it as a sheet format (`.slddrt`)
   and a drawing template (`.drwdot`) in `Documents\EasyPDM\SolidWorks`; add that folder under
   Tools → Options → File Locations.
2. Start drawings from the EasyPDM template. When you **upload a drawing**, the Upload macro
   fills in the title block before it saves the drawing and exports its PDF — the same fields
   as in FreeCAD, plus the processes table, the revision table and the logo. Uploading again
   replaces them (they are the features "EasyPDM processes", "EasyPDM revisions" and "EasyPDM
   logo" in the FeatureManager tree).
3. Uploading a part or assembly never exports a PDF: the item's PDF is its drawing.

Details are in the [SolidWorks macros README](https://github.com/pawelcel/EasyPDM/blob/main/EasyPDM.SolidWorks/README.md#drawing-sheet-with-the-title-block).

### Custom templates

A custom template works too, as long as its fields use the same `pdm_*` names. Details are
in the [FreeCAD macros README](https://github.com/pawelcel/EasyPDM/blob/main/EasyPDM.FreeCad/README.md#drawing-sheet-with-the-title-block).
