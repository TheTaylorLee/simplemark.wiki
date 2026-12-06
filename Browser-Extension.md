# Browser Extension

The unpacked extension syncs bookmarks between a Simplemark instance and Chromium-based browsers such as Chrome and Edge.

## Install

1. Download or clone the Simplemark repository.
2. Open `chrome://extensions` in Chrome or `edge://extensions` in Edge.
3. Enable **Developer mode**, choose **Load unpacked**, and select the repository's `browser-extension` folder.
4. Optionally pin Simplemark to the browser toolbar.

## Use

- **Sync import → Merge** adds browser bookmarks to Simplemark without replacing existing entries.
- **Sync import → Replace** replaces all Simplemark bookmarks and folders with the browser tree.
- **Back up browser bookmarks** downloads a Netscape HTML file from the browser.
- **Back up Simplemark bookmarks** downloads a Netscape HTML file from the server.

The extension asks for permission to access the selected site when you sync. It checks that the site remains on the selected origin and stops without sending bookmarks if the tab or a request redirects elsewhere. If the instance requires login, it opens a tab for sign-in; sign in there, then retry. Keep the Simplemark server up to date if a sync mode is not recognized.

The extension does not continuously synchronize changes; run an import when you want to update Simplemark.
