# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

## [Unreleased]

## [2.18.0] - 2026-10-12

### Added

- **Migrations that arrive with `vendor/` no longer meet the old code.** A
  release shipping a package whose new version needs a schema change — Shield
  adding a column — used to run the new code on the old schema until somebody ran
  `migrate --all`, with a 500 on every request in between. Migrations only ever
  ran for the application's namespace, and before `vendor/` was swapped, so the
  package's own were invisible at that point.

  The update now reads them from the manifest when it is downloaded and lists
  them next to a box, ticked by default: *Run the migrations this release brings
  right after the update*. Ticked, it writes the release and **stops with the
  maintenance window open** (`Config\Updater::$finalizeTtl`, an hour). The panel
  shows a *Run migrations* button; `updater:apply` starts the new
  `php spark updater:finalize` in a new process by itself. That process has the
  new `vendor/` loaded, runs `migrate --all`, checks each migration the release
  brought is now recorded, records the batch so a rollback reverts it with the
  update's own, and closes the window.

  If it fails, the update stays pending, the site stays in maintenance, and
  another update is refused; restoring the backup or finishing the step ends it.
  `updater:apply --skip-package-migrations` and the unticked box keep the old
  behaviour. `updater:finalize --accept-missing` ends a step whose migrations ran
  but are not all recorded.

  The panel warns when the `maintenance` filter is not registered, since nothing
  would then answer 503. Migrations kept in `tests/`, `_support/`, `examples/`,
  `fixtures/` or `docs/` directories of a package are ignored.

### Upgrading

Register the `maintenance` filter if you have not (see the README) — it is what
turns the wait into a 503 instead of an error. A published copy of the panel view
(`updater:setup --views`) does not get the new box or the *Run migrations*
button; the command line works regardless.

## [2.17.1] - 2026-10-09

### Fixed

- **Reverting migrations on a rollback no longer reverts later ones.**
  `regress()` reverts every batch above its target, so restoring an older update
  with *revert migrations* ticked also reverted the migrations of every update
  applied after it, data included. The box is now offered only while that
  update's batch is still the last one, and the choice is checked again when the
  restore runs, whatever the form says: if anything has migrated since, nothing
  is restored.

- **Only one update or restore runs at a time.** Two at once — the panel and the
  CLI, a double click — shared a backup directory and fought over the
  maintenance window. A lock in `writable/` now refuses the second one with a
  message; it is released when the process ends, however it ends, so a crashed
  update cannot leave the next one refused. Backup names have one-second
  resolution, so a taken name now moves to the next free second instead of
  colliding.

### Upgrading

Nothing to do.

## [2.17.0] - 2026-08-18

### Added

- **A release can carry files from the application root**, not just the
  directories it covers. `composer.json` and `composer.lock` are the reason:
  a release that ships `vendor/` without them leaves the two describing
  different dependency sets, and the next `composer install` on the server
  quietly undoes the update.

  ```bash
  php spark update:manifest --roots app,public,vendor --files composer.json,composer.lock
  ```

  The manifest gains `root_files`, and those files are hashed, shipped, diffed,
  backed up, verified and restored like any other.

- **Off unless an installation opts in.** `Config\Updater::$allowedFiles` is
  empty by default, so a release declaring a root file is refused by name until
  someone adds it. Writing beside `app/` reaches `composer.json`, `spark` and
  whatever else the root holds — that is a wider perimeter than the rest of the
  system, and it stays shut until it is asked for.

  `.env`, `.htaccess` and the `.git*` files are refused whatever the list says.
  `.env` holds the credentials the application runs on and belongs to whoever
  deploys it, never to a release.

- **Root files are only ever written, never deleted.** A release that stops
  shipping `composer.json` has stopped managing it, which is not the same as
  asking for it to go — so it is left alone, and a diff asking to delete one is
  refused outright.

### Upgrading

Nothing to do; without `$allowedFiles` nothing changes. To start shipping them,
add the names to your app's config *before* publishing the release that
declares them — an installation refuses what it does not allow, which is the
point, but it means the config change has to land first.

## [2.16.0] - 2026-08-18

### Added

- **What an update wrote is read back before it reports success.** Every file
  it added or modified is hashed again on disk and compared to the manifest,
  every file it deleted is checked to be gone, and a swapped root is checked
  entry by entry.

  The hashes checked before writing say the archive was intact; these say the
  files are. Between the two sit a disk that filled up, a copy that stopped
  half way, a permission that refused quietly, and an opcache serving something
  else.

  Drift is reported, not acted on: the files *are* written, so the panel says
  which ones do not match and names the backup to restore, and
  `updater:apply` prints them and exits non-zero. Rolling back automatically
  would mean a false positive could undo a good update, on its own, with nobody
  watching.

  `Config\Updater::$verifyAfterApply` turns it off — worth it for a tree large
  enough that a second pass over `vendor/` hurts, at the price of a partial
  write being reported as a success.

### Upgrading

Nothing to do. A release whose manifest carries no hashes — anything built
before 2.6 — has nothing to check and is applied as before.

## [2.15.0] - 2026-08-18

### Added

- **A rollback can revert the migrations the update ran.** Applying records the
  batch it created; restoring that backup offers a *revert migrations* box, and
  ticking it runs the `down()` side of exactly that batch.

  It runs **before** the files are put back, which is the only order that can
  work: restoring deletes the update's migration files, and a `down()` cannot
  run from a file that is no longer there. If reverting fails, nothing is
  restored — a schema that would not come back is worse undone by halves.

  Unticked, a restore behaves exactly as it always has: code goes back, the
  database stays where it is.

### Notes

- Only offered for updates applied from 2.15 onwards, since the batch has to
  have been recorded. Older backups still restore, without the box.
- `down()` drops what `up()` created, data included, and plenty of migrations
  have no meaningful `down()` at all. The box is unticked by default, and the
  confirmation says what it does. Expand/contract remains the way to make a
  release rollback-safe — see [Releasing](docs/releasing.md).

## [2.14.0] - 2026-08-18

### Added

- **A maintenance window while an update writes.** Applying a release is not
  atomic: between the first file written and the last root swapped, a request
  arriving sees a tree that is half one version and half the other. The window
  is now held open across that stretch and closed when it ends — including when
  applying fails.

  Opening it costs nothing on its own. What answers 503 is a filter you
  register:

  ```php
  // app/Config/Filters.php
  public array $aliases = [
      'maintenance' => \Forgelabme\Ci4Updater\Filters\Maintenance::class,
  ];

  public array $globals = [
      'before' => [
          'maintenance' => ['except' => ['admin/updates', 'admin/updates/*']],
      ],
  ];
  ```

  Exempting the panel is deliberate: an admin has to be able to reach it while
  the window is open, which is exactly when something may need rolling back.
  The response carries `Retry-After`, and `Config\Updater::$maintenanceView`
  replaces the built-in page.

- **The window expires on its own** — ten minutes by default,
  `Config\Updater::$maintenanceTtl`. An update killed halfway would otherwise
  leave the application answering 503 until somebody deleted
  `writable/updater-maintenance.json` by hand.

- **`php spark updater:maintenance [--on] [--off] [--for <seconds>]`**, for the
  work around an update rather than the update itself — a manual `composer
  install`, a schema change, a restore. With no options it reports, and exits
  `2` while the window is open.

### Upgrading

Nothing to do. Without the filter registered nothing changes; with it,
requests are held off for the seconds an update spends writing.

## [2.13.0] - 2026-08-18

### Added

- **A release can say what it needs to run**, and an installation that does not
  qualify refuses it while it is still whole. Until now a release built for a
  newer PHP installed cleanly and took the application down with it — panel
  included, which is also the way back.

  ```json
  "requires": { "php": "^8.2", "extensions": ["intl", "zip"] }
  ```

  `update:manifest` fills this in from your `composer.json` — the `php`
  constraint and every `ext-*` you require — so a release declares the truth
  without anyone maintaining a second list. `--requires-php`, `--requires-ext`
  and `--no-requires` override it.

  Constraints are read as `^8.2`, `~8.2`, `>=8.2`, `>=8.2 <9.0`, `8.2` and
  friends. One this installer cannot read is refused rather than ignored: a
  constraint that is not understood is not a constraint that is honoured.

  A manifest without `requires` installs exactly as before, and the check runs
  on the signed manifest — after the signature, before the diff.

### Upgrading

Nothing to do. Regenerate your manifests to start declaring requirements;
releases already published keep working untouched.

## [2.12.0] - 2026-08-18

### Added

- **`php spark updater:check` and `php spark updater:apply`** — the update
  pipeline from a shell, for hosts you reach over SSH, for a deploy script, and
  for the moment the panel itself is what broke.

  ```
  updater:check [--quiet]      0 up to date · 2 update available · 1 check failed
  updater:apply [--yes] [--dry-run]
  ```

  `updater:apply` does what the panel does, in one process: it reads the feed,
  refuses to go on if the signing key it needs is unreadable, downloads,
  verifies the signature, prints the diff, asks, then backs up, writes, runs
  pending migrations and prunes old backups. `--dry-run` stops after the diff
  and removes what it downloaded; `--yes` skips the question.

  The panel and the commands now read the feed through one class, so they
  cannot disagree about what the server is offering.

### Upgrading

Nothing to do. The commands appear in `php spark list` as soon as the package
is updated.

## [2.11.0] - 2026-08-18

Four hardening changes, from a security review of the download path. Nothing
here needs configuring, and nothing changes for an install already doing the
right thing.

### Security

- **The panel's routes now carry the `csrf` filter themselves.** They download
  a release and write it into `app/`, and a stock CodeIgniter install ships the
  global csrf filter commented out — so the package no longer leaves that to
  the application. Without it, an admin who merely visited a hostile page could
  be made to download and apply a release chosen by somebody else, which with
  `Config\Updater::$publicKeys` unset is remote code execution.

  The filter you pass to `routes()` is kept alongside it, and CodeIgniter
  de-duplicates filters, so an app that already enables csrf globally still
  runs it once.

- **Release URLs are checked before anything is fetched, and the token no
  longer follows them anywhere.** `zip_url` and `manifest_url` arrive through
  the panel's form, filled from whatever the update server answered. From now
  on:

  | | |
  |---|---|
  | Scheme | `https://` anywhere; `http://` only back to a server configured that way. `file://`, `php://`, `ftp://` and the rest are refused outright. |
  | Token | Sent only to the configured update server's own origin. A release hosted on GitHub or an object store is fetched without it. |

  Refusing `file://` closes a local-file read; pinning the token closes an
  archive URL that quietly exfiltrated the update-server credential.

- **Redirects are followed by hand, and the token is dropped when the origin
  changes.** PHP's `follow_location` replays every request header at each hop,
  the `Authorization` header included and whatever the new host is — one 302
  and the token was handed to a stranger. This affected the archive download
  and the panel's own version check, which no longer builds a stream context of
  its own.

- **The panel says so when the update server is plain HTTP.** Everything that
  server answers is written into the application, so a cleartext connection is
  a stranger's write access to `app/`. The documentation always said to use
  https; now the page says it too, where someone will read it.

### Upgrading

Nothing to do. Two things worth knowing:

- If your application posts to `/admin/updates/*` from anywhere other than the
  panel, those requests now need a CSRF token.
- If your update server answers a release URL on a *different* origin and
  expects the project token with it, that token is no longer sent. Serve the
  archive from the server's own origin, or make it reachable without the token
  — which is what a signed release lets you do safely.

## [2.10.0] - 2026-08-07

### Changed

- **`updater:keygen` writes the two keys to two directories**, because they
  have opposite requirements and one directory guarantees that one of them is
  wrong.

  | | Where | Why |
  |---|---|---|
  | `release-signing.key` | `writable/keys/` (unchanged) | Signs. Never deployed, never committed. |
  | `release-signing.pub` | `app/Config/keys/` (new) | Verifies. Ships with every release, since `app/` is in `SCAN_DIRS`. |

  Both used to land in `writable/`, which is in no release and in no git
  checkout — so following the documented setup produced an app whose public key
  could never arrive, and every update was refused. 2.9.1 made that failure
  legible; this removes it.

  `--out` still points the private key somewhere else, and `--pub-out` does the
  same for the public one. The command also prints the public key as a
  ready-to-paste PHP snippet, for anyone who would rather inline the PEM in the
  config and have no file to deploy at all.

  Existing installs are unaffected: this changes where a *new* key pair is
  written, not where an app looks for one.

### Documentation

- **The layout must render flash messages — now said outright, with the code.**
  It was one clause ("should render success/error flash messages") with no
  snippet and no consequence stated. The consequence is that the panel reports
  every outcome through flashdata and renders none of it itself, so a layout
  that ignores them makes it fail in complete silence: you click, the page
  reloads, nothing happened and nothing said why.

  `docs/configuration.md` now has the snippet and a way to check it in one
  minute — point the update server URL at something unreachable and press
  *Check*. An error means the wiring is right; silence means it isn't.

- `docs/signing.md` documents the split, and drops the guidance that sent the
  public key into `writable/`.

## [2.9.1] - 2026-08-07

### Fixed

- **A public key that could not be read was reported as an invalid
  signature.** The two call for opposite fixes — deploy a file, versus rebuild
  a release — so the wrong message sent you inspecting your signing process
  while the actual cause was that the key had never reached the server.

  The usual way in: `$publicKeys` points into `writable/`, which is where
  `updater:keygen` writes and what the documented example showed. That
  directory is in no release (`SCAN_DIRS` covers `app/` and `public/`) and is
  excluded by CodeIgniter's own `.gitignore`, so a normal deploy leaves the app
  with no key at all.

  Unreadable keys are now detected before the signature is judged, and the
  message names the path and the reason. A key that is merely one of several
  still doesn't matter: one usable key is enough, which is what key rotation
  depends on.

- **The panel says so on load**, not only when an update is attempted. No
  update can succeed while no key is readable, so waiting for someone to try
  one hid the cause behind an unrelated symptom.

### Documentation

- `docs/signing.md` states that the public key has to be deployed and that
  `writable/` never is, with two locations that work — `APPPATH`, which ships
  with every release, or the PEM inline in the config. The private key is the
  one with something to hide; the public key has nothing to protect and nothing
  to gain from living out of reach.

## [2.9.0] - 2026-08-07

Nothing here changes how an update works. It fixes the fact that a new install
had no usable way to reach the first one.

### Fixed

- **A fresh install could not be configured without reading the package
  source.** `updater:setup` finished by saying "set `update_server_url`", and
  there was no way to act on it: the panel has no field for it, there was no
  command, the default settings file did not exist yet — so its very name and
  shape were undiscoverable — and the documentation said "set them directly"
  without showing what "them" looked like.

  `updater:setup` now creates `writable/updater_settings.json` with both keys
  empty. The file exists, sits in plain sight, and its shape is obvious. An
  existing file is never touched, and a project using a custom
  `Config\Updater::$settingsClass` is left alone.

- **The panel's "no update server configured" message now says where to go.**
  It named the key and stopped there, at exactly the point where someone is
  stuck. It now gives the command to run and names the file — or the custom
  store, when one is configured.

### Added

- **`php spark updater:config`** — shows or sets the update server URL and
  token, writing through whatever `$settingsClass` is configured.

  ```bash
  php spark updater:config --url https://updates.example.com/api/my-app
  php spark updater:config --token <token>
  php spark updater:config --clear-token
  php spark updater:config          # print what is currently set
  ```

  URLs are validated as absolute http(s) and stored without a trailing slash,
  since the client appends `/latest.json` itself. The token is never printed
  back, only its length — the output belongs in deploy logs.

### Documentation

- The README shows the settings file's contents at the step where you need it,
  instead of linking elsewhere.
- Both the README and the configuration reference note that a `settings` table
  in your database comes from `codeigniter4/settings` via Shield, not from this
  package — which ships no migrations and creates no tables. An empty table
  with that name next to a missing settings file is a good way to lose an hour.

## [2.8.1] - 2026-08-06

### Fixed

- **The panel labelled the database "MySQL / MariaDB" whatever it was.** The
  row was hard-coded, so an install on PostgreSQL or SQLite was told it ran
  MySQL. It now reports `$db->getPlatform()` alongside the version.

## [2.8.0] - 2026-07-31

### Added

- **The panel warns when an update steps over a release that shipped a
  directory this one doesn't.**

  Only the latest release is ever offered, so an app on 1.1 installs 1.4
  directly. Harmless while every release covers the same directories — each
  rewrites them wholesale. Not harmless once they differ: if 1.2 shipped
  `vendor/` and 1.4 doesn't, that jump leaves `vendor/` exactly where it was,
  and no later release will pick it up.

  An app cannot see this on its own; it only hears about one release. It now
  sends `?from={installed version}` when checking, and a feed that understands
  it answers with `skipped_versions` and `missed_roots`. A feed that ignores it
  — a hand-written `latest.json`, any static host — answers as before and the
  panel has nothing to warn about. Requires `ci4-update-server` 1.4 or later to
  produce the fields.

- **Required steps.** A warning depends on someone reading it. A feed can now
  answer with an intermediate release *instead of* the newest one — marked
  `required_step`, with `latest_version` saying where the app ends up. The app
  applies it, checks again, and is handed the next one, walking the path
  rather than jumping to the end.

  Nothing changes in how an update is applied: the panel downloads and installs
  whatever version it is given. It just says why it is being offered something
  that isn't the latest, so nobody wonders. In `ci4-update-server` this is a
  checkbox per release.

### Fixed

- **The `.htaccess` guarding `.updater-swap/` was missing its Apache 2.2
  branch.** It shipped a bare `Require all denied`, which is a syntax error
  without `authz_core` — Apache answers 500 for the whole subtree instead of
  simply denying it. It now carries both branches, like CodeIgniter's own
  `writable/.htaccess`. Only reachable at all on a host whose document root is
  the application root rather than `public/`, and only once a release has
  swapped a directory.

### Upgrading

Nothing to do. The extra query parameter is ignored by feeds that don't
implement it, and both the warning and the step notice appear only when the
feed says there is something to report.

## [2.7.1] - 2026-07-31

### Fixed

- **`updater:setup` crashed when a file it publishes already existed.** The
  overwrite prompt called `$this->prompt()`, which `BaseCommand` does not
  provide — it is `CLI::prompt()`. Re-running setup died with *Call to
  undefined method* instead of asking.

  Only the overwrite path was affected, which is why it survived three
  releases: a first run publishes into an empty spot and never reaches it.
  Passing `-f` also skipped it.

## [2.7.0] - 2026-07-30

Builds on 2.6, which made a release declare the directories it covers. That
made shipping `vendor/` safe to *reason* about; this release makes it safe to
*write*.

### Added

- **`vendor/` can be shipped in a release**, built on your machine from the
  lock file and installed without the target host needing Composer, network
  access to Packagist, or memory for dependency resolution:

  ```bash
  composer install --no-dev --optimize-autoloader
  php spark update:manifest --roots app,public,vendor
  ```

  The receiving app needs `Config\Updater::$allowedRoots` to list `vendor`.

- **`Config\Updater::$swapRoots`** (default `['vendor']`) — roots replaced by
  swapping the whole directory instead of writing it file by file.

  `app/` and `public/` are fine written in place. `vendor/` is not: it is
  autoloaded lazily throughout a request, so a file-by-file rewrite exposes a
  mixed tree to every concurrent request for as long as the copy takes, and a
  rewrite interrupted halfway leaves no autoloader — no application, no panel,
  no rollback to get back from it.

  A swapped root is staged beside the live one, verified file by file against
  the manifest, then put in place with two renames. The only moment the
  directory is absent is between them; POSIX offers no atomic directory
  exchange, so that window can't be closed, but it is microseconds rather than
  the seconds or minutes of an in-place rewrite.

  The setting is inert until a release actually covers one of its roots.

### Changed

- **The previous tree of a swapped root is renamed aside, not copied.** It
  lands in `.updater-swap/<backup-name>/` next to the application rather than
  in `writable/backups/`: renaming is instant and needs no second copy of a
  dependency tree, which matters most on exactly the hosts this package
  targets. `rename()` only works within one filesystem, and `writable/` is a
  separate mount often enough — a Docker volume, for one — that putting it
  there would have been a trap.

  Rollback renames it back. Deleting or pruning a backup removes it, and the
  panel counts it in that backup's size.

  Add `/.updater-swap/` to your app's `.gitignore`.

- **Migrations now run between the two halves of an update** — after the new
  application code is written, before any directory is swapped. It is the only
  moment where the code on disk is new and the dependency tree in memory still
  matches the one on disk.

  Running them after a swap would resolve classes through autoload maps
  describing a tree that moved. Deferring them to a later request would be
  worse: the full boot, filters and user model included, would run new code
  against the old schema, and a 500 there would take the panel — and the
  rollback with it. `apply()` takes a `$beforeSwap` callback for this;
  everything still happens in one request.

- A swap is refused outright without a manifest, or when the manifest lists no
  file under a declared root — staging an empty directory and swapping it in
  would delete the dependency tree in one move.

- The swapped tree contains exactly what the manifest declares, not whatever
  the archive happens to hold, which is the rule the per-file path already
  followed.

### Upgrading

Nothing to do. `$swapRoots` defaults to `['vendor']` but does nothing until a
release covers `vendor/`, and no release does unless you build one with
`--roots`.

## [2.6.0] - 2026-07-30

### Fixed

- **A release now declares the directories it covers, and a diff is computed
  only within them.**

  The scope of an update used to live in two places that nothing kept in step:
  the `SCAN_DIRS` of the machine building the release, and the `SCAN_DIRS` of
  the machine installing it. `computeDiff()` subtracted a manifest from a live
  scan of the disk while assuming both described the same directories.

  When they didn't, one direction was already safe — a release covering a
  directory the installation doesn't scan was refused outright. The other was
  not: a directory the installation scanned but the release didn't ship read
  as *every file in it deleted*. Widening `SCAN_DIRS` to `['app', 'public',
  'vendor']` and then applying any release built without `vendor/` would have
  removed the autoloader, and with it the application, the admin panel, and
  the rollback that lives in it.

  `update:manifest` now records `roots` in the manifest, and the installing
  side scans exactly those. A directory outside a release's scope is never
  looked at, so it can never be seen as deleted.

  Manifests without `roots` predate this release and are read with the local
  `SCAN_DIRS`, exactly as before. Nothing to do when upgrading.

### Added

- `Config\Updater::$allowedRoots` — the directories a release is allowed to
  cover. Empty (the default) means `SCAN_DIRS`. A release naming anything else
  is refused **whole** rather than partly applied, since an install that took
  half a release would report a version it isn't running.

  It guards against a misbuilt release, not against a hostile update server:
  that server picks the roots, so it can declare ones you accept. Signing is
  what defends against a compromised server.

- `update:manifest --roots app,public,vendor` — cover something other than
  `SCAN_DIRS` for one release. Because scope now travels with each release,
  the following one can go back to `app,public` without the previous one
  appearing deleted. This is what makes "ship `vendor/` only when dependencies
  changed" a safe workflow.

- Backups record the scope of the update they undo, so a restore works in that
  perimeter rather than in whatever is configured later. Without it, a release
  that added files outside today's `SCAN_DIRS` would leave them behind — the
  half-restore `backup.json` exists to prevent.

### Security

- Roots arrive from the update server now, where before the list was local and
  trusted. They are validated as a result: a single directory name, no
  traversal, no dot-directories, and `writable` refused whatever the policy
  says — it holds the backups a rollback depends on.
- A release declaring a directory but listing no file under it is refused. It
  cannot be told apart from a truncated manifest, and read literally it means
  "delete everything in there".
- A restore that meets a recorded path outside its own scope now fails instead
  of skipping the file silently.

## [2.5.0] - 2026-07-30

### Changed

- **The panel is now rendered from the package instead of being copied into
  every app.** Publishing it made each interface change a manual merge, and —
  since the view lives under `app/`, which updates replace — an update could
  even overwrite the panel with an older copy of itself, silently removing
  features.

  Nothing breaks: an `app/Views/admin/updates.php` published by an earlier
  `updater:setup` still wins. Resolution order is `$viewPath` if set, then the
  app's view if present, then the package's.

- `updater:setup` no longer copies the view by default. Pass `--views` to take
  it over, at the cost of porting later changes yourself.

### Added

- `Config\Updater::$layout` (default `layout/main`) and `$appName`: the two
  things that used to force a copy of the view are now configuration, so most
  apps never need one.
- `Config\Updater::$viewPath` to pin a specific view.

### Upgrading

Nothing to do. To start following the packaged panel instead of your copy,
delete `app/Views/admin/updates.php` and set `$layout` and `$appName` in
`app/Config/Updater.php` — worth doing if you never customised the markup,
since it is what brings the Backups section and later additions in
automatically.

## [2.4.0] - 2026-07-30

### Added

- **Backup retention.** Every applied update left a backup behind and nothing
  ever removed them, so `writable/backups/` grew for the lifetime of the
  install. `Config\Updater::$keepBackups` (default **5**) caps how many are
  kept; set it to `0` to keep everything and manage the directory yourself.
- Backups can be deleted individually from the panel, which also shows how much
  disk the whole set occupies and states the retention in force.
- `pruneBackups()` and `deleteBackup()`.

### Upgrading

**Pruning deletes data, so it is deliberately narrow:** it runs only after an
update has been applied successfully — never on a page view — and always
removes the oldest first, so the backup written by the update you just ran is
never the one deleted.

The default of 5 does mean that the first update applied after upgrading will
prune older backups on an install that has accumulated more than that. Set
`$keepBackups = 0` in `app/Config/Updater.php` beforehand if you would rather
keep them all.

The disk total, the retention notice and the delete buttons live in the
published view, so refresh it (`php spark updater:setup -f`, re-applying any
customisations) to see them. Pruning itself works regardless of the view.

## [2.3.0] - 2026-07-30

### Added

- **Rollback from the update panel.** `UpgradeManager::rollback()` existed but
  was never reachable: the panel reported where the backup had been written and
  left you to restore it over SSH. A **Backups** section now lists the backups
  with what each one preceded, and restores any of them in one click.
- `apply()` writes a `backup.json` alongside each backup, recording the version
  it moved from and to and the exact diff it applied.
- `listBackups()`, `restoreBackup()` and `isValidBackupName()`.
- Backups whose update shipped migration files are flagged as such, in the
  listing and in the confirmation prompt. Restoring reverts code but never the
  database, so the panel now says how many migrations that specific update
  brought in instead of leaving a generic caveat in a footnote.

### Fixed

- **A rollback used to leave the files an update had added.** It only put back
  what it had saved — the modified and deleted files — so anything the update
  introduced stayed behind. With the diff now recorded in `backup.json`, those
  files are removed as well. Backups taken before this release still restore
  what they hold; they simply can't undo additions.

### Deprecated

- `rollback(string $backupDir)` in favour of `restoreBackup(string $name)`,
  which takes a backup name rather than a path and reports what it did. The old
  method still works and delegates to the new one.

### Upgrading

The **Backups** section lives in the published view, so an app that ran
`updater:setup` before this release won't show it until the view is refreshed:
re-run `php spark updater:setup -f` (it overwrites `app/Views/admin/updates.php`,
so re-apply any customisations) or copy the section across by hand. Everything
else works without changes.

Restoring a backup reverts **code only** — migrations already applied are not
undone.

## [2.2.0] - 2026-07-30

### Added

- **Optional release signing.** `Config\Updater::$publicKeys` is empty by
  default and nothing changes: releases are trusted on the strength of the
  connection to the update server, exactly as before. List one or more trusted
  public keys and a valid signature becomes *mandatory* — an unsigned release,
  or one signed by an unknown key, is refused.

  The asymmetry is the point: verifying a signature only when one happens to be
  present would buy nothing, since whoever can tamper with a release can also
  drop the signature. Opting in is what closes the gap left by the SHA-256
  manifest, which comes from the same server as the files it describes.

  What is signed is the exact bytes of `manifest.json`; the manifest hashes
  every file, so it covers the release transitively. The private key stays with
  whoever cuts releases and never touches the update server, which becomes a
  courier: compromising it allows withholding or replaying releases, not
  publishing code.

- `php spark updater:keygen` to generate the key pair, and
  `php spark update:manifest --sign <key>` to sign a release. The signature
  travels inside the archive as `manifest.json.sig`, so no change is needed on
  the server side — a plain file server or GitHub Releases works unchanged.
- `ReleaseSignature` (RS256 via `ext-openssl`; the envelope records its
  algorithm so another can be added later). Several keys may be trusted at once
  to allow rotation.
- `prepare()` now reports `signed` in its result.

See [docs/signing.md](docs/signing.md).

## [2.1.0] - 2026-07-30

### Security

- Manifest paths are now validated before use. Keys in a release manifest come
  from the update server and become destination paths under `ROOTPATH`, so they
  are checked to be relative paths inside a configured `SCAN_DIRS` entry —
  rejecting traversal, absolute paths, Windows drive letters, backslashes and
  NUL bytes. A release whose manifest contains such a path is refused as a
  whole rather than partially applied, and `apply()` re-checks every path
  because the diff crosses a request boundary in the session.

  This closes a gap rather than a known exploit: the ZIP extractor already
  skipped unsafe entries, so an unsafe manifest key had no extracted file to
  copy. The guard no longer depends on that coincidence.

### Added

- `UpgradeManager::isSafeManifestPath()` — public, so integrators can apply the
  same rule to their own tooling.
- `computeDiff()` now returns a `rejected` key listing the entries it dropped.

## [2.0.0] - 2026-07-29

### Changed

- **BREAKING** — `SettingsInterface` methods renamed from `get()`/`set()` to
  `getSetting()`/`setSetting()`, and `UpdaterSettings` follows suit.
  `CodeIgniter\Model` already declares
  `set($key, $value = '', ?bool $escape = null)` for the query builder, so
  the old `set()` contract made it impossible for a Model subclass — the
  most natural place to keep app settings — to implement the interface
  without a wrapper class. Custom stores implementing the 1.1.0 interface
  must rename their two methods; the default JSON store and its on-disk
  format are unchanged.

## [1.1.0] - 2026-07-29

### Added

- `Forgelabme\Ci4Updater\Libraries\SettingsInterface` and
  `Config\Updater::$settingsClass`, so apps with their own settings system
  (e.g. an `AppSettingModel` / `app_settings` table) can plug it in instead
  of the default JSON-file store — see "Custom settings storage" in the
  README.

### Fixed

- `UpdateController` no longer hardcodes `new UpdaterSettings()`; it
  resolves the configured `$settingsClass` instead. Previously, the README
  documented custom settings storage as supported, but there was no actual
  way to override it.

## [1.0.0] - 2026-07-29

### Added

- Initial release.
- `php spark updater:setup` publishes an editable `app/Config/Updater.php`,
  publishes `app/Views/admin/updates.php`, and wires the admin routes into
  `app/Config/Routes.php` automatically.
- `php spark update:manifest` generates a SHA-256 manifest and a release ZIP.
- Admin panel: check a remote update server, download/diff/apply releases,
  automatic backups, automatic DB migrations, cache clearing.
- Auto-discovered `service('updater')` and Spark commands, following
  CodeIgniter 4's Composer package conventions (as used by e.g.
  `codeigniter4/shield`): no manual wiring beyond `updater:setup`.
