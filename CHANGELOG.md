# Changelog

All notable public changes to **AUREN Pocket** are documented in this file.

AUREN Pocket follows a pragmatic Semantic Versioning approach:

- **Patch** — backwards-compatible fixes and refinements
- **Minor** — new backwards-compatible functionality
- **Major** — incompatible or breaking changes

`v1.2.0` is the first formally curated AUREN Pocket release. Earlier iterative development is intentionally not reconstructed as artificial intermediate releases.

---

## [1.5.0] — Clarity & Accessibility Update — 2026-12-13

### Added

- Browser-native Back and Forward navigation across modules, with session draft preservation.
- Explicit Light and Dark Mode selection, independent of language; Dark Mode is the default for new storage.
- Optional collapsible reflection guidance in ACR Reflection, WORD Principle, Consequences Compass and Influence Formula.
- Consistent completion actions and confirmation before deleting individual reflections.

### Changed and fixed

- Improved mobile navigation, responsive layouts, keyboard navigation, focus handling, contrast and reduced-motion support.
- Refined reflection completion and archive deletion behavior; deleted records are excluded from new Handover previews and exports without clearing unrelated unsaved drafts.
- Clarified persistent local records, session-only drafts, and existing persistent WORD Principle and Thought Engineering progress.
- Updated all four German and English Handbook and Cheatsheet documents.
- Clarified the Handover principle: **Pocket structures. AUREN reflects. The human remains responsible.**

The local-first principle remains unchanged. This release does not introduce automatic transmission or synchronization of personal reflection data.

---

## [1.4.0] — Documentation Experience Update — 2026-08-16

### Added

- Integrated an in-app **Documentation Viewer** for Handbook and Cheatsheet.
- Added direct **Handbook / Cheatsheet** access from the Dashboard.
- Added language-aware German / English documentation switching inside the viewer.
- Added direct access to **AUREN — KI-Mentor / AI Mentor** from About AUREN Pocket.
- Added a deliberate **Continue reflecting with AUREN** next step to AUREN Handover.

### Changed

- Separated About AUREN Pocket into:
  - **Documentation**
  - **Links**
- Handbook and Cheatsheet are rendered directly inside AUREN Pocket instead of opening as raw Markdown.
- Canonical documentation uses stable, versionless Markdown filenames.
- AUREN access in Handover remains deliberately separate from Clipboard, Markdown, and JSON output actions.

### Technical

- Added safe Markdown rendering using `react-markdown` and `remark-gfm`.
- Raw HTML rendering is not enabled.
- The canonical Markdown documents remain the single source of truth for product documentation.
- Opening AUREN is navigation only.

### Privacy & Safety

- No reflection content, handover data, AAC, AUPF, or ALIF content is transmitted automatically when opening AUREN.
- No changes to reflection logic, storage schemas, user data, Thought Engineering timing, archive logic, or Editorial Translation.

---

## [1.3.2] — Visual Identity Consistency — 2026-08-13

### Changed

- Harmonized the visual identity of **LeetTime Reflection** and **Thought Engineering** using the existing emerald accent family.
- Applied consistent emerald module accents across navigation, Dashboard cards, module headers, contextual elements, archive entries, and handover filters.
- Added reflection-type-specific active and hover colors in the **Reflection Archive** for faster visual orientation.
- Kept the canonical Triarchy colors unchanged:
  - **WORD Principle:** `#0762d2`
  - **Consequences Compass:** `#b1b3b4`
  - **Influence Formula:** `#f89d2d`

### Technical

- No changes to reflection logic, storage schemas, routing, archive data, Editorial Translation, Thought Engineering timing logic, or user data.
- Lint and production build passed.

---

## [1.3.1] — First-Run Language Selection — 2026-08-13

### Added

- Added a compact **DE / EN** language selector directly to the first-run Local Storage Notice.
- Users can choose their preferred language before acknowledging the storage notice.
- The complete first-run notice switches immediately between German and English without a reload.

### Changed

- The first-run selector reuses the same global language state as the full application.
- Language preference continues to persist locally through `auren_language_v1`.
- German remains the default for a fresh storage state.
- No automatic browser-language detection was introduced.
- Changing language does not alter the storage-notice acknowledgement state.

### Technical

- No additional language state or storage key was introduced.
- Language selection persists across reloads.
- Lint and production build passed.

---

## [1.3.0] — Bilingual Experience Update — 2026-08-13

### Added

- Introduced a curated bilingual product experience for **Deutsch (DE)** and **English (EN)**.
- Added explicit **DE | EN** language switching with a locally persisted language preference.
- Added bilingual product-controlled UI across navigation, Dashboard, reflection modules, Reflection Archive, AUREN Handover, About, first-run information, dialogs, status messages, and accessibility labels.
- Added the **Public Editorial Translation Layer** for public LeetTime and Thought Engineering content.
- Added transparent original / translation states for public editorial content.

### Changed

- Established canonical bilingual product terminology, including:
  - **Systemic Perspective**
  - **Triarchy of Systemic Leadership**
  - **WORD Principle**
  - **Consequences Compass**
  - **Influence Formula**
  - **Reflecting with System**
  - **Reflection Archive**
  - **AUREN Handover**
  - **Room for Action**
- Established the canonical English Triarchy movement:
  - **connect honestly**
  - **decide clearly**
  - **act consciously**
- Refined Local First wording to distinguish personal reflection data from explicitly public editorial content.
- Human-readable date and UI presentation became language-aware without changing stored timestamps or machine-readable structures.

### State & Compatibility

- Switching DE ↔ EN preserves:
  - the current module;
  - current workflow step;
  - drafts;
  - personal data;
  - Thought Engineering journey state and timers;
  - archive content.
- Existing local storage keys, JSON keys, AAC fields, AUPF / ALIF structures, module IDs, archive type IDs, feed IDs, and technical enum values remain unchanged.

### Privacy & Safety

- User-generated reflection content is **never automatically translated**.
- Personal reflections are not sent to the Public Editorial Translation Layer.
- Public German editorial source content remains canonical for LeetTime and Thought Engineering.

### Stability

- Runtime QA identified and corrected required bilingual schema mismatches across reflection modules.
- Manual DE / EN smoke testing and production verification completed without changing reflection semantics.

---

## [1.2.0] — Reflection Systems Update

### Summary

`v1.2.0` is the first formally curated AUREN Pocket release and a major backwards-compatible feature milestone.

The release expanded AUREN Pocket from a collection of local reflection tools into a more integrated reflection environment with stronger Local First transparency, new reflection systems, archive integration, and deliberate AUREN Handover workflows.

### Added

#### Thought Engineering

- Added **Thought Engineering — 30 Days of Conscious Thinking** as a dedicated reflection module.
- Each day is a separate thinking space with a minimum duration of 24 hours.
- No day is skipped or advanced automatically.
- The next day begins only after deliberate completion by the user.
- Added visible journey progress, local autosave, manual progress saving, and optional personal takeaways.
- Integrated completed Thought Engineering entries into the Reflection Archive and AUREN Handover.

#### WORD Principle

- Added the **WORT-Prinzip / WORD Principle** as a dedicated reflection compass.
- The four dimensions are:
  - Appreciation / Wertschätzung
  - Openness / Offenheit
  - Reliability / Resonance
  - Transparency / Transparenz
- The module is explicitly a reflection aid rather than a score, test, diagnostic tool, or automatic evaluation.
- Integrated completed WORD reflections into the Reflection Archive and AUREN Handover.

#### Storage Transparency

- Added the first-run **Local Storage Notice**:
  - personal reflections are stored locally in the current browser;
  - there is no automatic device or browser synchronization;
  - browser/site-data deletion can remove local reflections;
  - private/incognito mode uses separate temporary storage;
  - export/import supports deliberate transfer between browser contexts.
- Added a reusable access point to reopen the storage notice later.

#### About AUREN Pocket

- Added a responsive **About / Version** area with:
  - product definition;
  - Local First and privacy information;
  - version and release information;
  - changelog;
  - usage, rights, and copyright information;
  - project links.
- Added an accessible modal hierarchy and keyboard/focus handling.

### Changed

#### Product & Navigation

- Standardized the visible product identity as **AUREN Pocket**.
- Organized navigation into:
  - **Daily & Impulses**
  - **Reflection & Development**
  - **History & Handover**
- Established **Reflecting with System** as the Master Reflection.
- Standardized the canonical Triarchy terminology:
  - **WORT-Prinzip → ehrlich verbinden**
  - **Konsequenzen-Kompass → klar entscheiden**
  - **Einfluss-Formel → bewusst wirken**
- Standardized German product terminology around **Reflexion / reflektieren**.

#### Visual Identity

- Established canonical Triarchy accent colors:
  - **WORT-Prinzip:** `#0762d2`
  - **Konsequenzen-Kompass:** `#b1b3b4`
  - **Einfluss-Formel:** `#f89d2d`
- Applied these colors as focused accents for orientation rather than full-surface styling.

#### Public Editorial Content

- Extended public LeetTime content with explicit canonical original-article URLs.
- Added direct public JSONL feed support for:
  - LeetTime
  - Thought Engineering
- Public feeds remain separate from personal reflection data.

#### Archive & Handover

- Expanded Reflection Archive support for new reflection types.
- Expanded AUREN Handover selection to include Thought Engineering and WORD.
- Preserved the principle that nothing is included in a handover automatically.

### Fixed

- Removed built-in personal sample / seed reflection data from fresh browser contexts.
- Fresh users now begin with an empty personal reflection state.
- Corrected the generic browser-tab title to **AUREN Pocket**.
- Clarified that browser `localStorage` is browser-, profile-, and device-specific and is not automatically synchronized through a Chrome / Google account.

### Privacy & Security

- Personal reflection data remains local in the browser unless the user deliberately exports or shares it.
- No automatic cloud synchronization of personal reflection data was introduced.
- Public feed access does not send personal reflections back to those feeds.
- Thought Engineering and WORD are never automatically included in AUREN Handover.
- AUREN Pocket remains a reflection companion, not an autonomous decision-maker, diagnostic system, or therapeutic system.

### Compatibility

- Existing local reflection data is preserved through additive changes.
- Application SemVer remains separate from internal storage/schema versions.
- Older LeetTime cache entries without explicit article URLs remain valid.
- Export/import architecture remains compatible with older data that does not contain newer reflection types.

---

## Before v1.2.0

AUREN Pocket evolved iteratively before the first formally curated release.

The visible historical basis included `v1.1.0`, but individual intermediate development states were not published as separate formal releases. To avoid creating a misleading history, no artificial `v1.1.x` patch sequence is reconstructed here.

---

## Product principles

Across releases, AUREN Pocket preserves these core principles:

> **Orientation instead of answers.**  
> **Reflection instead of instruction.**  
> **The human remains responsible.**

Personal reflection data is local-first by default. Public editorial content and personal reflection data remain conceptually and technically separated.

---

**© 2026 Stephan A. Davis. All Rights Reserved.**
