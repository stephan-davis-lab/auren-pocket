# Security Policy

## Purpose

AUREN Pocket is a local-first reflection companion for orientation, self-leadership, and conscious development.

This document describes how to report security or privacy issues related to the publicly accessible AUREN Pocket application and its public documentation.

The public repository contains product information and documentation. The AUREN Pocket application source code is not published in this repository.

---

## Supported Version

Security and privacy fixes are prioritized for the **current production release** of AUREN Pocket.

| Version | Supported |
|---|---|
| v1.4.x | ✅ Current |
| v1.3.x and earlier | ⚠️ Upgrade to the current release |

Older releases may be documented for historical purposes but are not necessarily maintained independently.

Current production application:

https://aurenpocket.ai.studio

---

## Security & Privacy Model

AUREN Pocket follows a **Local First** model for personal reflection data.

Core security and privacy boundaries include:

- Personal reflection data remains in the user's browser by default.
- No account is required for normal use.
- There is no automatic cloud synchronization of personal reflection data.
- Personal reflection content is not automatically sent to AUREN.
- Personal reflection content is not automatically sent to an AI model.
- Public editorial content and private reflection data are kept separate.
- The Public Editorial Translation Layer is intended only for explicitly public editorial content.
- AUREN Handover requires deliberate user action.
- Opening AUREN from AUREN Pocket is navigation only; reflection or handover data is not automatically transmitted.
- AAC, AUPF, and ALIF content must not be transmitted automatically by merely opening AUREN.
- User-generated reflection text must not be automatically translated.
- Thought Engineering progress and timing are local product state and must not be advanced by unrelated network or navigation actions.

These are product security and privacy invariants. A violation of one of these boundaries should be treated as security- or privacy-relevant.

---

## Reporting a Vulnerability

Please report suspected security or privacy vulnerabilities **privately**.

Do not open a public GitHub Issue for a vulnerability that could expose:

- personal reflection data;
- credentials or secrets;
- access tokens;
- private handover content;
- AAC values;
- AUPF or ALIF content;
- exploit details that could put users at risk.

Preferred reporting path:

1. Use GitHub's private security reporting mechanism for this repository when available.
2. If that is not available, contact the project owner through the official contact channels referenced on:
   https://stephanadavis.de/

Please include enough information to reproduce and assess the issue safely.

Helpful details include:

- affected AUREN Pocket version;
- browser and operating system;
- clear reproduction steps;
- expected behavior;
- observed behavior;
- security or privacy impact;
- screenshots or logs with sensitive information removed;
- whether the issue occurs in a fresh/private browser context;
- whether the issue involves network requests, local storage, import/export, documentation rendering, editorial translation, or AUREN Handover.

---

## Please Use Synthetic Test Data

Do **not** include real personal reflection content, real credentials, real AAC values, private AUPF/ALIF data, API keys, or other confidential material in vulnerability reports.

Use synthetic test data whenever possible.

If sensitive data was accidentally exposed while testing, describe the type of data and impact without reproducing more of it than necessary.

---

## Examples of Security- or Privacy-Relevant Issues

Examples include, but are not limited to:

- personal reflection data being transmitted without explicit user action;
- reflection content being included in a translation or AI request unexpectedly;
- unintended disclosure of local reflection data between users, browsers, profiles, or sessions;
- cross-site scripting or unsafe HTML execution in documentation or editorial content;
- import/export behavior that exposes data unexpectedly;
- leakage of AAC, AUPF, ALIF, or AUREN Handover content;
- AUREN links that append or transmit private data automatically;
- vulnerabilities that allow unauthorized reading or modification of locally stored reflection data;
- insecure handling of secrets or runtime credentials;
- security issues in server endpoints used by AUREN Pocket;
- bypasses of intended source-resolution boundaries for public editorial translation.

---

## Generally Out of Scope

The following are generally not treated as security vulnerabilities unless they create a concrete security or privacy impact:

- feature requests;
- UI or wording preferences;
- disagreement with reflection models or editorial content;
- missing functionality;
- issues in third-party platforms that AUREN Pocket does not control;
- reports that require physical access to an already unlocked device without crossing an AUREN Pocket security boundary.

If you are unsure whether something is security-relevant, reporting it privately is still appropriate.

---

## Responsible Disclosure

Please allow reasonable time for investigation and remediation before publishing vulnerability details.

AUREN Pocket is an independently developed project. Response and remediation times may vary depending on severity, reproducibility, and scope.

No bug bounty or financial reward is offered unless explicitly announced.

---

## Security Research Expectations

Good-faith research should:

- avoid accessing or modifying data that does not belong to you;
- avoid disrupting the service;
- avoid automated high-volume scanning that may affect availability;
- avoid social engineering;
- avoid publishing sensitive exploit details before remediation;
- use synthetic data and isolated test environments whenever possible.

---

## Secrets

Never publish or commit:

- API keys;
- `.env` files containing real secrets;
- access tokens;
- private credentials;
- real AAC credentials;
- private AUPF or ALIF content;
- private AUREN Handover packages.

Example configuration files may contain placeholders only.

---

## Public Repository Boundary

This public repository is intentionally limited to public product information, documentation, screenshots, and release information.

The absence of application source code from this repository does not mean that security reports about the running AUREN Pocket application are out of scope.

---

## Product Principle

> **Orientation instead of answers.**  
> **Reflection instead of instruction.**  
> **The human remains responsible.**

Security and privacy are part of that responsibility-preserving design.

---

**© 2026 Stephan A. Davis. All Rights Reserved.**
