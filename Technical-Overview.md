# Technical Overview

For administrators and developers. This page is a summary — the authoritative,
actively-maintained detail lives in
[`TECHNICAL.md`](https://github.com/pawelcel/EasyPDM/blob/main/TECHNICAL.md) in the
repository (also available in Polish and German).

## Architecture

- **Backend** — ASP.NET Core (.NET) minimal API, `Npgsql` with no ORM, endpoints split
  by function under `EasyPDM.Api/Endpoints/`. Serves the built frontend straight from its
  own `wwwroot/`. A custom file logger writes daily-rotated logs (30-day retention),
  visible in the app under Settings → Logs.
- **Frontend** — React 19 + Vite + TypeScript + Tailwind v4 + shadcn/ui, built into
  `EasyPDM.Api/wwwroot/`. Fully translated (Polish/English/German, French from the release after 26.12.27), light/dark theme.
- **Database** — PostgreSQL. `db/schema.sql` holds the full schema from scratch;
  `db/migrations/` holds the incremental migrations for an existing database. Migrations
  are embedded in the program and applied automatically on every startup — no manual
  `psql` step needed.
- **Tests** — `EasyPDM.Api.Tests`, xUnit + `WebApplicationFactory`, run the whole
  application against a real PostgreSQL instance (a separate schema, reset before every
  test class).
- **CAD integrations** — in repositories of their own:
  the FreeCAD add-on, [pawelcel/EasyPDM-FreeCAD-Addon](https://github.com/pawelcel/EasyPDM-FreeCAD-Addon), the
  SolidWorks macros and add-in, [pawelcel/EasyPDM-SolidWorks-Addon](https://github.com/pawelcel/EasyPDM-SolidWorks-Addon),
  and the SolidCraft plugin (WebAssembly) with its companion (.NET, the network part SolidCraft
  plugins cannot do), [pawelcel/EasyPDM-SolidCraft-Addon](https://github.com/pawelcel/EasyPDM-SolidCraft-Addon),
  and the MitCad tray program (.NET, through MitCad's local channel and `mitcad-cli`),
  [pawelcel/EasyPDM-MitCad-Addon](https://github.com/pawelcel/EasyPDM-MitCad-Addon) — all talk to the same REST API a browser session uses. See
  [CAD Integrations](CAD-Integrations).

## Data model, in brief

- **Items** (`items` table) have one of four types: Folder, Part, Assembly, or Other
  file. Parts and Assemblies get a number from a single global sequence, a status
  (in progress → under review → released, plus cancelled), a revision letter, and an
  owner/lock. An Assembly's move to "under review"/"released" is additionally gated on the
  status of its **direct** BOM children (`GET /api/items/{id}/status-precheck` reports what
  is blocking; `PATCH .../status` enforces it and, with `promoteChildren`, moves the
  children and the assembly in one transaction).
- **Structure** is a separate table, `item_relations` (parent/child/quantity/position) —
  not a tree column on `items` — so the same Part/Assembly can be shared as a component
  across several assemblies and projects at once. A Part/Assembly can also exist with no
  project at all (`project_id` is nullable), reachable only through "Whole database" —
  useful for components that should exist purely as BOM entries, not as their own
  project-level item.
- **Owner/lock** is independent of status: the creator of a Part/Assembly becomes its
  owner and locks it for editing; only the owner (or an administrator, explicitly) can
  edit or release it. Released/cancelled items have no owner and can't be locked.
  Editing outside "in progress" status is otherwise blocked.
- **Catalogs** (Materials, Manufacturers with Series/Type/Subtype, Clients with Name 2
  variants) are company-wide tables linked to items **by name**, not by foreign key —
  deleting or renaming a catalog entry never rewrites items that already reference it.
- **Attachments** (`item_attachments`) are files attached to a Part/Assembly/File,
  separate from the tree structure — this is what CAD files, STEP/PDF exports, and
  drawings are uploaded as. `project_attachments` is the project-level counterpart, where
  a nullable `role` column marks the quote and order-confirmation slots and leaves NULL
  for ordinary files.
- **Client verification** (`item_client_verifications` plus its own attachments table) is
  keyed on the pair (item, project), not on the item alone — the same Part in two projects
  is accepted by two different clients. A NULL `result` is not a third dictionary value but
  literally "no verdict yet", i.e. in progress, and each entry stores the revision it
  covered.
- **History** — every item's detail panel shows a full chronological log: creation,
  status changes, revisions with comments, attachments added/removed, lock/release
  events; the app draws it as a graph together with the item's problems, or lists it.

Full detail (state machine transitions, BOM CSV export variants, project-deletion
semantics, numbering-sequence recovery, etc.) is in `TECHNICAL.md`'s "Data model" and
"Login, roles, and project access" sections.

## Login and access

Session-cookie auth (`pdm_session`, 30-day validity), PBKDF2 password hashing; the
database keeps only a SHA-256 of each session token. CAD programs hold their own revocable
token, valid for a year and also stored only as a hash — got by approving the program in the
browser (device login, `POST /api/auth/device/start` / `token`, EasyPDM 0.9) or, for older
setups, from `POST /api/auth/macro-login` with a password. Two
roles: **administrator** (full access, every project) and **user** (only projects
they're assigned to via `project_users`). A fresh, empty database seeds a default
`admin`/`admin` account on first startup — change the password immediately.

## API surface

The REST API (`/api/*`) is grouped by resource: auth (including the browser-login
"ticket" exchange the CAD macros use to open an already-logged-in browser), projects,
items/nodes (create, move, duplicate, delete, status, lock/release), relations/BOM,
attachments and documentation download, materials/manufacturers/clients catalogs, users,
notifications, processes, documentation languages and document labels, the drawing title
block data (`GET /api/items/{id}/title-block`), client verification and project documents,
the CAD-side helpers (form requests to the open browser tab, the transfer progress list, and
`POST /api/items/cad-versions`, which tells a CAD program whether its local copies of
components are the current files), and system settings (numbering, storage,
allowed file types, backups, logs, company profile). The full,
authoritative endpoint table is in `TECHNICAL.md`.

## Deployment paths

Three ways to run EasyPDM, all covered in detail in `TECHNICAL.md`:

- **Windows installer** (`packaging/windows/`, Inno Setup) — produces
  `EasyPDM_Windows_v<version>.exe`.
- **Linux, Docker** — `install-easypdm-docker.sh` builds the images from a clone; without
  cloning, `docker-compose.yml` alone pulls the published images
  `ghcr.io/pawelcel/easypdm-api` and `ghcr.io/pawelcel/easypdm-postgres`.
- **Linux, native** — `install-easypdm-linux.sh`, a self-contained
  `EasyPDM-Linux-x64_v<version>.tar.gz` package installed as a `systemd` service.

## CI/CD

GitHub Actions workflows under `.github/workflows/`: build + integration tests on every
push/PR, Windows/Linux installer builds that actually install and smoke-test themselves
on a clean runner, Docker image publishing (`:edge` on every push to `main`, `:latest`
+ `:vX.Y.Z` on a version tag), and `create-release-draft.yml`, which on a version tag
checks that the version numbers in the repo match the tag, builds both installers,
extracts release notes from the matching `CHANGELOG.md`
section, and opens a **draft** GitHub Release — publishing is always a deliberate, manual last
step. `reset-demo-db.yml` resets the public demo's database daily. The FreeCAD, SolidWorks,
SolidCraft and MitCad integrations each have their own check and release workflows in their repositories.
