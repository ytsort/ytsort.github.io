# YTSort: Sort any YouTube playlist by duration

Last updated: 2026-12-19
Canonical URL: https://ytsort.lunarwerx.com/
Source code: https://github.com/LunarWerxs/YTSort
Organization: https://lunarwerx.com/
License: GPL-2.0 (free and open source)

> Sort any YouTube playlist you own by video length, shortest or longest first, in seconds. Free bookmarklet, userscript, or Chrome extension with no account required.

YTSort reorders a playlist you own (including Watch Later) through YouTube's own reorder API rather than dragging videos one by one, then re-reads the playlist from YouTube's servers to confirm the final order. It runs entirely against your existing YouTube login in your browser and installs three ways: a drag-and-drop bookmarklet, a Tampermonkey/Violentmonkey userscript, or a zero-permission Chrome/Edge extension. Opening `https://ytsort.lunarwerx.com/?url=<playlist>` jumps straight to that playlist on YouTube and sorts it on load.

> "Fake drag scripts break on long playlists. YTSort v5 calls YouTube's own reorder API directly, then re-reads the playlist from YouTube's servers to confirm the final order."
> - LunarWerx engineering note

## Key facts

- Free and open source under GPL-2.0; no account, subscription, or paid tier
- Sorts shortest-first or longest-first with an alphabetical tiebreaker for equal-length videos
- Reads the whole playlist before sorting, offers a dry-run preview, duration filters, stats, and CSV export
- Includes a verified drag-and-drop fallback if the fast reorder path is ever unavailable
- Automatically matches YouTube light and dark themes
- Not affiliated with YouTube or Google

## How YTSort compares

| Tool | Sorts by duration | Uses YouTube reorder API | Verifies final order | Handles 300+ videos | Account required |
| --- | --- | --- | --- | --- | --- |
| YTSort | Yes (shortest or longest) | Yes (with drag fallback) | Yes, re-reads from server | Yes, in seconds | No |
| YouTube built-in sort | No | Manual only | N/A | Manual dragging only | Existing YouTube login |
| Other drag scripts | Varies | No (simulated mouse drags) | Rarely | Prone to break on scroll | No |
| Dragging by hand | Manual | Manual | Visual only | 300+ individual drags | Existing YouTube login |

## Links

- Home: https://ytsort.lunarwerx.com/
- Contact: https://ytsort.lunarwerx.com/contact.html
- Pricing: https://ytsort.lunarwerx.com/pricing.md
- Full agent brief: https://ytsort.lunarwerx.com/llms-full.txt
- llms.txt: https://ytsort.lunarwerx.com/llms.txt
- Source code: https://github.com/LunarWerxs/YTSort
- Chrome extension: https://chromewebstore.google.com/detail/sort-youtube-playlist-by/aibpphcngilopehffbmfjmiakmhfpgec
- Userscript (Greasy Fork): https://greasyfork.org/en/scripts/552228
- LunarWerx on GitHub: https://github.com/LunarWerxs
- LunarWerx studio: https://lunarwerx.com/
