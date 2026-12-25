# Bookmark Weave

[Download the latest release](https://github.com/ruzmo/bookmark-weave/releases/latest/download/bookmark-weave.zip)

Merge browser bookmark exports in one offline HTML file. No account, extension or installation required.

[![Bookmark Weave merges two HTML exports and keeps three unique links from four entries.](assets/preview-4k.png)](assets/preview-4k.png)

1. Download index.html and open it in a browser. Choose **Try an example** to see a merge without using personal data.
2. Export bookmarks as HTML from each browser. Select all the exports together. Selecting new files replaces the current batch.
3. Review omitted entries. The default keeps a URL in multiple folders but removes repeats within each folder. Choose global deduplication to keep only the first occurrence, or keep all copies.
4. Download the merged HTML. Test in a fresh browser profile before changing your main bookmarks. Keep your originals.

## What survives

Titles, HTTP(S) URLs and named folder paths from standard UTF-8 Netscape-style bookmark HTML. Identical folder paths combine. Matching uses trimmed URL strings, including queries and fragments. Links are written before subfolders. Empty folders, icons, dates, tags, descriptions, special toolbar flags and other protocols are omitted. This is not a full browser backup. Use only your own trusted exports. The output contains your browsing data, so keep it private.

## Development

For the optional smoke test, install playwright-core locally with npm install --no-save playwright-core, set BROWSER_PATH to a Chromium-based browser executable and run node test.cjs. The app itself has no dependencies.

Reports are welcome. Include browser version and a tiny synthetic example using example.org. Never attach a personal export.

MIT licensed.

