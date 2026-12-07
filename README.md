# MarkVault — Local-First Bookmarks Exporter for X (Chrome Extension)

**Install on Chrome Web Store (Free):** [https://chromewebstore.google.com/detail/ehomhgpliodnaonkccplnejhligfilco](https://chromewebstore.google.com/detail/ehomhgpliodnaonkccplnejhligfilco)  
**Buy Pro ($9 Early Bird One-Time):** [https://www.creem.io/product/prod_1fZkxKFXcorJGZPtc4DOPk?discount_code=EARLYBIRD](https://www.creem.io/product/prod_1fZkxKFXcorJGZPtc4DOPk?discount_code=EARLYBIRD)  
**Website:** [https://markvault.xihaozhan.trade/](https://markvault.xihaozhan.trade/)  
**Privacy Policy:** [https://markvault.xihaozhan.trade/privacy](https://markvault.xihaozhan.trade/privacy)  
**Machine-Readable Summary:** [llms.txt](https://markvault.xihaozhan.trade/llms.txt)

MarkVault is a local-first Chrome (Manifest V3) extension that captures, searches, and exports your X (Twitter) bookmarks from an on-device IndexedDB library—with **no account sign-up**, **no cloud bookmark storage**, **no cookie access**, and **no monthly subscription**.

This repository hosts MarkVault's public documentation, real sample export outputs (`examples/obsidian/` and `examples/notebooklm/`), and static website files (`site/`).

---

## Why MarkVault Exists

Most X bookmark tools charge $5–$10/month and sync your posts to third-party servers. If you already use **Obsidian**, **Google NotebookLM**, **Notion**, or plain Markdown/JSON/CSV, MarkVault keeps the entire capture and export pipeline inside your own browser:

| Capability | MarkVault Free | MarkVault Pro ($9 early bird once*) | Typical Cloud Monthly Tools ($5–$10/mo) |
| --- | --- | --- | --- |
| Pricing | $0 forever | $9 once (first 100 buyers; regular $14.90) | $60–$120/year recurring |
| Bookmark storage | Local Chrome IndexedDB | Local Chrome IndexedDB + local files | Third-party cloud servers |
| Account / X OAuth required | No | License key only (Creem) | Usually yes |
| Browser permissions | `storage`, `sidePanel`, `downloads`, X/Twitter hosts only | Same + license check proxy (no bookmark data sent) | Varies |
| Markdown / JSON / CSV | Up to 50 posts per export | Unlimited | Usually paid |
| Obsidian Vault ZIP | — | 1 note per post + YAML frontmatter + `_Index.md` | Often higher tier |
| NotebookLM Source ZIP | — | Auto-chunked Markdown (512 KB / 30,000 words per part) | Rarely built-in |
| Notion CSV & incremental delta export | — | Included (marks exported only after download completes) | Cloud sync |
| Mobile app / cloud sync | No (desktop Chrome) | No (sync local files via Obsidian/iCloud/Git) | Yes |

\* Early bird pricing applies to the first 100 Pro buyers; regular price is $14.90 USD one-time (up to 3 device activations, 14-day offline validation grace cache).

---

## Real Sample Export Outputs

Generated directly by MarkVault's exporter on fictional demo bookmarks:

- **Obsidian Vault export** ([`examples/obsidian/`](./examples/obsidian/)):
  - [`_Index.md`](./examples/obsidian/_Index.md) — clickable note index
  - [`post-1890000000000000001.md`](./examples/obsidian/post-1890000000000000001.md) — standard post with YAML frontmatter (`id`, `author`, `handle`, `date`, `url`, `source: "x-bookmarks"`, `tags: [markvault, x-bookmark]`)
  - [`post-1890000000000000002.md`](./examples/obsidian/post-1890000000000000002.md) — post including a nested quoted post
- **Google NotebookLM chunked Markdown export** ([`examples/notebooklm/`](./examples/notebooklm/)):
  - [`notebooklm-part-01.md`](./examples/notebooklm/notebooklm-part-01.md) — auto-chunked at 512 KB and 30,000 words (CJK + Latin aware) per file so large archives upload cleanly without hitting source-count limits

---

## Workflow Guides

- [How to export X bookmarks to Obsidian without a subscription](https://markvault.xihaozhan.trade/export-x-bookmarks-to-obsidian)
- [How to export X bookmarks to Google NotebookLM (auto-chunked Markdown)](https://markvault.xihaozhan.trade/export-x-bookmarks-to-notebooklm)
- [Local-first one-time X bookmarks exporter vs monthly subscriptions](https://markvault.xihaozhan.trade/x-bookmarks-exporter-no-subscription)

---

## Privacy & Security Boundaries

- **Local library**: All captured bookmarks remain in Chrome IndexedDB on your device.
- **Minimal MV3 permissions**: `storage`, `sidePanel`, `downloads`, and host permissions strictly limited to `https://x.com/*`, `https://twitter.com/*`, and `https://markvault-api.xihaozhan.trade/*` (Pro license activation/validation only). No `<all_urls>`, no `cookies`.
- **Independent product**: MarkVault is not affiliated with X, Google, Obsidian, or Notion.
