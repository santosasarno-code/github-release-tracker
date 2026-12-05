# Changelog

## [1.7.0] - 2026-12-05
- **The GitHub token is no longer stored in `projects.json`.** It now lives in `github-token.dat` next to it, encrypted for your Windows user (DPAPI, through `ctypes`; on Linux / macOS it is a plain file only you can read, mode 600, because there is no system encryption to use). A token found in an older `projects.json` is moved automatically: the file is written, read back and checked first, and only then removed from `projects.json`; if that fails the token stays where it was and the app tells you. Export, Import and Drive backups never contain the token. If the token file cannot be read (another Windows user or PC), the app says so and you enter the token again in Settings. Older versions do not read `github-token.dat`, so enter the token again there if you keep using them. The Rust edition (2.5.0) uses the same file format.
- **Google Drive backup**, the same as in the Rust edition: Settings > *Drive backup...*. Sign in with your Google account in the browser, *Back up now* uploads a dated copy of your project list to the folder "GitHub Release Tracker" in your own Drive (the last 10 are kept), *Restore...* lets you pick one and then asks Merge / Replace like Import. Only the `drive.file` scope (the app sees just the files it created); the sign-in is stored encrypted in `google-drive.dat`. Needs a one-time setup: your own Google Cloud OAuth client saved as `google-oauth.json` next to `projects.json` (steps in the README of the Rust edition, link in the README). The window shows the time of the last backup from this PC, has an *Open Drive folder* button, and *Disconnect* tells Google to revoke the access first. Backups made by either edition can be restored by the other and the files (`google-oauth.json`, `google-drive.dat`) can be shared when both live in one folder.
- **Copy version.** Right-click > *Copy version* or **Ctrl+C**: copies exactly the *Current release* text (for example `v1.2.3`, `v1.2.3 (pre-release)` or `v1.2.3 (tag)`) of the selected projects, one line each. Projects without a release are skipped and the status bar says so.
- **Tag pushed before the Release is published.** Some projects push a tag first and publish the Release (notes and files) hours later; the release page is empty until then. Such an entry now shows `(tag)` in *Current release* and `(release not published yet)` after the status, and is looked at again on the next checks until the Release exists. It costs one extra API call, only when a new entry appears or a pending one is rechecked.
- **Clearer network errors.** A certificate problem (`CERTIFICATE_VERIFY_FAILED`) now explains the usual causes (antivirus HTTPS scanning, VPN / proxy, wrong date or time, missing Windows root certificate) instead of the raw error; timeouts and no internet also get plain sentences. README: new troubleshooting entry. Certificate checks are never turned off.
- Not tested on real Windows when this was written: DPAPI through `ctypes` (including reading a token file written by the Rust edition), the real Google sign-in from Python, and the new windows on screen. The logic is covered by tests that use the same literal test vectors as the Rust edition, a fake Drive server and a real local listener, and the window was exercised on a virtual display.

## [1.6.0]
- **Favorites.** Right-click > *Add to favorites* / *Remove from favorites*. Favorites show a ★ before the name (display only: renaming, sorting and search use the plain name). New *Show:* item **★ Favorites** (after *All projects*); the search box still narrows it. Saved as `"favorite": true` in `projects.json`, only for starred projects.
- **Check selected** in the right-click menu re-checks only the selected projects.
- **Deleted or private repositories** now show a red *Not found (deleted or private)* error instead of "No releases published". The last known release is kept, the row appears under *Show:* Errors, and it recovers by itself when the repository is back.
- **Server errors** (HTTP 5xx, including Cloudflare 52x) show *Server down (HTTP 521). Try later.* for GitHub and other hosts.
- **Rate limit:** the run stops once, no single project is marked as an error, and the status bar says how many projects were not checked and when the limit resets. Unchecked projects keep their previous state.
- **The window remembers its size, position (also which monitor) and maximized state.** Size is stored independent of display scale; if the saved monitor is gone, the window opens on the main one; the minimum size still applies. Reset: delete the `"window"` entry under `"settings"` in `projects.json`. Older versions drop that entry when they save.
- Older versions ignore and drop the `favorite` flag when they save `projects.json`.
- Not tested on real Windows when this was written: monitor changes and maximize/restore, the ★ in the list, the Show menu separator. The logic (window placement rules, favorites, not-found and rate-limit handling) is covered by unit tests.

## [1.5.0]
- New **Source** column after Repository: GitHub, GitLab, Codeberg, or the address of your own server. Click the header to sort (GitHub, GitLab, Codeberg, then other servers A-Z; names A-Z inside each group). The search box matches the source too (type `gitlab`).
- The **Repository** column now shows `owner/repo` only; the host moved to Source. It sorts by what it shows. The **Project** column is unchanged.
- **Ctrl+A** in the list selects every listed project (a filter limits it).
- New "Keyboard and mouse" section in the README (English and Bahasa Indonesia).
- Brought in line with the Rust edition 2.3.0 (<https://github.com/santosasarno-code/github-release-tracker-rs>). Your `projects.json` is unchanged; nothing new is saved.

## [1.4.0]
- **Search and filter.** A *Filter* row sits above the list: type to show only projects whose name or repository contains every word you typed (any case), and/or choose *Show:* All projects, Updates available, Errors, Up to date or No releases. Ctrl+F jumps to the box, Esc (or *Clear*) resets it, and it shows "n of m". Only the view changes; nothing is removed or saved differently. Adding a project clears the filter so the new row is visible.
- The project limit is now 2000 (was 500). Before, extra entries in `projects.json` were dropped when the file was read; adding past the limit now says the list is full.
- Brought in line with the Rust edition 2.2.0 (<https://github.com/santosasarno-code/github-release-tracker-rs>).
- Not done yet: user-defined tags, and keeping several entries for the same repository (duplicates are still merged into one).

## [1.3.0]
- Track projects on other hosts: **GitLab** (gitlab.com or your own server, with groups and subgroups), **Codeberg**, **Gitea**, **Forgejo** and self-hosted servers of those. Paste the project URL like a GitHub one; `owner/repo` still means GitHub.
- Public repositories only, no token, and only official releases: a project with just tags (or no release yet) is refused when you add it. The optional GitHub token is sent to `github.com` only.
- Projects from other hosts show the host in the Repository column. Their release links only open on the project's own host. Older versions skip these projects when reading `projects.json` and lose them when saving, so update every copy you share the file with. GitHub-only files are unchanged.
- Security: names such as `..` are no longer accepted in an owner or repository name.
- Brought in line with the Rust edition 2.1.0 (<https://github.com/santosasarno-code/github-release-tracker-rs>).

## [1.2.1]
- Fix: at a high Windows display scale (for example 225%) the list rows were too short for the text, so the text was cut off, and the window and columns opened too small. Row height, column widths, window size and the sort arrow now follow the display scale. At 100% nothing changes.

## [1.2.0]
- Double-click a project **name** to rename it (same as the pencil). Double-clicking any other column still opens the release page.
- "Mark as seen" now has a checkbox icon.
- The dark / light button moved to the bottom right (icon only). The status bar says "Dark mode." or "Light mode." when you switch.
- Resizing the window does less work: the row lines are no longer re-placed when only the width changes, and the separator lines are redrawn once after a burst of resize events. (Not benchmarked on Windows; please report if the list still feels slow.)
- Brought in line with the Rust edition 2.0.0 (<https://github.com/santosasarno-code/github-release-tracker-rs>); both read and write the same `projects.json`.

## [1.1.1]
- Thin separator lines between columns, in the same colour as the row lines.
- Column headers are left-aligned and bold.
- The horizontal scrollbar only appears when the columns do not fit; the vertical one stays visible.
- Fix: making a column narrower no longer leaves an empty strip on the right; the last column takes the freed space.

## [1.1.0]
- Release-tag app icon (window, taskbar and the `.exe` file).
- Version number in the window title, and an About box (Settings > About) with a Copy version button.
- Small icons next to the toolbar buttons; the theme button is now a moon / sun icon with a tooltip.
- Thin separator lines between rows.
- Rename a project: hover a row and click the pencil, press F2, or right-click > Rename. Reset name restores the GitHub name. Custom names are saved and exported.
- Fix: when the window is stretched sideways, all columns now grow in proportion (before, only Status grew). Shrinking works the same way, and a column you drag keeps your width until the window is resized.
- Fix: a project with an empty About box on GitHub no longer shows another project's description; it shows "No description, website, or topics provided."
- Fix: status messages such as "Renamed to ..." or "Marked 1 project(s) as seen." are no longer replaced right away by the project description.
- `build.bat` now checks Python and tkinter, reads the version, adds the icon and writes ready-to-paste release notes with the SHA-256.
- The GitHub Actions workflow (manual run) now also writes the release notes, with the SHA-256 and a link to the public build log. It never touches a Release by itself.

## [1.0.1]
- Right-click menus in text boxes (Cut / Copy / Paste / Select all) and on the status bar (Copy).

## [1.0.0]
- First release: add GitHub projects, check for new releases (feed first, API as fallback), sortable list, import / export, light and dark theme, portable `.exe`.
