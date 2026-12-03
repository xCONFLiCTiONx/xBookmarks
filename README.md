# xBookmarks

**xBookmarks is a Chrome extension that replaces your cluttered New Tab page and bookmark bar with a fast, distraction-free bookmark dashboard, modal folder browser, and slide-out session history drawer.**

Instead of digging through nested browser menus or staring at a crowded New Tab screen, xBookmarks puts your pinned favorites, recently viewed links, full bookmark tree, and recently closed tabs/windows one click away in a clean, theme-aware interface.

---

## Why xBookmarks?

- **Default browser bookmark bars run out of space** — overflowing into awkward cascading dropdowns that are slow to navigate.
- **Standard New Tab pages waste prime screen space** — filling your screen with feeds, promos, or tiny top-site tiles instead of the links you actually organize.
- **Finding recently closed tabs takes extra menus** — jumping between history tabs and bookmark managers breaks your flow.
- **xBookmarks brings your whole workspace together** — pinned bookmarks, recently viewed items, modal folder browsing, and a slide-out Session History panel right on every New Tab.

---

## Key Features

- **Custom New Tab Dashboard** — Replaces Chrome's New Tab with a clean 6-column grid displaying **Pinned Bookmarks**, **Recently Viewed**, and **All Bookmarks**.
- **Modal Folder Explorer with Breadcrumbs** — Click any folder to browse nested subfolders inside a fast modal overlay with clickable breadcrumbs — never losing your place.
- **Drag-and-Drop & Pin Controls** — Reorder items with drag-and-drop and right-click bookmarks to **Pin to Top** or **Rename Pinned Item**.
- **Slide-Out Session History Panel** — Pull open the left-edge Session History drawer to view and restore recently closed tabs and full browser windows in one click.
- **Toolbar Popup & Custom Root Folder** — Browse bookmarks directly from the toolbar popup, choose which folder acts as your popup root, and toggle automatic alphabetical sorting in Settings.
- **Adaptive Dark, Light & System Themes** — Follows your OS appearance automatically or locks to Dark or Light mode across the New Tab page, popup, and settings.

---

## How It Works

1. **Open Any New Tab** — xBookmarks loads instantly with your pinned bookmarks, recently viewed links, and full bookmark collection.
2. **Explore Folders Without Clutter** — Click any bookmark folder to open its contents in a centered modal with breadcrumb navigation.
3. **Pin, Rename & Sort** — Right-click items to pin or rename them on your dashboard, drag to arrange, or enable automatic alphabetical sorting in Settings.
4. **Restore Closed Sessions Anytime** — Click the left-edge **Session History** handle to jump back into recently closed tabs or entire windows.

---

## Privacy & Security

- **100% Local Browser Data** — Reads your bookmarks, history, and sessions directly from Chrome's local APIs with zero external servers.
- **Private Favicon Rendering** — Uses Chrome's built-in `favicon` API so site icons load locally without pinging third-party icon services.
- **Zero Telemetry or Tracking** — No analytics, no ads, and no cloud accounts required.
- **Open Source** — Licensed under GPL-3.0 for full auditability.

---

## How It Compares

| Capability | Default Chrome New Tab & Bookmarks | xBookmarks |
|---|---|---|
| **Folder Navigation** | Narrow cascading dropdown menus | Full 6-column grid + breadcrumb modal folders |
| **Pinned & Recent Access** | Limited top-site shortcuts | Dedicated Pinned Bookmarks + Recently Viewed + custom rename |
| **Closed Tab Recovery** | Buried inside History menu | Built-in slide-out Session History drawer on every New Tab |
| **Privacy & Speed** | Tied to cloud feeds & promos | 100% local, zero telemetry, instant load |

---

## Installation

1. Download or clone this repository.
2. Open Chrome (or Edge) and navigate to `chrome://extensions/`.
3. Enable **Developer mode**.
4. Click **Load unpacked** and select the root folder of this project.

## Usage

- **New Tab Dashboard**: Open a new tab to access Pinned Bookmarks, Recently Viewed, All Bookmarks, and the left-edge Session History drawer.
- **Toolbar Popup**: Click the **xBookmarks** toolbar icon to browse your chosen root folder from any page.
- **Settings**: Open the navigation menu → **Settings** (or right-click the toolbar icon → **Options**) to pick your Popup Root Folder, Theme (`System`, `Light`, `Dark`), and **Sort Alphabetically on load**.

## Build

Package a release zip with:

```powershell
.\.build.ps1
```

## License

Licensed under the **GNU General Public License v3.0**. See [LICENSE](LICENSE) for details.
