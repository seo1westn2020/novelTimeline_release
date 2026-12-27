# Frequently Asked Questions (FAQ)

> 📘 This document answers common questions about using novel-timeline. It is updated independently of the app.

If you're new to novel-timeline or hit something puzzling, check this page first. The more often a question is asked, the more likely it ends up here.

---

## Free to use

### Q. Is it really free? Is there a trial period?

Yes — **novel-timeline is completely free starting with v1.0.1**. There is no trial period, no subscription, and no license key. Every feature and every future update is free, with no time limit.

### Q. I'm on v1.0.0 and the app switched to Read-only mode. (trial expired / "system clock anomaly detected")

Your v1.0.0 install entered Read-only mode because the trial expired or the clock check fired. **Install the latest version** from the [Latest Release](https://github.com/seo1westn2020/novelTimeline_release/releases/latest) page and editing is available again right away. The latest version has no trial period, no Read-only mode, and no clock check.

Your data was **never damaged** while in Read-only mode — pick up right where you left off after updating.

### Q. Can I redistribute it on another site or community?

Yes, as long as you follow these conditions:

- Upload the files from the [official releases](https://github.com/seo1westn2020/novelTimeline_release/releases) **exactly as they are, unmodified**. Bundling other software (especially malware) also counts as modification and is prohibited.
- **Don't sell or rent the software itself.** Ad-supported download sites or membership-based community archives are fine, as long as no price is put on the software itself.
- Keep the copyright notices and the EULA intact, and don't present your copy as an official distribution channel or as endorsed by the developer.
- Linking to the official release page as the source is appreciated.

> ⚠️ The **official release page above is the only official source.** The developer cannot be responsible for problems (tampering, malware, etc.) caused by files obtained elsewhere, so please download from the official release page whenever possible.

See Sections 4 and 5 of the [EULA](./LICENSE.en) for the full conditions.

### Q. How can I support development?

You can chip in via Ko-fi or PayPal in the [Supporters section of the README](./README.en.md#supporters). Translation fixes, feature ideas, and bug reports help a lot too.

---

## Troubleshooting

### Q. External links (support / help) don't open in my browser.

**v1.0.0 (the official release)** opens external links correctly. If yours doesn't, you're probably on beta 0.0.13 or earlier — please update to v1.0.0 from the [Latest Release](https://github.com/seo1westn2020/novelTimeline_release/releases/latest) page. Earlier beta builds had a Windows WebView2 security issue that blocked external browser launches.

### Q. How do I know auto-save is working?

novel-timeline preserves every change automatically. If your project folder lives in a cloud-synced location (**OneDrive / Dropbox / iCloud**), the auto-save cadence is automatically tuned to reduce cloud sync traffic (5s → 10s idle, 60s force). Backup copies are rotated alongside every save, so **there's no risk of data loss**.

### Q. My project's .ntz file is gone!

novel-timeline keeps automatic backup copies inside your project folder:

- `*.bak.now.ntz` — most recent auto-save
- `*.bak.snapshot.ntz` — stable snapshot

Open one of these via **NTZ Import** in the app to restore the project to that point. If even those backups are missing, also check the OS **Recycle Bin / Trash** and the **cloud trash** (OneDrive and Dropbox keep deleted files for 30 days).

---

## Features

### Q. What do I need to use the AI features?

novel-timeline's AI features are **BYOK (Bring Your Own Key)**. You issue an API key from the provider of your choice, register it in the app, and your provider bills you directly based on usage.

Supported providers:

- **OpenAI** — GPT-4 family
- **Anthropic** — Claude family
- **Google** — Gemini family
- **Ollama** — **local execution, no API key needed, $0 cost** (speed depends on your hardware)

If you'd rather not pay anything, Ollama runs locally for free. A detailed screenshot setup guide is planned for a future update.

### Q. Can I access my data from other AI tools (ChatGPT, Gemini, etc.)?

Yes. All data is stored as **standard JSON**, and an **MCP server** lets Claude / Gemini / ChatGPT and other AI platforms connect directly. Open access is a core design principle — novel-timeline is deliberately not locked to any single AI vendor. A dedicated integration guide is planned.

### Q. Does it support all four languages (Korean / English / Japanese / Chinese)?

Yes. Switch any time via **Settings → Language**. UI labels and AI outputs (conflict-check results, draft text, etc.) both follow the language you pick.

---

## Contact

> Still stuck? Email **askNovelTimeline@gmail.com** or open a [GitHub Issue](https://github.com/seo1westn2020/novelTimeline_release/issues). We triage once a day, and new questions get folded into this FAQ.

---

**Last updated**: 2026-12-18
