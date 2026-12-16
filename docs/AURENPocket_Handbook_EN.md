# AUREN Pocket — Handbook

**Document version:** 1.1  
**Product version:** AUREN Pocket v1.5.0 — *Clarity & Accessibility Update* (Released)  
**Document date:** 2026-12-13  
**Language:** English  
**Product URL:** https://aurenpocket.ai.studio

---

## 1. What is AUREN Pocket?

AUREN Pocket is a **local-first reflection companion for orientation, self-leadership, and conscious development**.

The application helps you examine perceptions, thoughts, decisions, relationships, consequences, and room for action in a structured way. AUREN Pocket does not provide final judgments about you or your situation.

Its core stance can be summarized in three sentences:

> **Orientation instead of answers.**  
> **Reflection instead of instruction.**  
> **The human remains responsible.**

AUREN Pocket provides structure. It does not interpret on your behalf, decide for you, or replace professional advice, therapy, or diagnosis.

---

## 2. What matters before you begin

### 2.1 Local First

Your **personal reflection data** is stored locally in your web browser.

This means in particular:

- no user account is required;
- there is no automatic synchronization of your personal reflections between devices or browsers;
- a Chrome or Google account does not automatically sync AUREN Pocket local storage;
- different browsers and browser profiles have separate local data stores;
- private or incognito windows use separate, temporary storage;
- deleting browser or website data can remove local reflections;
- personal reflections are not automatically sent to AUREN or to an AI model.

AUREN Pocket may explicitly load **public content**, such as LeetTime or Thought Engineering material. Public editorial sources are kept separate from your personal reflection data.

### 2.2 What can leave the browser?

Personal content leaves your local browser only through an action you deliberately trigger, especially when you:

- export data;
- create and share an AUREN Handover;
- explicitly include an optionally stored AAC in a handover.

### 2.3 Language: DE / EN

AUREN Pocket supports German and English.

On first launch, you can already switch between **DE** and **EN** inside the Local Storage Notice. German is the default in a fresh storage state.

Changing the language:

- does not require a reload;
- keeps the currently open module active;
- does not alter stored reflections;
- does not reset drafts;
- does not change a Thought Engineering timer;
- does not automatically translate anything you have written yourself.

The language of the interface and the language of your personal reflections are independent of each other.

### 2.4 Appearance: Light & Dark Mode

AUREN Pocket supports two explicit appearance modes: **Dark Mode** (default in a fresh storage state) and **Light Mode**.

You can switch appearance at any time using the compact Sun/Moon selector — in the sidebar footer, in the mobile header, and on first launch directly inside the Local Storage Notice (without dismissing the notice).

Switching appearance:

- takes effect immediately without a page reload;
- follows only your explicit choice (no automatic detection of operating system or browser color schemes);
- is stored locally under `auren_theme_v1`;
- remains completely independent of language (`auren_language_v1`), your active module, drafts, Thought Engineering timers, and stored reflections.

### 2.5 Storage, drafts, and reflection completion

AUREN Pocket clearly distinguishes between persistently stored browser-local data and session-only inputs:

- **Saved reflections (persistent browser-local storage):** Once you explicitly save a reflection, it is stored persistently in your browser's local storage (`localStorage`) and becomes available in the Reflection Archive as well as for deliberate exports and AUREN Handovers.
- **Existing persistent draft and progress support:**
  - **WORD Principle:** An in-progress draft is saved locally in your browser (`auren_wort_draft_v1`) until you save or reset it.
  - **Thought Engineering:** The active 30-day journey state, including ongoing responses and the 24-hour timer, is persisted locally in your browser via autosave and manual **Save Progress** (`auren_thought_engineering_journey_v1`).
- **Session-only drafts and their limitations:** In the remaining reflection modules (such as Daily Check-In, Thought Journal, ACR Reflection, Reflecting with System, Consequences Compass, and Influence Formula), unsaved inputs remain intact within the running session when you switch modules, use Browser Back/Forward, return to the Dashboard via the logo, or switch language or appearance. However, there is **no universal persistent autosave** across all modules: reloading the page or closing the browser or tab clears unsaved session-only drafts.
- **Consistent reflection completion and independent new reflections:** The standalone reflection modules (**ACR Reflection**, **Reflecting with System**, **WORD Principle**, **Consequences Compass**, and **Influence Formula**) display a clear save confirmation upon completion and offer an explicit action to begin a **new, independent reflection** without overwriting or deleting the previously saved record and without creating unintended duplicates. **Daily Check-In** and **Thought Journal** retain their daily-entry semantics; **Thought Engineering** retains its 30-day journey and 24-hour rules.

---

## 3. Orientation: Which module fits my situation?

| If you currently want to… | Good starting point |
|---|---|
| briefly check in with yourself | **Daily Check-In** |
| capture or deepen a thought freely | **Thought Journal** |
| get a short external thinking impulse | **LeetTime Reflection** |
| step out of a reactive or triggering situation | **ACR Reflection** |
| think through a complex situation comprehensively | **Reflecting with System** |
| reflect on connection, communication, or relationship | **WORD Principle** |
| examine the consequences of a decision across time horizons | **Consequences Compass** |
| examine your actual influence and room for action | **Influence Formula** |
| work consciously with one thought over 30 days | **Thought Engineering** |
| find or secure earlier reflections | **Reflection Archive** |
| prepare selected context for a conversation with AUREN | **AUREN Handover** |

This table is an orientation aid, not a fixed sequence. You can use the modules independently.

---

# 4. Navigation and overall structure

AUREN Pocket organizes its functions into three areas.

## DAILY & IMPULSES

1. Dashboard
2. Daily Check-In
3. Thought Journal
4. LeetTime Reflection

## REFLECTION & DEVELOPMENT

5. ACR Reflection
6. Reflecting with System
7. WORD Principle
8. Consequences Compass
9. Influence Formula
10. Thought Engineering

## HISTORY & HANDOVER

11. Reflection Archive
12. AUREN Handover

The same overall information architecture is available on desktop and mobile.

In addition, AUREN Pocket supports:

- **Browser Back and Forward:** You can move between previously visited modules (including the Dashboard) using your browser's native Back and Forward controls. Active reflection drafts remain preserved within the current session (though unsaved session-only drafts do not survive a page reload or browser closure); switching language, switching appearance, expanding disclosures, or stepping inside a module does not create redundant history entries.
- **AUREN Pocket logo to Dashboard:** Clicking or tapping the **AUREN Pocket** logo in the desktop sidebar, mobile header, or mobile navigation drawer returns directly to the Dashboard without reloading the application or discarding your current in-session inputs.

---

# 5. Dashboard

The Dashboard is the central overview of AUREN Pocket.

It brings together:

- access to the individual reflection modules;
- the current daily or focus impulse;
- existing entry and completion information;
- the **MASTER REFLECTION “Reflecting with System”**;
- Local First and privacy information.

The Dashboard follows this core stance:

> Take a step back. AUREN does not interpret, decide, or lecture. Here you’ll find tools to bring structure and clarity to your own thinking.

If you do not yet know which tool you need, the Dashboard is the best starting point.

---

# 6. Daily Check-In

## Purpose

The Daily Check-In is a short orientation to your present state.

You reflect on areas such as:

- physical energy;
- mental focus;
- emotional mood;
- a consciously chosen focus topic;
- your current perception of your state;
- your conscious intention for the day.

The three state dimensions are recorded on a scale from 1 to 10 and supported by descriptive orientation text.

## Useful for

- a conscious start to the day;
- a quick mid-day or end-of-day check;
- noticing energy and attention;
- capturing a current focus;
- later comparison in the Reflection Archive.

## Storage

A check-in is stored locally and can later appear in the Reflection Archive or be deliberately included in an AUREN Handover.

During an active Thought Engineering journey, the check-in may also point to the active thinking space.

---

# 7. Thought Journal

## Purpose

The Thought Journal combines a curated impulse with free writing.

You can:

- take up a philosophical or reflective impulse;
- respond to a related question;
- write freely;
- choose another available impulse;
- save the entry locally.

## Useful for

- unfinished thoughts;
- spontaneous observations;
- longer free writing;
- deepening a single impulse;
- regular personal reflection practice.

AUREN Pocket does not evaluate your writing.

---

# 8. LeetTime Reflection

## Purpose

LeetTime offers short, curated reflection impulses around leadership, psychological safety, systems thinking, and related topics.

Public LeetTime content comes from an explicitly public editorial source.

Depending on the entry, it may include:

- a focus thought;
- several core reflection questions;
- a link to the original article;
- navigation to another or the latest available LeetTime.

## German / English

The **German editorial original remains the canonical source**.

In the English interface, AUREN Pocket can provide an English translation of public editorial content. The interface makes transparent whether it is currently showing:

- the translation;
- the German original;
- or the German original when a translation is unavailable.

**Important:** Your personal answer is not sent to the editorial translation layer and is not automatically translated.

---

# 9. ACR Reflection

## Purpose

ACR helps you step out of immediate reactivity and examine a situation more consciously.

ACR stands for:

1. **Awaken** — notice;
2. **Clarify** — separate and understand;
3. **Realign** — consciously reorient.

Before the three ACR phases, the reflection receives a working title or starting point.

## Typical reflection movement

### Awaken

- What is the concrete trigger?
- What do you notice physically?
- What reactivity is present right now?

### Clarify

- What is observable fact?
- What is interpretation?
- What story or assumption is your mind adding?

### Realign

- What is the smallest next step?
- What is aligned with your values?
- How do you want to act consciously?

## Useful for

- triggers;
- conflict moments;
- emotional reactivity;
- situations where fact and interpretation are mixed together;
- conscious reorientation after a difficult moment.

After saving, the completion view confirms local storage and provides an explicit action to begin a new, independent ACR reflection without overwriting the saved entry.

---

# 10. Reflecting with System

## Purpose

“Reflecting with System” is the **Master Reflection** of AUREN Pocket. It is designed for more complex situations that cannot be meaningfully reduced to a single question.

The process consists of seven stages.

## The seven stages

### 1. NOTICE

Body and situation awareness.

You work with areas such as:

- working title;
- external situation;
- thoughts;
- emotions;
- body signals.

### 2. UNDERSTAND

Separating facts from interpretations.

You distinguish between:

- facts only;
- assumptions and stories;
- deeper worries or fears;
- alternative perspectives.

### 3. VALUES & RELATIONSHIP

**WORD Principle**

Guiding question:

> How do appreciation, openness, reliability / resonance, and transparency show up in this situation?

### 4. CONSEQUENCES

**Consequences Compass**

Guiding question:

> What short- and long-term effects does your decision have — for you and others?

### 5. INFLUENCE

**Influence Formula**

Guiding question:

> Where is your strongest lever across clarity, room for action, consistency, and relationship?

### 6. ALIGN

Turning clarity into action.

You formulate areas such as:

- conscious choice or decision;
- smallest next action;
- time horizon;
- success criteria.

### 7. COMPLETE

Summary and integration.

The reflection can be saved locally, reused as a reflection summary, and reset from the completion view to begin a new, independent reflection without overwriting the saved record.

## Useful for

- complex leadership or relationship situations;
- decisions involving several people;
- situations with conflicting perspectives;
- recurring patterns;
- topics where perception, relationship, consequences, and room for action need to be examined together.

---

# 11. WORD Principle

## Purpose

The WORD Principle is a reflection compass for connection, trust, and impact.

It is **not a score, test, diagnostic instrument, or automatic evaluation**.

The four dimensions are:

- **W — Appreciation (Wertschätzung)**
- **O — Openness (Offenheit)**
- **R — Reliability / Resonance**
- **T — Transparency (Transparenz)**

The W-O-R-T initials originate from the German WORT-Prinzip.

## Appreciation

Possible perspectives:

- Is the other person being perceived as a human being?
- Where does respect become visible?
- How are you handling your own position?

## Openness

Possible perspectives:

- What are you genuinely open to?
- What remains unspoken?
- Where can an unfinished thought remain unfinished without immediate judgment?

## Reliability / Resonance

Reliability focuses on consistency and dependability.

Resonance focuses on presence, listening, relational awareness, and the ability to stay connected.

## Transparency

Possible perspectives:

- Are intentions and expectations understandable?
- Are motives visible?
- Where does unnecessary ambiguity arise?

## Movement logic

**WORD Principle → connect honestly → Movement I**

Canonical accent color: **#0762d2**

An in-progress WORD draft is stored locally in your browser (`auren_wort_draft_v1`) until you save or reset it. After saving, the completion view lets you start a new, independent WORD reflection without overwriting earlier entries.

---

# 12. Consequences Compass

## Purpose

The Consequences Compass expands the view of a decision across several levels of impact.

It combines two dimensions:

- short term / long term;
- self / others and the wider system.

## Four perspectives

1. **Self · Short Term**  
   Immediate benefit, momentum, or effect for you.

2. **Self · Long Term**  
   Longer-term development, strain, habituation, or hidden costs.

3. **Others · Short Term**  
   Immediate friction, strain, reaction, or cost for your environment.

4. **Others · Long Term**  
   Effects on trust, culture, relationships, and the future viability of the system.

The Compass does not generate an automatic decision. It helps make consequences visible.

## Movement logic

**Consequences Compass → decide clearly → Movement II**

Canonical accent color: **#b1b3b4**

After saving, the module confirms storage in your local archive and provides an explicit action to begin a new, independent reflection without overwriting existing records.

---

# 13. Influence Formula

## Purpose

The Influence Formula helps you examine your actual influence on a situation in a more differentiated way.

The four levers are:

1. **Clarity**
2. **Room for Action**
3. **Consistency**
4. **Relationship**

In AUREN Pocket, the formula is used as an orientation model:

> **Influence = Clarity × Room for Action (Consistency × Relationship)**

## Questions behind the four levers

### Clarity

How clear are goals, expectations, roles, and criteria?

### Room for Action

How much real decision-making and shaping space do you have?

### Consistency

How aligned are words, values, and actions?

### Relationship

How resilient are connection and trust with the people involved?

AUREN Pocket visualizes an influence profile from these dimensions. The values are a reflection aid, not an objective measurement of your effectiveness.

## Movement logic

**Influence Formula → act consciously → Movement III**

Canonical accent color: **#f89d2d**

After saving, the module confirms storage in your local archive and lets you start a new, independent reflection without overwriting existing records.

---

# 14. Thought Engineering

## Purpose

Thought Engineering is a **30-day journey for conscious thinking**.

It is not a method for “correcting” supposedly wrong thoughts and is not a therapeutic instrument.

## Core principle

Each day is its own thinking space.

The journey follows these rules:

- one active day at a time;
- at least 24 hours of thinking space per day;
- individual days cannot be skipped;
- there is **no automatic progress after 24 hours**;
- the current day remains open until you consciously complete it;
- only explicit completion opens the next day;
- Day 30 also requires the full thinking space and conscious completion.

## Per day

A day may include:

- public editorial thought;
- reflection question;
- field “What does this thought evoke in you?”;
- your response to the reflection question;
- optional personal takeaway.

## Storage

Thought Engineering supports:

- local autosave;
- manual **Save Progress**;
- visible local save status;
- active journey state;
- journey progress;
- intentional journey termination.

Saving progress:

- does not complete the day;
- does not alter the timer;
- does not increase progress;
- does not create a completed archive entry.

Only consciously completed thinking spaces are archived as completed Thought Engineering entries.

## Editorial translation

As with LeetTime, the German public editorial source remains canonical. An English presentation can be generated through the Public Editorial Translation Layer.

Personal responses remain unchanged and are not automatically translated.

## Visual identity

LeetTime and Thought Engineering share the emerald accent family.

Canonical primary green: **#10b981**

---

# 15. Reflection Archive

## Purpose

The Reflection Archive is the local history of your completed reflections.

You can:

- search entries;
- filter by reflection type;
- open and review entries;
- export local data;
- import data;
- clear entries or the local archive.

Depending on available data, the archive may contain:

- Check-Ins;
- Journal entries;
- ACR reflections;
- Reflecting with System;
- WORD Principle;
- Consequences Compass;
- Influence Formula;
- completed Thought Engineering thinking spaces.

## Export and import

Export and import help you deliberately secure local reflection data or move it between browser and device contexts.

Keep in mind:

- browser data does not automatically sync between devices;
- exporting is especially useful before deleting browser data or changing browsers;
- a private/incognito window is not a permanent storage location.

## Deleting and clearing data

### Deleting individual entries

Before removing any individual entry in the Reflection Archive, AUREN Pocket opens an accessible bilingual confirmation dialog displaying the affected reflection title and an explicit choice between **Cancel** (focused initially, also triggered via `Escape`) and **Delete entry**.

The dialog always displays a **visually distinct notice box** (calm amber/ochre border with a warning icon) stating:

> Any unsaved changes associated with this entry will also be discarded.

When deleting individual entries:

- **When confirmed:** The entry is removed from the local archive on this device, and any open module state bound directly to that exact deleted record (such as its completion screen or open edits for that record) is cleared.
- **Unrelated drafts remain preserved:** Independent unsaved drafts that are not bound to the deleted record (in the same or another module) are not discarded.
- **When cancelled:** The archive entry and all open module state and inputs remain completely unchanged.
- **Previously exported copies remain unaffected:** Deletion removes the entry from this browser's active local app storage. Copies you previously exported (such as JSON backups, downloaded Markdown/JSON handovers, or clipboard copies) are not removed; guaranteed forensic erasure is not claimed.

### Clearing all local data

Clearing all local data in the archive cannot be undone within the application. Before performing a full clear, check whether you have exported all content you want to keep.

---

# 16. AUREN Handover

## Purpose

The AUREN Handover prepares **deliberately selected local content** for a later dialogue with AUREN.

A handover is **not a complete backup**.

Core principle:

> **Pocket transports.**  
> **AUREN reflects.**  
> **The human remains responsible.**

Nothing is sent to AUREN automatically. You first generate a handover document locally and decide yourself whether and where to share it.

---

## 16.1 Brief Handover

The Brief Handover is designed for a compact start to a dialogue.

You can define areas such as:

- current focus;
- optionally the current emotional and mental state from a Check-In;
- optionally the most recent journal impulse reflection;
- open question or core puzzle;
- desired dialogue focus.

Possible dialogue focuses include:

- clarity;
- decision-making;
- values alignment;
- perspective shift;
- planning actions;
- inner blockage.

The Brief Handover is deliberately compact and does not replace a full Reflection Handover.

---

## 16.2 Reflection Handover

Here you can deliberately select completed reflections.

Selectable reflection types include:

- Check-Ins;
- ACR;
- Journal;
- Thought Engineering;
- WORD Principle;
- Consequences Compass;
- Influence Formula;
- Reflecting with System.

You can also define the time range:

- last 7 days;
- last 30 days;
- entire archive;
- manual selection of specific entries.

This makes it possible to limit a conversation with AUREN to exactly the content you consciously want to share.

**Selection consistency:**

- Entries deleted in the Reflection Archive are automatically removed from AUREN Handover selections, previews, and newly generated exports.
- Intentionally empty manual selections are preserved: AUREN Pocket never automatically selects all remaining reflections after you clear a manual selection or delete the last manually selected entry.

---

## 16.3 AUREN Context Package

The Context Package is the most comprehensive handover format.

It can contain:

### AUPF

Work preferences, leadership style, and User Profile context.

AUPF can be:

- pasted as text;
- loaded from a `.txt` or `.md` file;
- optionally stored locally.

### ALIF

Leadership Intent and development direction.

ALIF can likewise be:

- pasted as text;
- loaded from a `.txt` or `.md` file;
- optionally stored locally.

### Pocket reflections

Reflection content from the local archive can optionally be included.

Available time windows:

- 7 days;
- 30 days;
- entire archive.

---

## 16.4 AAC — optional access credential

AUREN Pocket can store an AAC locally and include it in a handover **only when you explicitly choose to do so**.

Important:

- Pocket does not make an authoritative validity decision about the AAC;
- validity and authorization status are checked only by AUREN;
- an AAC is an access credential and should be treated confidentially;
- include it only when it is genuinely required for the target context.

---

## 16.5 Preview and output

Before you share anything, the AUREN Handover is displayed locally as a document preview.

You can:

- copy the generated package to the clipboard;
- download it as a Markdown file (`.md`);
- download it as a JSON file (`.json`).

This makes the handover useful both as human-readable dialogue context and as structured context for further processing.

---

# 17. Public content and AI translation

AUREN Pocket clearly separates:

1. **public editorial content**, and
2. **personal reflection data**.

For LeetTime and Thought Engineering, the English interface can request a server-side translation of the public German original.

The following applies:

- the client sends only the public content ID and feed type;
- the server resolves the corresponding public German source text itself;
- only this public editorial content may be processed for translation;
- no personal reflections;
- no drafts;
- no archive data;
- no AAC, AUPF, or ALIF content;
- no AUREN Handovers

are sent to the editorial translation layer.

---

# 18. Language and your own content

AUREN Pocket translates the product interface, not your personal history.

If you write a reflection in German and then switch the interface to English:

- your text remains German;
- your current workflow step remains unchanged;
- drafts remain unchanged;
- journey and timer states remain unchanged;
- only product-controlled interface text changes.

The same applies in reverse to reflections written in English.

---

# 19. Moving data between devices

Because local storage is browser- and device-specific, a browser or device change should be handled deliberately.

A useful process is:

1. Export the reflections you want to keep in the current browser.
2. Transfer the export file securely to the target device.
3. Open AUREN Pocket in the target browser.
4. Import the export in the Reflection Archive.
5. Check a few entries to confirm the required data is present.
6. Only then delete old browser data if you want to.

An AUREN Handover does not replace this backup and transfer purpose.

---

# 20. Private / Incognito mode

Private browsing is useful for testing or intentionally temporary use.

Keep in mind:

- it uses a separate local storage area;
- data from your normal browser profile is not automatically present there;
- closing the private browsing context can remove local data.

If you want to keep a reflection created in a private window, export it before closing the window.

---

# 21. What AUREN Pocket does not do

AUREN Pocket:

- does not decide for you;
- does not authoritatively interpret who you are;
- does not diagnose;
- does not replace therapy;
- does not replace professional advice;
- does not assume responsibility for your decisions;
- does not automatically synchronize personal reflections to a cloud;
- does not automatically send personal reflections to AUREN;
- does not automatically translate your personal writing;
- does not automatically complete Thought Engineering days;
- does not provide universal persistent autosave across all reflection modules (persistent draft/progress storage exists in the WORD Principle and Thought Engineering; other unsaved drafts apply only within the current session);
- does not guarantee forensic erasure and does not remove previously exported copies.

---

# 22. A possible first-use path

When introducing AUREN Pocket to someone new, this flow can be helpful:

1. **Read the Local Storage Notice and choose DE or EN.**
2. **Explore the Dashboard** without needing to fill anything out immediately.
3. Start with a **Daily Check-In**.
4. Then either:
   - capture a thought in the **Thought Journal**;
   - try a **LeetTime Reflection**;
   - choose a specific reflection module for a concrete topic.
5. Open the **Reflection Archive** to see what is stored locally.
6. Only when a dialogue with AUREN seems useful, deliberately create an **AUREN Handover**.

AUREN Pocket can be used fully without ever creating an AUREN Handover.

---

# 23. The Triarchy of Systemic Leadership in AUREN Pocket

AUREN Pocket uses three connected reflection models:

## Movement I

**WORD Principle**  
**connect honestly**  
Color: **#0762d2**

## Movement II

**Consequences Compass**  
**decide clearly**  
Color: **#b1b3b4**

## Movement III

**Influence Formula**  
**act consciously**  
Color: **#f89d2d**

Shared guiding movement:

> **connect honestly – decide clearly – act consciously**

German:

> **ehrlich verbinden – klar entscheiden – bewusst wirken**

---

# 24. Additional visual orientation

In addition to the Triarchy:

- **LeetTime**
- **Thought Engineering**

share the same green identity family.

Canonical primary green:

**#10b981**

These colors support module recognition. They are not ratings, traffic lights, or statements about the quality of a reflection.

---

# 25. Version and About section

The visible version information opens **About AUREN Pocket**.

There you can find:

- product description;
- Local First and privacy information;
- current version and release;
- changelog;
- release history;
- use, licensing, and copyright information;
- in-app documentation (Handbook and Cheatsheet directly inside the viewer with DE/EN switching);
- further links;
- the option to reopen the Local Storage Notice.

As of the *Clarity & Accessibility Update*, AUREN Pocket also includes dedicated refinements for narrow mobile screens, keyboard navigation (including a skip-to-content link, Escape handling, and focus management), and optional collapsible orientation guidance inside reflection modules.

Current product version for this handbook:

**AUREN Pocket v1.5.0 — Clarity & Accessibility Update**  
**Status: 2026-12-13 (Released)**

---

# 26. Use and rights

AUREN Pocket is publicly accessible and can be used without registration.

According to the current product status:

> AUREN Pocket is free to use, but it is not automatically freely licensed.

Unless explicitly stated otherwise for individual components, rights to the product, code, content, systems, and design remain with the rights holder.

**© 2026 Stephan A. Davis. All Rights Reserved.**

---

# 27. Short description for sharing

If you want to explain AUREN Pocket in just a few sentences:

> **AUREN Pocket is a local-first reflection companion.**  
> It offers different tools for daily self-awareness, thought work, systemic reflection, relationship, consequences, influence, and a 30-day Thought Engineering journey. Personal reflections remain in your local browser by default. Sharing context with AUREN happens only deliberately through the AUREN Handover. Pocket structures reflection — interpretation, decision-making, and responsibility remain with the human.

---

## Closing thought

> **Consciousness accompanies the courageous.**

AUREN Pocket is not designed to know more about you than you know about yourself.  
It creates a structured space in which you can look more closely.
