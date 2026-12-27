# novel-timeline v1.0.1 — Completely Free · Prologue/Epilogue Chapters

**Release date**: 2026-12-27

Starting with this version, **novel-timeline is completely free**. This release also adds prologue and epilogue chapters, improves AI Draft and the relationship graph, and fixes several bugs, including one that could lose chapter text.

---

## Now completely free

- **No more trial period, subscription, or license key.** Install it and use every feature with no time limit.
- **No more Read-only mode.** If your v1.0.0 install went read-only because the trial expired or the clock check fired, installing v1.0.1 lets you edit again right away. Your data is untouched.
- **Updates are free for everyone.**
- The License menu has been removed from Settings. The developer support link remains.
- You may redistribute official releases **unmodified**. Selling or renting the software itself is not allowed, and we are not responsible for problems caused by files obtained outside the official source (this release page) ([EULA](./LICENSE.en) Section 4).

---

## What's new

### Prologue and epilogue chapters

- Use the checkboxes next to the publish option on an event card to mark its chapter as a **prologue** or **epilogue**.
- These chapters take no chapter number. Prologues go first and epilogues go last.
- Uncheck the box and the chapter returns to its original place.

### AI result history

- Results from consistency checks and AI drafts are kept on your PC, so you can look at them again.
- Repeating a request with the same content shows the saved result, with no extra API cost. You can still call the AI again for a fresh result.
- History is not included in NTZ files.

---

## What's improved

### Bigger AI Draft modal

- Before: the modal was small, so longer summaries were cut down to two or three visible lines.
- Now: **modal width is 2x wider**, and the **textarea height is 60% of the screen** (about 4x taller).
- You can review a 1,000+ character event summary or character description while drafting.

### Higher-fidelity AI drafts

After comparing several local and frontier models, we identified hallucination patterns that appeared regardless of model. v1.0.1 blocks them at the system-prompt level.

**Source fidelity (4 rules)** — to keep the AI from inventing things
- No new events, characters, or dialogue outside the synopsis, character list, and foreshadowings
- No characters who aren't on the cast list (no absent or merely-mentioned characters showing up)
- Preserve names of address and relationships exactly as written (e.g. don't change "stepfather" to "uncle")
- Preserve chronological order and causality

**Voice (2 rules)** — to keep the writer's style
- Apply the assigned persona accurately
- Use natural Korean prose, avoid translation-tinged phrasing

**Output format (1 rule)** — to produce ready-to-paste body text
- Prose only, no markdown headers, no clichéd ending lines

With the same model and the same input, v1.0.1 noticeably reduces cases where absent characters pop in or relationship terms get swapped.

### Easier editing in the relationship graph

- Save and Delete no longer get cut off when the edit window grows long.
- Drag the background while the edit window is open, and the graph and window move together.

---

## Bug fixes

- Chapter text could disappear when a newly created project was saved and then imported again from NTZ
- NTZ files made with earlier versions could come in broken
- Relationship changes appeared one chapter earlier than the event they were set to
- Ollama needed extra environment setup to connect, and long inputs were cut off
- Photo previews cropped the tops of characters' heads

---

## Upgrading from v1.0.0

- **Auto-update notice**: click the blue **"v1.0.1 update available ↗"** badge on the top-right of the header to jump straight to the downloads page.
- **Data compatibility**: NTZ project files made with v1.0.0 open as they are. Import them and keep working.
- **License**: no license key is needed from v1.0.1 on. If the trial expiry put you in Read-only mode, installing lifts it immediately.

---

## Installation

Installation is identical to v1.0.0.

### Windows 10 / 11

1. Download `novel-timeline_1.0.1_x64-setup.exe` from the [Latest Release](https://github.com/seo1westn2020/novelTimeline_release/releases/latest) page.
2. Double-click → if SmartScreen warns, click **"More info"** → **"Run anyway"**.

### macOS 12+ (Apple Silicon)

1. Download `novel-timeline_1.0.1_aarch64.dmg` from the [Latest Release](https://github.com/seo1westn2020/novelTimeline_release/releases/latest) page.
2. Open the .dmg and drag the app into the **Applications** folder.
3. First launch: right-click (or `Control` + click) → **"Open"**.
4. macOS Sequoia (15) or later: System Settings → Privacy & Security → **"Open Anyway"**.

Full installation guide: [RELEASE_NOTES_v1.0.0.en](./RELEASE_NOTES_v1.0.0.en.md).

---

## Reporting bugs / suggestions

- Email: **askNovelTimeline@gmail.com**
- Including your OS, novel-timeline version, reproduction steps, and a screenshot helps a lot.

---

Hope this patch helps with your next chapter.
