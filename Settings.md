# Settings

Everything under the gear icon in the left bar. The list adapts to who is logged in:
administrators see every section, other users see only their own (Notifications,
Appearance, Language, My projects, Author, Support).

Screenshots come from a demo database with made-up data; your server looks the same,
with your own users and projects.

| Section | Who | What it is for |
|---|---|---|
| [Users](#users) | admin | accounts, project access, who may release items and change catalogs, CAD macro logins |
| [File storage](#file-storage) | admin | where files live, allowed file types, backups, restore, clearing data |
| [Recycle bin](#recycle-bin) | admin | deleted items: restore them, delete them for good, how long they wait |
| [Logs](#logs) | admin | the server's log, day by day |
| [Numbering](#numbering) | admin | number prefixes, zero padding, the name in record names, rewinding the sequence |
| [Tags](#tags) | admin | every tag in the database, deleting a tag everywhere |
| [BOM](#bom) | admin | which optional columns the BOM shows, in the panel and the CSV exports |
| [Milestones](#milestones) | admin | the stages of an assembly's work in My work, on or off |
| [Company](#company) | admin | company name and logo for drawing title blocks |
| [Notifications](#notifications) | everyone | which events reach your bell |
| [Appearance](#appearance) | everyone | light or dark theme, 3D view on or off |
| [Language](#language) | everyone / admin | interface language; documentation languages and document labels (admin) |
| [My projects](#my-projects) | everyone | the projects you can open |
| [Author](#author) and [Support](#support) | everyone | version, licence, repository; buying the author a coffee |

## For administrators

Seen only by administrators.

### Users

![Settings → Users](images/settings-users.png)

#### Accounts

"+ Add user" asks for a login, a password (at least 8 characters), a display
name, **first and last name** and an optional e-mail. First and last name are required
because they go into the "drawn by" and "approved by" fields of drawing title blocks; an
older account without them is marked in yellow until someone fills them in. Each row has:

- the **role** — *Administrator* (everything, every project) or *User* (only the projects
  assigned below);
- the **pencil** — edit name, e-mail and login;
- the **key** — set a new password (it signs the person out of their other sessions and
  CAD macros). From version 26.12.27 you confirm it with your own password;
- the **bin** — delete the account. The last administrator can be neither deleted nor
  demoted, so the server always keeps one.

**Your own password** (from version 26.12.27): every user changes it with the key next to
"Log out", on a phone in the menu. It asks for the current password and for the new one twice.

![Changing your own password](images/change-password.png)

#### Project access

Pick a project, then tick the users who should see it. Administrators
always see every project.

#### Releasing items

Off by default. When on, only an administrator can set the
"Released" status: an author sends an item for review and someone with the rights
releases it. Other users see the Release button greyed out with an explanation, and the
server refuses the change from a CAD macro too. Items already released stay released.

#### Editing catalogs

Off by default. When on, Materials, Processes, Manufacturers and
Clients are changed only by an administrator; everyone else still browses them and picks
from them when describing items.

#### Logged-in CAD macros

Every macro login (FreeCAD, SolidWorks, SolidCraft, MitCad, the EasyPDM
add-ons and companion — also those signed in through the browser, see
[CAD Integrations](CAD-Integrations#logging-in-through-the-browser)) gets its own token,
separate from the browser, valid for a year. The list shows which macro, whose it
is, when it was last used and when it logged in. The bin signs out only that macro — at its
next operation it opens the browser sign-in again (on servers before 0.9: asks for the
password). Changing a user's password signs out all of
their macros.

### File storage

![Settings → File storage](images/settings-storage.png)

#### Current location / New location

The folder on the server where attachments and CAD
files are kept, with how many files and how much space. "Change location" moves it; you
choose whether the existing files are moved along or stay where they are.

The folder may be on a network disk. From version 26.12.23, a disconnected disk
is recognised: EasyPDM keeps a small file named `.easypdm-storage` in it, and
while the server does not see that file it accepts no uploads and makes no backups, and this
page says the storage is not available. It goes on by itself once the disk is back. Do not
delete the file. If you replaced the storage with an empty disk on purpose, put an empty file
of that name in it.

#### Allowed file types

With an empty list the server accepts every file, as it always
has. Once you add extensions, it accepts **only those types**, each with its own size
limit in MB (empty = no limit) — a CAD assembly can be allowed 1000 MB while a PDF gets
50. A file of any other type, or over its limit, is refused in every place that stores a
file: CAD macro uploads, attachments, project and client documents. An oversized upload
is stopped before it is written to disk.
"Add the types the CAD macros use" fills in what the CAD integrations send (`.fcstd`,
`.sldprt`, `.sldasm`, `.slddrw`, `.dwg`, `.sc` for SolidCraft (from
EasyPDM 0.9.2; add it by hand before), `.mitcad` for MitCad (from EasyPDM 26.12.20; add it by hand before), `.step`, `.stp`, `.pdf`, `.png`, and from EasyPDM 26.12.1 `.glb` for the 3D view),
and the page warns while one of them is missing, as in the screenshot — a list that
forgets `.png` would quietly break every macro's preview image.

#### Backup

"Download backup" gives one ZIP with the database and the whole file storage.

#### Restore from backup

Upload such a ZIP to replace the current database and files.
This overwrites everything and cannot be undone. A backup made on another server finds
its files in this server's storage location and brings its database up to date on the
spot. Files added since the backup go; a file the backup lacks because it could not be
reached when it was made is kept if the storage still has it, and the page says how many
files are missing altogether (since 26.12.22). The storage needs room for the
backup's files that differ from the ones already there; when it does not have it, the restore
stops and nothing is changed. A restore cut short later, for example by a power failure, is
finished when the program starts again. A file that was already damaged when the backup was made
(listed in it in `damaged-files.txt`) does not replace a good one in the storage, and the page
names the files that are damaged after the restore. If restoring the database reports errors,
everything stays as it was and the page shows them; "Restore despite database errors" is the escape
hatch for a partly broken backup. While the database is being restored, other people's requests
are refused with a message (all since 26.12.24).

A stored file that is damaged is not handed out (since 26.12.24): a download says
so, and the documentation ZIP lists it in `DAMAGED FILES.txt` instead of packing it. To repair it,
upload the original again. When the item is locked by its status, put the good file from an older
backup back in the storage under the same name.

A backup made by an older version can be restored on a newer one. Up to 26.12.23 that could fail
with database errors: install the version that made the backup, restore there, then update.

#### Automatic backup

Daily, weekly (pick the day) or monthly (pick the day of the month),
at a chosen time, keeping the last *N* backups. The time is the server's own; in Docker that is
UTC unless `PDM_TIMEZONE` is set in `.env` (from version 26.12.27).

A backup missed because the server was off is made when it is on again, also on another day
(from version 26.12.27; earlier only on the same day).

#### Danger zone

Deletes chosen categories of data for good — the whole database or
projects, materials, manufacturers, clients, processes and the company profile — with
their files on disk. User accounts and server settings always stay. Meant for starting
from a clean slate after testing; download a backup first if in doubt.

### Recycle bin

Everything deleted with "Delete completely" waits here, one row per deletion: a folder comes
with its contents ("with contents: 2"), and each row says who deleted it, when, and when the
server deletes it for good. **Restore** puts it back exactly as it was — files, history,
tags, its place in folders and assemblies (since 26.12.22, not in an assembly
that was reviewed or released without it since: that BOM is approved as it is, and the page
says so); **the bin icon** deletes it for good at once, and
**Empty the bin** does that for everything.

![Settings → Recycle bin: how long items wait, and what is in the bin](images/settings-recycle-bin.png)

#### Days in the bin

How long a deletion waits before the server deletes it for good — 30 by default, checked
every hour. **0 switches the bin off**: deleting then removes items at once, as before;
what is already in the bin stays until you empty it or restore it.

### Logs

![Settings → Logs](images/settings-logs.png)

The server writes one log file per day. Pick the **day**, narrow it down with **Filter
lines**, **Refresh** to see new lines, or **Download full file** to send it to someone.
The first place to look when an upload or a macro does something unexpected.

### Numbering

![Settings → Numbering](images/settings-naming.png)

#### Prefixes

A letter (or a few) put in front of the number of newly created items of
each kind — e.g. `C` for manufactured parts gives `C12`. Purchased and client assemblies
share the prefix of the matching part kind; manufactured assemblies have their own.
Changing a prefix never touches existing items: theirs was frozen when they were created,
because it is part of their file names.

#### Zero padding

Pads numbers to a fixed width (`0012` instead of `12`). Like the prefix,
it applies only to items created after the change.

#### Item name in the record name

On: a record reads `number(name)`, e.g. `C0012(Bracket)`,
and that is the name the CAD macros give the file. Off: just `C0012`, and the name lives
only in the item's properties. Again, only for items created afterwards.

#### Numbering rewind

Sets the number the next item will get — possible only when no
existing item has that number or a higher one, typically to reclaim the numbers left by
deleted test items. The line above the field shows the next number and the highest one in
use. Items in the [recycle bin](#recycle-bin) count too: they keep their number while they can
still be restored, so delete them for good there before rewinding past them.

### Tags

![Settings → Tags](images/settings-tags.png)

Every tag used in the database, with how many items carry it. Search them, show all or only
the unused ones, and delete a tag — it disappears from every item at once (released ones
included), from the suggestions and from the Whole database filter. The confirmation says
how many items it is on.

### BOM

Which optional columns the BOM shows — **material, standard, manufacturer, series/type,
subtype, order numbers 1 and 2, processes** — ticked on or off. It applies to the BOM in an
assembly's panel and to both CSV exports (and so to the documentation ZIP). Position, name,
revision and quantity are always there. All columns are on to start with; a column added in
a later version shows up until you switch it off.

![Settings → BOM: the optional columns, each on or off](images/settings-bom.png)

### Milestones

![Settings → Milestones: switched on, the four stages in order, each with its translations](images/settings-milestones.png)

The stages every assembly's work goes through in
[My work](Using-EasyPDM#milestones), in the order they are done.

#### On / Off

Off, My work goes back to one percentage per assembly; the list is kept and can
still be edited.

#### Names and translations

A milestone is named in the default documentation language
(Settings → [Language](#language)); the field saves when you leave it. The button next to it
shows how many of the other documentation languages have a translation and opens them, one
language at a time, as for processes. My work shows each project's milestones in **that
project's main language**, or in the default language where a translation is missing. A
documentation language cannot be deleted while a milestone has its only name in it.

![The translations of a milestone: its name in the default language and one other language picked from the list](images/settings-milestones-translations.png)

#### Order, adding, deleting

Drag a row by its handle to change the order; the empty row at the
bottom adds a milestone at the end; the bin deletes one. Entries already written about a
deleted milestone stay in the history but no longer count towards progress.

### Company

![Settings → Company](images/settings-company.png)

The **company name** and **logo** (PNG or JPEG, up to 2 MB, ideally square on a white or
transparent background) that the CAD macros put into the drawing title block. See
[CAD Integrations → Drawing sheets](CAD-Integrations#drawing-sheets).

---

## For everyone

Every user has these; Language has an administrator part.

### Notifications

![Settings → Notifications](images/settings-notifications.png)

Which events reach your bell: items waiting for review, released or sent back to work, new
revisions, client verification results, being added to or removed from a project, a
project deleted, your password changed by an administrator, the report after a CAD macro
run, and — for administrators — low disk space on the file storage and (since
26.12.22) an automatic backup that failed, was made without some files or has damaged ones. Each one is a switch
of its own, per person.

### Appearance

![Settings → Appearance: the theme and the 3D view](images/settings-appearance.png)

- **Theme:** light or dark.
- **3D view:** **On** shows the "Turn in 3D" button on a model's picture
  ([Using EasyPDM → Turning the model in 3D](Using-EasyPDM#turning-the-model-in-3d)); **Picture
  only** hides it, for a computer whose graphics card or memory struggles with it. The picture of
  the model stays either way.

Both are remembered in this browser only, so each computer can have its own.

### Language

![Settings → Language](images/settings-language.png)

#### Interface language

English, Polish, German or French (from the release after 26.12.27) for the application itself, remembered
in this browser. Everyone chooses their own. (Messages coming from the server are in
English whatever you pick.)

The rest of the page is for administrators. It is about the language **documentation** is
written in, which is separate from the interface language — a Polish engineer can work in
a Polish interface on a project documented in English.

#### Default documentation language

The language a new project's documentation is in
unless chosen otherwise.

#### Documentation languages

The languages your company documents in: a full name and a
code of 1–3 capital letters (`EN`, `PL`, `DE`, …). English and Polish come built in. A
project picks its main language from this list and, if it is multilingual, which other
languages it carries; process names and descriptions and item names then get translations
in those languages.

#### Labels in documents

The labels EasyPDM writes into the documents it produces, per
documentation language: the column headers of the **BOM CSV export** and the fields of the
**drawing title block** (Drawn by, Approved by, Drawing number, the processes and revision
table headers…). English, Polish and German are built in; an empty field means the built-in
label (shown in grey), and any other language starts from English. A document always uses
its project's main language.

### My projects

![Settings → My projects](images/settings-myProjects.png)

The projects you have access to. The section is named after you.

### Author

![Settings → Author](images/settings-author.png)

The version running on the server, the licence (MIT) and a link to the repository.

### Support

![Settings → Support](images/settings-support.png)

EasyPDM is free and maintained in spare time; this is where you can buy the author a
coffee if it has been useful. Completely optional.
