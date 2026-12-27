<p align="center">
  <img src="./assets/logo.png" alt="novel-timeline" width="160" />
</p>

# novel-timeline

> 🌐 **Language**: [한국어](./README.md) · English (this file)

A **timeline-based story management tool** for novelists.
Organize complex characters, events, foreshadowings, and relationships
at a glance — with a built-in writing editor and AI integration for
long-form manuscript work.

> This repository is the official **release distribution channel** for novel-timeline.
> The source code is maintained in a separate private repository.

---

## Download

The latest build is available on the **[Latest Release](https://github.com/seo1westn2020/novelTimeline_release/releases/latest)** page. For the full release history, see the [Releases](https://github.com/seo1westn2020/novelTimeline_release/releases) page.

| OS | File | Notes |
|---|---|---|
| **Windows 10 / 11** | [novel-timeline_1.0.1_x64-setup.exe](https://github.com/seo1westn2020/novelTimeline_release/releases/download/v1.0.1/novel-timeline_1.0.1_x64-setup.exe) | NSIS installer |
| **macOS 12+ (Apple Silicon)** | [novel-timeline_1.0.0_aarch64.dmg](https://github.com/seo1westn2020/novelTimeline_release/releases/download/v1.0.0/novel-timeline_1.0.0_aarch64.dmg) | Disk image (Apple Silicon only) · v1.0.1 coming soon |

> 📋 What's new in v1.0.1: [RELEASE_NOTES_v1.0.1.en.md](./RELEASE_NOTES_v1.0.1.en.md) · Previous: [v1.0.0](./RELEASE_NOTES_v1.0.0.en.md)

> 📘 Frequently Asked Questions (FAQ): [FAQ.en.md](./FAQ.en.md)

### 📦 Sample projects (NTZ)

The app starts with an empty project on first launch. We provide a short fantasy-story sample in 4 languages to demonstrate the features — open it via the hamburger menu ≡ → **Import NTZ**. Each sample includes 3 characters, 6 events, foreshadowings, relationship graph, written chapters, footnotes, and reference photos.

| Language | Download |
|---|---|
| 🇰🇷 한국어 | [sample-ko.ntz](https://github.com/seo1westn2020/novelTimeline_release/releases/download/v1.0.0/sample-ko.ntz) |
| 🇺🇸 English | [sample-en.ntz](https://github.com/seo1westn2020/novelTimeline_release/releases/download/v1.0.0/sample-en.ntz) |
| 🇯🇵 日本語 | [sample-ja.ntz](https://github.com/seo1westn2020/novelTimeline_release/releases/download/v1.0.0/sample-ja.ntz) |
| 🇨🇳 中文 | [sample-zh.ntz](https://github.com/seo1westn2020/novelTimeline_release/releases/download/v1.0.0/sample-zh.ntz) |

> These builds are **not yet code-signed.** Your OS may flag the app as "from an unidentified developer," but the app runs fine.

### If Windows blocks the installer

When the `Windows Defender SmartScreen` warning appears:

1. Click the small **"More info"** link to reveal the **Run** button.
2. Click **"Run"** to proceed with the installation.

### If macOS blocks the app

When you see `"App is damaged and can't be opened"` or `"unidentified developer"` on first launch:

1. In the Applications folder, **right-click the novel-timeline icon** and choose **"Open"**.
   *(If your mouse doesn't support right-click — e.g. Apple Magic Mouse — hold **`Control`** while clicking instead.)*
2. If the security dialog appears again, click **"Open"** once more.
3. After approving once, normal double-click works.

> On macOS Sequoia (15) or later, if right-click is also blocked, go to **System Settings → Privacy & Security** and click **"Open Anyway"** at the bottom.

> If none of the above works, open Terminal and remove the quarantine attribute:
> ```bash
> xattr -d com.apple.quarantine "/Applications/novel-timeline.app"
> ```

---

## Features

- **Timeline** — Organize events on a time axis, group concurrent events, drag to reorder
- **Relationship Graph** — Visualize character relationships, per-page character selection, filter by alive status / category
- **Character Management** — Personality, speech style, faction membership, status timeline
- **Faction Management** — Track each character's faction join/leave timeline, detect dual membership
- **Foreshadowing Tracking** — Link setups and payoffs (planted and paid-off events)
- **Writing Editor** — A4 paginated layout, footnote system, preview/print
- **AI conflict checking / draft generation (BYOK)** — OpenAI / Anthropic / Google / Ollama with your own key
- **Auto-save** — every change is preserved automatically; no data loss on exit
- **New version alert badge** — auto badge in header when a new release lands (checked once a day)
- **Collections** — Store reference images, text, and links
- **Export** — TXT (per chapter / full), JSON (full / selected / per relationship-graph page)
- **i18n** — Korean / English / Japanese / Chinese
- **Themes** — Dark / Light

---

## Free to use

novel-timeline is **completely free starting with v1.0.1**.

- There is **no trial period, no subscription, and no license key.** Install it and every feature is yours, with no time limit.
- New version updates are **free for everyone**.
- There is no read-only lock. **If your v1.0.0 install switched to Read-only mode after the trial**, install the latest version and editing is available again right away (your data stays exactly as it was).

> You may redistribute official releases **unmodified** (selling or renting the software itself is not allowed). The [release page](https://github.com/seo1westn2020/novelTimeline_release/releases) is the only official source; we are not responsible for problems caused by files obtained elsewhere. See the [FAQ](./FAQ.en.md) and Section 4 of the [EULA](./LICENSE.en) for details.

---

## Bug reports / feedback

- Email: **askNovelTimeline@gmail.com**
- When reporting a bug, please include:
  - OS and version (Windows 11 / macOS 14, etc.)
  - novel-timeline version
  - Steps to reproduce
  - Screenshots

---

## Supporters

novel-timeline is a solo indie project. Heartfelt thanks to **everyone helping shape the tool — through monetary support, translation fixes, feature suggestions, bug reports, and ideas**.

> _No supporters yet. Be the first!_

### ☕ Monetary support

| | |
|---|---|
| ☕ **Ko-fi** | [ko-fi.com/novelTimeline](https://ko-fi.com/novelTimeline) |
| 💳 **PayPal** | [paypal.me/novelTimeline](https://paypal.me/novelTimeline) |

If novel-timeline helps you, a coffee goes a long way. The project keeps going on support and encouragement.

### 🌍 Translation, feature ideas, bug reports

Non-monetary contributions are equally welcome. Reach out via email **askNovelTimeline@gmail.com** or GitHub Issues. Accepted contributions are listed below (with consent).

### Format

| Name | Date | Contribution | Message |
|---|---|---|---|
| _First slot_ | — | — | — |

---

## License

The Software is distributed under an **End User License Agreement (EULA)**.
Please review the [LICENSE.en](./LICENSE.en) file before installation.
For the Korean reference translation, see [LICENSE](./LICENSE); in any
conflict, the **English version prevails**.

Copyright © 2026 Seo Il-seon (novel-timeline). All rights reserved.

**Korean Copyright Registration (Korea Copyright Commission, CROS)**
- Work Title: novel-timeline (소설타임라인)
- Registration No.: C-2026-022388
- Registration Date: May 2026

---

## Legal Documents

Terms of Service and Privacy Policy that apply when you use
novel-timeline. English texts are legally binding;
Korean versions are reference translations.

| Document | 한국어 | English |
|---|---|---|
| Terms of Service | [legal/terms.md](./legal/terms.md) | [legal/terms.en.md](./legal/terms.en.md) |
| Privacy Policy | [legal/privacy.md](./legal/privacy.md) | [legal/privacy.en.md](./legal/privacy.en.md) |
| Index | [legal/README.md](./legal/README.md) | — |
