# Using EasyPDM

The day-to-day browser workflow — projects, item kinds, statuses, locking, BOM, and
search.

## Contents

- [Projects](#projects) — [Projects and structure](#projects-and-structure) · [Order documents and who runs the project](#order-documents-and-who-runs-the-project) · [People in the company and who works on an assembly](#people-in-the-company-and-who-works-on-an-assembly)
- [Items](#items) — [Parts and Assemblies — kinds and properties](#parts-and-assemblies--kinds-and-properties) · [Processes](#processes) · [Documentation in several languages](#documentation-in-several-languages) · [Status and revisions](#status-and-revisions) · [Client verification](#client-verification) · [Who's editing — item locking](#whos-editing--item-locking) · [Bill of materials (BOM)](#bill-of-materials-bom) · [The model preview](#the-model-preview)
- [My work](#my-work) — [Milestones](#milestones) · [Reviews and the done tick](#reviews-deleting-an-entry-and-the-done-tick) · [Folding](#folding-assemblies)
- [Working with CAD and documentation](#working-with-cad-and-documentation) — [The name of a new item](#the-name-of-a-new-item) · [Watching an upload or a download](#watching-an-upload-or-a-download) · [Downloadable documentation](#downloadable-documentation)
- [Catalogs and search](#catalogs-and-search) — [Materials, Manufacturers and Clients](#materials-manufacturers-and-clients) · [Search and the whole database](#search-and-the-whole-database)
- [Notifications and accounts](#notifications-and-accounts) — [Notifications](#notifications) · [Accounts and access](#accounts-and-access)

## Projects

A project holds the items, the people on both sides and the order documents.

### Projects and structure

Every project has a tree: **Folders** (plain containers), **Parts and Assemblies**
(have a number/status/revision), and **Other files** (any document with no structure of
its own underneath). An Assembly can contain Parts and other Assemblies (BOM) — the
same component can be used in several assemblies and projects at once, so a change in
one place is visible everywhere it's used.

![A project's tree on the left — folders, assemblies, parts with their number, revision, lock and status icons — and the selected assembly on the right](images/using-assembly.png)

New items come from **+ Item**: a folder, a part, an assembly, another file, or an item that already exists elsewhere. The dialog's title shows the project's documentation language, and typing a name suggests names already in use — picking one brings its translations along.

![The Add item dialog: type, kind, and a name suggestion](images/using-add-item.png)

An item can be **detached from the structure** (stays in the database, only disappears
from that spot in the tree) or **deleted completely** (administrator only). Deleting an
Assembly removes just that Assembly — its components stay, losing only that one BOM
entry, because an Assembly merely *uses* its parts while a Folder *owns* its contents.
Deleting a Folder therefore does take its contents with it, minus anything that also sits
somewhere outside it. A Part/Assembly can also be **duplicated**, landing right next to
the original with its properties copied over.

Deleting goes into the **recycle bin** first: for 30 days (an administrator sets how long)
the item — with a folder's contents, its files, history and place in the structure — can be
restored exactly under [Settings → Recycle bin](Settings#recycle-bin). After that the server
deletes it for good.

![Deleting asks to move the item to the recycle bin](images/using-delete-to-bin.png)

A finished project can be **closed** with one button in the toolbar: it drops out of the
project selector and the "add item" picker, but nothing else changes — its items stay
fully searchable through "Whole database", and the same button opens it again.

A project itself can also be deleted (administrator only) — this does **not** delete
its Parts/Assemblies: they become project-less and stay fully intact, reachable
afterward through "Whole database".

### Order documents and who runs the project

Next to the project's own properties sit the documents that come with the job: a **quote**
and an **order confirmation** each have their own slot, plus an open category for
everything else (correspondence, the client's specifications, meeting notes). The two
named slots take several files rather than replacing the previous one — a quote gets
revised and re-sent, and the earlier version is worth keeping — and every file shows when
it was uploaded and by whom.

**People on the client's side** have a card of their own below the order documents. The
**project lead** is picked from that client's contacts (either the client's own, or one belonging
to the specific Name 2 the project is linked to). Below the lead, everyone else involved there is
listed with their role in the project — purchasing, quality and acceptance, commissioning on
site — from the same contacts; one person can be added several times with different roles. The
ⓘ next to the lead and next to each person shows their phone, e-mail, position and address
without leaving the project. An administrator adds people, edits a role in place and takes
someone off; changing the project's client or Name 2 removes the people who no longer belong.

![A project's panel: properties, client, dates and the languages of a multilingual project](images/using-project.png)

![The project's order documents and, below them, the people on the client's side: the project lead and the others with their roles](images/using-project-people.png)

### People in the company and who works on an assembly

The company's side has a card of its own below the client's: the **project lead in the
company**, picked among EasyPDM users, and the **people taking part**, each with a role
(design, process planning, drawings…); one person can hold several roles. You can pick the
users who have access to the project (Settings → Users → project access) and the
administrators. An administrator edits it, and someone who loses access to the project leaves
its team.

![The project's people in the company: the lead and the people taking part with their roles](images/using-project-team.png)

Each **assembly** in a project has a card **People working on this assembly**: who of the
project's team works on it — any number of people, and one person can work on several
assemblies — with a star for the one who **leads** that work (one at a time). Only the
**project's lead in the company** assigns them, by picking a person in the card's list (it
stays there, so more can be added at any time) (an administrator picks the lead and the team),
and each person assigned gets a notification under the bell icon; whoever leaves the project's
team is taken off its assemblies too.

![An assembly's card of people working on it, the lead marked with a star](images/using-assembly-assignees.png)

## Items

Parts, assemblies and files: what they carry, how they move through statuses and how they are shown.

### Parts and Assemblies — kinds and properties

A Part has one of four kinds, each with a different set of fields:

| Kind | Additional fields |
|---|---|
| Manufactured | Material, Processes, Price, Additional notes |
| Purchased | Manufacturer, Series/Type, Subtype, Order number 1/2, Price, Additional notes |
| Standard | Material, Norm, Additional notes |
| Client-supplied | Client, Name 2, Additional notes |

An Assembly has one of three kinds: Manufactured, Purchased (Manufacturer, Series/Type,
Subtype), or Client-supplied (Client). Every Part and Assembly can also carry a Mass (the
CAD macros fill it in together with the material) and any custom properties.

![An item's panel: kind, name with its translations button, material, tags, mass and processes](images/item-panel.png)

### Processes

What is done to a part or assembly — laser cutting, bending, welding, hardening, painting —
comes from the **Processes** catalog, each entry with a description and whether it applies
to parts, assemblies or both. The same process can exist in several variants told apart by
their description (hardening to 50 HRC, induction hardening). A manufactured part or
assembly picks any number of them; they show up in the BOM, both CSV exports and the
drawing sheet. An item keeps the specification it was given even when the catalog changes
later, and a refresh button next to a process offers the catalog's newer text while the
item is in progress.

![The Processes catalog: each process with its description and whether it applies to parts, assemblies or both](images/using-processes.png)

### Documentation in several languages

The interface language (what *you* read) and the documentation language (what the
*project's documents* are written in) are separate. Settings → Language holds the
company's documentation languages; each project has a **main language** and can be
**multilingual**, listing the other languages it carries. Process names and descriptions
and item names then get translations — the translate button next to a name or a process
opens them — and every item shows its texts in its project's language. Typing a name when
adding an item suggests names already in use, and picking one brings its translations
along. The BOM CSV headers and drawing title block labels follow the project's main
language too (see [Settings → Language](Settings#language)).

![A process's translations: the default documentation language on top, any other language picked below](images/using-process-translations.png)

### Status and revisions

Parts/Assemblies move through four statuses: **in progress → under review → released**,
plus **→ cancelled** from released (for an item that turns out not to be needed; since
26.12.22 the confirmation lists the released assemblies it is in, which stay released). In
"in progress" everything can be edited; outside of it, the name and properties are
locked and the item has no owner. Going back from "released" or "cancelled" to
"in progress" bumps the revision by one letter (A → B → C…) with a comment on what
changed. An assembly with a cancelled item anywhere in its BOM can't itself become
"released". An item's detail panel shows the full history: creation, every status
change, every revision with its comment, every attachment added/removed, every
lock/release, and every change of its name, properties and tags with the value before
and after. Next to each file, revision comment and price the panel names who uploaded,
opened or entered it — by first and last name.

![Cancelling a released part: the confirmation lists the released assemblies it is in](images/cancel-released-warning.png)

Optionally, only an administrator may release items (see
[Settings → Users](Settings#users)).

An **Assembly can't get ahead of its own bill of materials**: it goes "under review" only
once every component one level below it is at least under review, and "released" only
once every one of them is released. Only the direct children are checked — what sits
deeper is guarded by the same rule applied to the sub-assembly when its turn comes. If a
component is behind, the change is offered rather than refused: a window lists which ones
and asks whether to move them along with the assembly (declining changes nothing;
accepting moves the components first and the assembly second, in one go). A **sub-assembly**
that is behind is named and left for you to handle separately, since it has a bill of
materials of its own, and a component that is **cancelled, locked by someone else, or in a
project you can't access** is named with the reason and left untouched.

![A released part at revision B: the status buttons, the revision comment with who opened it and when, and the properties locked outside "In progress"](images/using-released.png)

Sending a released item back to work asks for a short comment on what changes in the new revision:

![The status change dialog when a released item goes back to "In progress": the revision goes from B to C, with an optional comment](images/using-revision-dialog.png)

### Client verification

Once a Part/Assembly is **released**, a "Client verification" button in the toolbar opens
the running record of what the client said about it. Each entry carries a result —
**Verified**, **Needs work**, or no result at all, which simply means it went out and you
are waiting — an optional comment, and its own attachments, for example the confirming
e-mail. Entries accumulate, so a round of remarks followed by an acceptance stays readable
as history.

The project panel shows the whole thing split into three tables (needs work, in progress,
verified), each row with a button that jumps straight to that item in the structure. When
a verdict arrives, the person who created the item gets a notification.

Verification belongs to the item **in that project**, not to the item alone: the same Part
used for two customers is accepted by two different people, so each project keeps its own
record, and none of it shows up in "Whole database", where there is no project context.
Each entry also remembers which revision it covered, so after a new revision is released
the old acceptance stays visible but is clearly marked as no longer covering what the item
is now.

![The client verification window: a new entry with a comment, an attachment and a result, and the history below — "Needs work", then "Verified" with the client's e-mail attached](images/using-client-verification.png)

### Report a problem

Found a hole in the wrong place, a missing chamfer? Select the Part or Assembly and click
**Report a problem** in the bar over the list or the project tree. Say what is wrong, add a photo
or a file if you like, and send it. Anyone signed in can report, whatever the item's status; the
report keeps the revision the problem was seen in. The CAD add-ons have the same button for the
open document.

![An item with an unresolved problem: the button in the bar, the mark in the list and the link by the name](images/problem-button.png)

The person holding the item gets a notification, or its author when nobody holds it, and finds the
report under **My work → Problems to deal with**. They, or an administrator, answer it in the
item's **Problems** section:

| Answer | Meaning |
|---|---|
| **To be fixed** | accepted; it stays unresolved until it is fixed |
| **Fixed** | done; the item's current revision is noted as the one with the fix |
| **Reject** | no change needed; a reason is required |

The person who reported it is told of every answer, and can **Withdraw** their own report while it is
unresolved. Closed reports stay with the item as its history.

![The problems reported on an item](images/problem-list.png)

An item with unresolved problems has a yellow mark in the lists and the project tree, and a link to
them beside its name. A report never changes the item's status. Releasing an item with unresolved
problems warns first, and does not stop you:

![The warning before releasing an item with an unresolved problem](images/problem-release-warning.png)

This is for your own team; a client's answer about a released item goes into
[Client verification](#client-verification).

### Who's editing — item locking

The creator of a Part/Assembly immediately becomes its owner, and the item is locked —
only the owner can edit its properties while the lock lasts (not even an administrator
bypasses this, though an administrator can take over or release someone else's lock and
change status, e.g. when a coworker is away). Lock icon colors in the tree: green —
locked by you, yellow — by someone else, open — released.

### Bill of materials (BOM)

An Assembly lists its components: position, name, quantity, material, norm,
manufacturer, order numbers — including nested assemblies' components. Position order
can be changed by dragging or typing a number directly. CSV export comes in two
variants: full (every occurrence listed separately) or aggregated (combined quantity
per component). The reverse view, **Used in**, shows every assembly (any depth, any
project) that contains a given item.

![An assembly's bill of materials: position, name, revision, quantity, material and processes, with both CSV exports](images/using-bom.png)

Further down the panel come the item's attachments — each with its date, size and who uploaded it — the **Used in** list and the **History**:

![A part's price with who entered it, its CAD file and other attachments with who uploaded them, where it is used, and its history](images/using-history.png)

#### The history as a graph

From EasyPDM 26.12.21 the History opens as a graph, the newest at the top:

![A part's history as a graph: revisions A to C on a line coloured by status, a problem reported in A that joins the line again where revision B fixed it, a rejected one, and one still open](images/history-graph.png)

- The **line** has the colour of the status in force at the time: blue in progress, amber in review,
  green released, grey cancelled. A circle with a letter is a new revision, with its comment.
- One person's **changes** with no longer break than half an hour are one row, with the types of the
  files added; click it to see each of them.
- A **[problem](#report-a-problem)** is an orange branch that starts where it was reported. A fixed one
  joins the line again, a rejected or withdrawn one ends in an empty circle, and an unresolved one
  runs up to the top.

The two icons in the corner switch between the graph and the plain list of every entry; the browser
remembers which one you use.

### The model preview

Above an item's properties sits a preview box with a **2D/3D** switch: 2D shows the PDF
drawing, 3D shows a **picture of the model** that the CAD add-on or macro takes when you
upload. It is taken once, on the machine that already has the model open, instead of the
browser rendering the STEP file every time the item is opened.

- **The picture comes with the STEP.** If you clear "Export and upload STEP model" in the
  upload window, there is no picture either, and the box tells you so.
- **Deleting the STEP deletes the picture.** It only ever depicted that model.

For large models the upload window warns you before you confirm: exporting a STEP happens
inside your CAD program, and for a big assembly that can take minutes.

#### Turning the model in 3D

When the item was sent from **SolidCraft**, **MitCad**, **FreeCAD** or (with the add-in release after 0.9.2) **SolidWorks** (EasyPDM 26.12.1 or later and the add-on
from the same time), the picture has a **Turn in 3D** button in its bottom right corner, with
the size of the 3D file next to it.

![The model's picture with the "Turn in 3D" button in the corner of the preview box](images/using-model-3d-button.png)

Click it and the model loads in place of the picture: drag with the left mouse button to turn
it, with the right one to move it, and scroll to zoom. The edges are drawn as in your CAD
program. **Back to the picture** in the same corner returns to the picture.

![The same box with the model turned in 3D and the "Back to the picture" button](images/using-model-3d.png)

- **Nothing heavy until you ask.** The 3D model is a light copy made by the CAD add-on when you
  upload, not the STEP, and the server shrinks it further; it is downloaded only when you click
  the button.
- **It comes and goes with the STEP**, like the picture: a new upload replaces it, deleting the
  STEP deletes it.
- **On a weak computer** switch it off under [Settings → Appearance](Settings#appearance);
  the picture stays.
- **No button?** The item was sent before this existed, from SolidWorks before the add-in sent 3D models,
  or the server refused the file: if an administrator keeps a list of allowed file types
  (Settings → File storage), `.glb` has to be on it.

## My work

**My work** in the main menu lists the projects you take part in — as their lead in the
company, on their team, or assigned to one of their assemblies — and, in each, the assemblies
assigned to you, each led by its number; click it to open the assembly in its project. Under each assembly you add **progress entries**: what was done and how far
along it is, in percent. They load one below the other, and a bar shows how far the whole
assembly is.

![My work as a team member: the assembly's milestones as steps, entries per milestone with the lead's reviews, and the form for a new entry](images/using-my-work.png)

At the top, **Problems to deal with** lists the unresolved [problems](#report-a-problem) on items you
hold or created; it is not shown while there are none.

### Milestones

With **milestones** on (they are by default; an administrator sets them under
[Settings → Milestones](Settings#milestones)), every assembly goes through the same stages in
order — to start with **Agreements, 3D model, 2D drawings, Documentation**. They show as steps
under the assembly's name, each with its own percentage; the **current** one is highlighted,
and one finished and accepted gets a tick. Their names are in the project's main language
(translations are set with the milestones).

- **An entry is about one milestone** — the current one, picked for you in the list next to
  the text (choose another to correct an earlier one). Each entry shows which milestone it is
  about.
- **The bar is the whole assembly:** the mean over its milestones, so 50 % of the first of
  four is 12.5 % overall. A milestone reported at 100 % hands over to the next one.
- **Not applicable**, next to "Current milestone", skips a milestone that does not apply to
  this assembly — it leaves the mean and the next one becomes current. A skipped milestone is
  struck through; click it to bring it back. Anyone assigned to the assembly and the project's
  lead can do both.

#### Milestones of a project

Each project has its own list, shown in the project view (click the project at the top of
the tree) under **Project milestones**: the milestones from Settings, each of which the
project can switch off (**in project**), and milestones of the project's **own**, added at the
bottom. Drag a row by its handle, as in the BOM, to change the order — an own milestone can go
between those from Settings. Any of them can have a **due date**. This is the list the
project's assemblies report on in My work. The project's lead or an administrator changes it;
everyone else sees it.

**On in this project**, at the top of the card, switches milestones off for this project alone:
its assemblies then report one percentage in My work and Assembly progress is hidden, while
other projects keep theirs; the list and due dates wait for them to be switched back on. Milestones apply only when they are on
both here and in Settings.

Below it, **Assembly progress** sums the project up: every milestone across the project —
the mean over the assemblies it applies to, how many have it done and accepted, and
**overdue** in red when its due date has passed before all have — then every assembly with
its overall progress and milestones. An assembly used inside another one sits below it:
open it with the arrow. Click an assembly's name to open it.

![The project view: the project's milestones with due dates, and the progress of its assemblies](images/using-project-milestones.png)

#### In the assembly's panel

An assembly's panel shows the same picture under **Milestones**, below the people working on
it: the overall bar, the milestones with their percentages, and every entry from My work with
its milestone, author, time and the lead's review, newest first. It is **read-only** — entries
are written, reviewed and deleted only in My work.

![An assembly's milestones and My work entries in its panel](images/using-assembly-milestones.png)

With nobody assigned yet, the card says so: the project's lead should assign a responsible
person in "People working on this assembly", since only someone assigned reports progress.

![The milestones card of an assembly nobody is assigned to](images/using-assembly-nobody-assigned.png)

### Reviews, deleting an entry and the done tick

You can delete your **latest** entry only for a while after adding it — 15 minutes by default,
set by an administrator under Settings → Users → Progress entries (0 forbids deleting) — and
only until it has been reviewed. The **project's lead** sees every assembly of the project
that has people on it, with everyone's entries, and **accepts** an entry or adds **remarks**
with a comment; the author gets a notification either way.

![My work as the project's lead: Accept and Remarks next to each entry, and a tick by the assembly once its 100 % entry is accepted](images/using-my-work-lead.png)

When the work is finished and accepted, a green **tick** appears next to the assembly's name:
with milestones, every milestone that applies has its latest entry at **100 %** accepted by the
lead; without them, the latest entry says 100 % and is accepted. A newer entry takes the tick
away again until it is reviewed too.

### Folding assemblies

With many assemblies the page gets long, so each one **folds** with the arrow to the left of
its name, down to that one line with the progress bar; the button at the right of the
project's name folds or unfolds all of the project's assemblies at once. The browser
remembers what you folded.

![My work with the project's assemblies folded to one line each](images/using-my-work-folded.png)

## Working with CAD and documentation

### The name of a new item

An upload of a new part or assembly opens the form for its item, with a name already proposed:
the file's name, or the CAD program's default. From version 26.12.26, saving it unchanged asks
whether to keep that name, because once the CAD file is attached the item can no longer be
renamed. **Change the name** goes back to the field.

![The question whether to keep the proposed name](images/keep-name.png)

### Watching an upload or a download

While a CAD program is sending files to EasyPDM or fetching them, the app shows a list of
those files on the right. Each one is ticked off as it completes, the one in progress spins,
and a counter says "3 of 7"; a failure is marked in red and the rest carries on. An
assembly's list is laid out like its tree, and a finished sub-assembly folds into one line
with a "+N" count. **Cancel** stops the rest of the transfer after the file already on its
way; whatever has gone through stays, and the notifications get a report of how far it got.
It works the same from every CAD program, in both directions.

From version 26.12.24, the row in progress slowly fills during an upload as its file
arrives. An item is sent as several files (the CAD file, STEP, the 3D view, a picture), and
the row fills for each of them.

![The transfer panel during an upload: the row of the file on its way is partly filled](images/transfer-progress.png)

### Downloadable documentation

From a Project, Assembly, or Part you can download the complete set of attached files
as a ZIP, choosing which file extensions to include — handy for sending a full set of
drawings to a client. For an assembly the dialog also offers its **BOM** and **aggregated
BOM** (the same CSV files as under the BOM list), packed into the same ZIP.

The archive is named after what it came from and the day: an item's number, name and
revision as in its CAD file names, or the project's name, then the date as year-month-day —
e.g. `5(Assembly).A 2026-11-25.zip` — so several downloads don't get mixed up. All files are
on one level inside it.

![Download documentation: pick which file types go into the ZIP](images/using-documentation.png)

## Catalogs and search

### Materials, Manufacturers and Clients

Company-wide catalogs (main menu tabs) you pick from instead of typing by hand: a
**Material** has a name and group/subgroup; a **Process** has a description and
translations (see [Processes](#processes)); a **Manufacturer** has contacts and a
Series/Type + Subtype list of what it supplies; a **Client** has a name, any number of
second names/trade variants, its own contacts, and its own document tree (e.g. norms) —
separate from project files. A Project can optionally be linked to a Client — and, when
that client has several, to one specific Name 2, after which the project selector shows
"Project (Client, Name 2)". The client lists its projects, and each second name lists the
projects filed under it, both with a jump to the project. An administrator can make the catalogs read-only for
everyone else (see [Settings → Users](Settings#users)).

![The Materials catalog with groups and subgroups](images/using-materials.png)

![A client: its projects, contact people and its own document tree](images/using-clients.png)

![A client's second name: its projects, the client's contacts and files (read-only here) and its own](images/using-client-name2.png)

### Search and the whole database

The **Whole database** tab searches all items regardless of project — by name, number,
tags, kind. Filters can be saved for reuse.

When you add a tag to an item, the field lists the tags already in use (those the item does
not have yet) and narrows them as you type; picking one adds it, and a new tag is typed and
added with Enter. Administrators see every tag with its count, and can delete unused ones,
under [Settings → Tags](Settings#tags).

![Whole database: every item from every project, with filters by type, kind, manufacturer, client and tags](images/using-database.png)

## Notifications and accounts

### Notifications

A bell icon shows events needing your attention: items awaiting review, revisions, a
client verification result on something you created, the report of a finished upload or
download from a CAD program, project assignment changes, low disk space (administrators), and
more — each type can be turned off individually in
Settings → Notifications.

![The notifications list under the bell icon](images/using-notifications.png)

### On a phone

From version 26.12.24 EasyPDM fits a phone screen: open the same address in the phone's browser.

- The button at the top left opens the menu, with the language and **Log out** at the bottom.
- A list and the details are two screens. Tap an item to open it; **Back to list** or the phone's own Back returns to the same place in the list.
- In the whole database the filters are behind the **Filters** button. A wide table, such as the BOM, scrolls sideways.

![EasyPDM on a phone: the menu, a project's structure and the details of an item](images/phone.png)

### Accounts and access

Two roles: **administrator** (full access, all projects, account/server settings) and
**user** (only assigned projects). Every account has a first and last name — they go into
the drawing title block. Everyone manages their own interface language
(Polish/English/German, French from the release after 26.12.27), theme and notifications; the full list of options is on the
[Settings](Settings) page.
