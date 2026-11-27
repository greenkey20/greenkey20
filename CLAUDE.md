# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

The GitHub **profile README** (`greenkey20/greenkey20`, branch `main`). It tracks two files, `README.md` and this `CLAUDE.md`, and **both are public**. The README is written in Korean with shields.io badges: the intro lines use 합니다체, while the Experience and project sections use a noun-ending / "~함" style (명사형). Keep that split. There is no build, lint, or test tooling. **A push goes live immediately** at https://github.com/greenkey20, and the page is used as a recruiting reference link, so wrong claims are costly.

## Workflow

- Show the diff first. Commit and push only when the user asks (they have consistently reviewed edits before publishing).
- Another agent has edited the README on the remote before, so run `git pull --rebase` before pushing (commit first if the working tree is dirty).
- After publishing, check that every linked repo is public (`gh repo view <owner>/<repo> --json isPrivate -q .isPrivate`) and that external links resolve. `modu_llm5` is **private**, so it appears as text only, never as a link. `solved.ac` answers 403 to scripts; check it in a browser.
- Because this file is public, keep it free of private details: no customer names, no internal module or code names, no local private paths, no personal documents.

## Where the facts come from

The README summarizes material that lives elsewhere; do not invent or inflate anything.

- **Work experience**: the user's Notion CV (https://greenkey20.notion.site/eunyoung-kang) is the source of truth. It is JavaScript-rendered, so WebFetch and curl return nothing; read the exported `.md` the user provides, or the Notion connector if it is signed in.
- **Exact project periods**: the project overview PDFs the user keeps with their application materials (We Make Salad / SOSOBUTSTRONG 2022.3.2 ~ 2022.4.4, Alloc 2023.6.28 ~ 2023.8.6). Where no PDF gives a period, the CV wins and the month-level period stays.
- **Dates of degrees, certifications, and courses**: the user's official certificates, written to the day (`yyyy.m.d`) when the certificate shows it.
- **Project details**: the sibling repos under `~/Documents/Development/` (`inner-orbit`, `song-lingo`, `SOSOBUTSTRONG` (a fork of a team repo), `knou-key-project`). Verify claims against their code or READMEs before writing them.
- **Company code** (`project_if/`, the Tradegene product) may be read to verify claims, but no source code or internal details go into this README, and customers are never named.

## Content rules the user has decided

- **Role accuracy.** The Tradegene work is backend: Risk Management, Portfolio, and the algorithm signal (signal event log, rule signal) services plus their `_query` services (Hexagonal + CQRS MSA). Portfolio work was actually done in the in-house crypto project (performance, performance-detail, and position query APIs plus screen mock-ups); in the bank projects the user is only the nominal main owner with little development, so never list Portfolio as a bank-project responsibility. The user did implement two screens (transaction-info transfer and the P&L statement) by reusing the existing screen code structure; describe them only that way. Otherwise this is not a front-end role. The execution candles belong to a colleague, so never claim them. The CLS payment system is ProFrame (C) / Oracle, kept separate from the Java/Spring Boot work.
- **Event Buffer.** It was a design ("Window-based Event Buffer"): state it as designed, never as implemented, with no storage technology (not Redis) and no figures.
- **Seniority.** The README and the CV intro say "4년차" (three years and a bit of development). Application documents say "만 3년"; both describe the same fact.
- **Numbers.** Only include numbers the user can defend in an interview, and keep the README in sync with the CV. The earlier "about 80% memory reduction" and "35% shorter Phase 2" were never measured and were removed; do not add them back unless the user supplies a measured figure. Manual-work counts for CLS are not in the README either. The figures currently allowed are the ones in the CV: reconciliation targets cut to about 2/3 (by count), CLS query 20 s to 3 s, 17 settlement currencies, about 20 screens, the 7-step topic chain, about 10 dealers per customer, and the P&L query chain stated stage by stage (37 s, then 13 s after the index fix, then 19 s to 40 ms on the in-house dev server after clearing stale positions, with the 73만-row / 87% finding). Never merge the P&L figures into a single "37 s to 40 ms" claim: they were measured at different times and in different environments, and no final production figure exists.
- **No background embellishment.** Do not add unsupported context for CLS (for example the age of the legacy system or missing-alert claims).
- **Customers and the product.** Tradegene may be described (it is the company's public product, tradegene.co.kr). Never name customers and never add anything beyond what the CV already shows.
- **Data (custom) management.** The README carries one line about KRX order-book snapshots and per-second statistics stored in Redis/DB, matching the CV summary table. Keep it at that level; do not expand it.
- The personal blog link was removed on purpose; do not add it back.
- **CV wins on conflicts**, except exact project periods taken from the project PDFs (above). The Modu LLM bootcamp is shown as a single project (the national-bond-market access-infrastructure document RAG, text only because the repo is private) plus one line under courses.
- **Team projects** must state the user's own responsibilities rather than the whole project's: SOSOBUTSTRONG (inquiries Q&A, seller settlement, notices; Spring Security was not the user's work, so do not list it) and the two Codestates projects.
- **Section order is intentional**: intro and a one-line core stack badge row, backend design and operations (Inner Orbit, song-lingo, the RAG project, the Codestates team projects: the repos a visitor can actually open), a condensed Experience summary (a few lines per employer, details live in the CV), Web channel experience (Spring · JSP · jQuery/AJAX), development tools badges, awards, certifications and education, Also on GitHub, contact. GitHub shows repositories first; company work has no repo, so it stays a short summary that points to the CV. Keep each Tradegene and CLS item in its own bullet and never mix their details.
