# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

The GitHub **profile README** (`greenkey20/greenkey20`, branch `main`). It tracks two files, `README.md` and this `CLAUDE.md`, and **both are public**. There is no build, lint, or test tooling. **A push goes live immediately** at https://github.com/greenkey20, and the page is used as a recruiting reference link, so wrong claims are costly.

Rules that must not be public (which claims are off limits, measured-number history, private source locations) live in an untracked `CLAUDE.local.md` in the repo root, excluded through `.git/info/exclude`. Read it before editing the README when it exists, and never copy its contents into a tracked file.

## Workflow

- Show the diff first. Commit and push only when the user asks (they review edits before publishing).
- Another agent has edited the README on the remote before, so run `git pull --rebase` before pushing (commit first if the working tree is dirty).
- After publishing, check that every linked repo is public (`gh repo view <owner>/<repo> --json isPrivate -q .isPrivate`) and that external links resolve. `modu_llm5` is **private**, so it appears as text only, never as a link. `solved.ac` answers 403 to scripts; check it in a browser.
- Because this file is public, keep it free of private details: no customer names, no internal module or code names, no local private paths, no personal documents, and no remarks about which claims are off limits.

## Where the facts come from

The README summarizes material that lives elsewhere; do not invent or inflate anything.

- **Source of truth**: the online Notion CV (https://greenkey20.notion.site/eunyoung-kang). It is JavaScript-rendered, so WebFetch and curl return nothing; use the Notion connector (fetch) when it is signed in. Exported `.md` copies and the application documents are derived from the online CV and can be stale, so when they disagree the online CV wins, except for the exact project periods below.
- **Exact project periods**: the project overview PDFs the user keeps with their application materials (We Make Salad / SOSOBUTSTRONG 2022.3.2 ~ 2022.4.4, Alloc 2023.6.28 ~ 2023.8.6). Where no PDF gives a period, the CV wins and the month-level period stays.
- **Dates of degrees, certifications, and courses**: the user's official certificates, written to the day when the certificate shows it.
- **Project details**: the sibling repos under `~/Documents/Development/` (`inner-orbit`, `song-lingo`, `SOSOBUTSTRONG` (a fork of a team repo), `knou-key-project`). Verify claims against their code or READMEs before writing them.
- **Company code** (the Tradegene product) may be read to verify claims, but no source code or internal details go into this README, and customers are never named.

## Conventions

- **Language and style.** The README is written in Korean. The intro lines use 합니다체, while the Experience and project sections use a noun-ending / "~함" style (명사형). Keep that split. The first sentence of the intro is fixed by the user.
- **Dates.** The README uses compact `yyyy.m.d` with no spaces and no zero padding (for example `2023.11.1`, month-only `2022.12`). The CV and the application documents use the spaced form `yyyy. m. d` (month-only `2026. 10월`). This difference is intentional; do not unify the two.
- **Badges.** All badges are shields.io `Static Badge` images with the same colors and logos. The one-line "Core stack" row under the intro repeats a subset of the "My development tools" badges, so change both together and reuse the existing badge URL for a technology.
- **Section order is intentional**: intro and a one-line core stack badge row, backend design and operations (Inner Orbit, song-lingo, the RAG project, the Codestates team projects: the repos a visitor can actually open), Web channel experience (Spring · JSP · jQuery/AJAX), development tools badges, Also on GitHub, a condensed Work Experience summary (a few lines per employer, details live in the CV) followed by a single qualifications and education line without dates, contact. GitHub shows repositories first; company work has no repo, so it stays a short summary that points to the CV.

## Content rules the user has decided

- **Tradegene and CLS stay separate.** Keep each in its own bullet and never mix their details. The Tradegene work is backend (Hexagonal + CQRS MSA, Java/Spring Boot); the CLS payment system is ProFrame (C) / Oracle / XFrame. Portfolio MSA work appears only in the in-house crypto project line. The two implemented screens are described only as reusing the existing screen code structure. Otherwise this is not a front-end role.
- **Event Buffer.** Describe the "Window-based Event Buffer" only as designed, with no storage technology and no figures.
- **Seniority.** The README and the CV intro say "4년차" (three years and a bit of development). Application documents say "만 3년"; both describe the same fact.
- **Numbers.** Only include numbers the user can defend in an interview, and keep the README in sync with the CV. Allowed figures are the ones currently in the CV: reconciliation targets cut to about 2/3 (by count), CLS query 20 s to 3 s, 17 settlement currencies, about 20 screens, the 7-step topic chain, and about 10 dealers per customer. Do not add a figure the CV does not show, and do not add a measured-sounding percentage unless the user supplies a measured figure.
- **P&L query latency.** The README points to the CV instead of repeating the figures. If they are ever stated, give them stage by stage exactly as the CV does, never as one combined before/after number, because the stages were measured at different times and in different environments.
- **No background embellishment.** Do not add unsupported context for any project (for example the age of a legacy system or missing-alert claims).
- **Customers and the product.** Tradegene may be described (it is the company's public product, tradegene.co.kr). Never name customers and never add anything beyond what the CV already shows.
- **Data (custom) management.** The README carries one line about KRX order-book snapshots and per-second statistics stored in Redis/DB, matching the CV. Keep it at that level; do not expand it.
- **The personal blog link** was removed on purpose; do not add it back.
- **CV wins on conflicts**, except exact project periods taken from the project PDFs. The Modu LLM bootcamp is shown as a single project (the national-bond-market access-infrastructure document RAG, text only because the repo is private) plus one line under courses.
- **Team projects** state the user's own responsibilities rather than the whole project's: SOSOBUTSTRONG (inquiries Q&A, seller settlement, notices) and the two Codestates projects.
