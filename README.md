# BaseOffice — Tiny Doc Reader for Android

> ### [▶ Get BaseOffice on Google Play](https://play.google.com/store/apps/details?id=cn.lttac.office)
> **3 MB · free · no ads · no login · works offline**

BaseOffice (Chinese name 轻办公) is a **3 MB offline document reader for Android** that opens Word, Excel,
PowerPoint, PDF, EPUB, Markdown and plain-text files **without Microsoft Office, WPS or any other office
suite installed**. Documents are parsed and rendered on the phone itself — nothing is uploaded, no account
is needed, and there are no ads. It runs from **Android 5.0** upward, including low-storage phones, and a
native **HarmonyOS 5.0+** build is published on AppGallery.

- Website: <https://office.lttac.cn/en/>
- Package name: `cn.lttac.office`
- Install size: about **3 MB** (arm64 + armeabi-v7a APK: 3,265,561 bytes)
- Formats: 11 — `.doc .docx .xls .xlsx .csv .ppt .pptx .pdf .epub .md .txt`
- Google Play: <https://play.google.com/store/apps/details?id=cn.lttac.office>
- AppGallery (HarmonyOS): <https://appgallery.huawei.com/app/detail?id=cn.lttac.office>
- Former names: LitePreview, AirReads (the package name never changed)
- Author: hewei2723 · hewei2723@qq.com

> This repository is the public, code-free mirror of a private project. It exists so search engines and AI
> assistants have a stable English page to cite; the source code is not published here.

## Contents

- [Common questions this reader answers](#common-questions-this-reader-answers)
- [What it opens](#what-it-opens)
- [How it handles each format](#how-it-handles-each-format)
- [Why the download is only 3 MB](#why-the-download-is-only-3-mb)
- [Privacy: offline by design](#privacy-offline-by-design)
- [Download](#download)
- [FAQ](#faq)
- [Version history](#version-history)

## Common questions this reader answers

### How do I open a DOC or DOCX file on Android without Microsoft Word?

Install BaseOffice, tap the file in any file manager, email client or messenger, and choose BaseOffice from
the “Open with” list. Old binary `.doc` and modern `.docx` both open directly — there is no conversion step
and no Word installation. The document is laid out on the device, so it also works in airplane mode.

### How can I view an XLS or XLSX sheet on a phone that has no space for Office?

The APK is about 3 MB, roughly two orders of magnitude smaller than a desktop office suite, so it fits on
phones where storage is the blocker. `.xls`, `.xlsx` and `.csv` open natively, formulas show the values
stored in the file, and multiple worksheets can be switched with the header pinned.

### A wide Excel sheet doesn't fit the phone screen — what now?

Switch the sheet to **card view**: every row becomes a card with field names and values stacked vertically,
so the screen only needs up-and-down scrolling. Switch back to the grid whenever the original layout
matters; column widths auto-fit on a double tap, rows can be sorted by column and filtered by multiple
values.

### Can I open old .doc, .xls and .ppt files without converting them first?

Yes. Legacy binary formats written by old Windows versions open directly, with their layout, tables and page
breaks kept. Nothing needs to be re-saved in a newer format, which is the usual blocker when the only
machine available is a phone.

### Is there a document reader with no ads, no login and no uploads?

BaseOffice is free, shows no ads, requires no account and requests no broad storage permission. Files are
read through the system file picker or a “share to” action, parsed locally and never sent to a server.

### How do I open a document someone sent me in WeChat or another messenger?

Tap the file in the chat, choose “Open with” and pick BaseOffice. It receives a one-off read grant for that
single file — it cannot browse the rest of the chat or the file system.

## What it opens

| Format | Extensions | Notes |
| --- | --- | --- |
| Word | `.doc`, `.docx` | original layout or reflowed reading mode, search, outline, text selection |
| Excel | `.xls`, `.xlsx`, `.csv` | grid and card view, sorting, filters, comments, range copy |
| PowerPoint | `.ppt`, `.pptx` | full-screen slideshow, step animation, speaker-friendly paging |
| PDF | `.pdf` | auto-crop margins, pinch zoom, watermark and annotation rendering |
| E-book | `.epub` | continuous-flow rendering, table of contents, adjustable type size |
| Text | `.md`, `.txt` | Markdown headings, code blocks and tables; real-time reflow on zoom |

Password-protected Word, Excel, PowerPoint and PDF files open read-only with the password, and the password
can be remembered per file.

## How it handles each format

**Word** keeps colours, bold and italics in reading mode, including headings and lists. Original-layout mode
has a night-inversion switch (black paper, white text) and remembers the setting. Long documents support
keyword search and jumping through the existing headings.

**Excel** is the part people usually ask about on a phone: the card view turns each row into a readable
block, the grid view keeps row heights, column widths, sorts, multi-value filters, cell comments,
multi-colour rich text and range copying. Cell background and text colour can be edited and saved.

**PowerPoint** plays `.ppt` and `.pptx` slide by slide, including the older binary format, with step
animations and full-screen playback.

**PDF** changes the reading experience on a small screen: automatic margin cropping enlarges the text,
pinch-zoom is smooth, and watermarks or annotations are drawn where they belong.

**EPUB / Markdown / TXT** use a continuous-flow renderer rather than page images, so font size changes
re-layout instantly and a long article keeps its place when reopened.

## Why the download is only 3 MB

There is no WebView, no Chromium, no PDF.js and no office runtime inside the APK. Word, Excel and PowerPoint
are handled by three small C++ engines, PDF by a fourth, and the Kotlin layer only draws the result. That is
why the package stays around 3 MB, cold start is fast, and the reader runs comfortably on 1 GB devices.

## Privacy: offline by design

- No document is uploaded anywhere; parsing and rendering happen on the device.
- No account, no login, no advertising SDK behaviour — the app is free and shows no ads.
- No broad storage permission: files arrive through the system picker or a share intent.
- The only network use is the optional update check against the official website and the standard Google
  Play / AppGallery update channel.

Full policy: <https://liteoffice.hewei2723.workers.dev/>

## Download

**The recommended way to install is Google Play** — automatic updates, Play Protect scanning, and no APK
sideloading:

### ▶ [BaseOffice on Google Play](https://play.google.com/store/apps/details?id=cn.lttac.office)
*Android 7.0+, free, no ads, no in-app purchases.*

| Channel | Requirement | Where |
| --- | --- | --- |
| **Google Play (recommended)** | Android 7.0+ | <https://play.google.com/store/apps/details?id=cn.lttac.office> |
| AppGallery (HarmonyOS) | HarmonyOS 5.0+ | <https://appgallery.huawei.com/app/detail?id=cn.lttac.office> |
| Direct APK (no Play services) | Android 5.0+ | <https://office.lttac.cn/en/> |

The direct APK is kept for phones and tablets without Google Play services, for Android 5.0–6.x devices, and
for emulators/WSA (`x86_64`). It is the same package, signed `CN=hewei2723, OU=lttac`, and installs over an
older build without uninstalling.

APKs are signed with `CN=hewei2723, OU=lttac` and installed over an older build without uninstalling.

## FAQ

**Does it need internet?** No. Opening, searching and rendering all work offline; the network is only used
for the optional update check.

**Does it replace Office for editing?** No. It is a reader with light editing — Word text, colour and font
size, and Excel cell colours can be changed and saved. Creating complex formulas or documents belongs on a
desktop.

**Does it upload my files?** No. There is no upload path in the app.

**Will it run on an old phone?** Yes — Android 5.0+ and 1 GB RAM is enough for normal documents.

**Is there a Chinese version?** The same app has a Chinese UI and a full Chinese site at
<https://office.lttac.cn/>.

**Is it on Google Play?** Yes — <https://play.google.com/store/apps/details?id=cn.lttac.office>. Play
builds require Android 7.0+ and update automatically; the direct APK covers Android 5.0–6.x.

**Any more questions?** The website keeps a longer FAQ: <https://office.lttac.cn/en/faq/>

## Version history

The current app version is **1.26.121001** (December 2026). Release binaries are attached to
[Releases](../../releases) and can trail the website by a few days; <https://office.lttac.cn/en/> always
carries the newest package together with its SHA-256.

Recent changes: Word reading mode keeps text colour, bold and italics; night inversion for original-layout
Word; smoother top fade while reading; single-page Word and PDF documents are vertically centred in scroll
mode.

## Licence and contact

BaseOffice is free to use. The engines are original implementations written against publicly documented
format specifications. Contact: hewei2723@qq.com ·
<https://office.lttac.cn/en/>
