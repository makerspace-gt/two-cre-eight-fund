# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository purpose

This is not a software project — it's the working repository for a single funding application ("Förderantrag") by Makerspace Gütersloh e.V. to the Bürgerstiftung Gütersloh, for a project called "two-cre-eight" (a Bambu Lab H2D and Prusa CORE One acquisition). There is no code to build, lint, or test; the deliverable is the filled-out application in [Bürgerstiftung/Förderantrag.md](Bürgerstiftung/Förderantrag.md).

## Layout

- [Bürgerstiftung/Foerderrichtlinien_Antrag__2019.md](Bürgerstiftung/Foerderrichtlinien_Antrag__2019.md) — the funder's guidelines and the blank application template (`.docx` is the original scan). Defines what the Bürgerstiftung will/won't fund, and the required structure: Förderformular (17 numbered fields), Finanzierungskonzept (cost table), and a written project report (9 points: purpose, goals, timeline, beneficiaries, importance, success criteria, PR/press plan, budget, post-funding sustainability).
- [Bürgerstiftung/Förderantrag.md](Bürgerstiftung/Förderantrag.md) — the actual application being drafted, following the template's structure. When editing, keep field numbering and headings aligned with the guidelines document so the submission stays complete and in the funder's expected order.
- [Bürgerstiftung/Satzung_final_2025_nach_Kuratorium_HP.md](Bürgerstiftung/Satzung_final_2025_nach_Kuratorium_HP.md) / `.pdf` — the Bürgerstiftung's statutes (funder's own governing document, for reference only).
- `funds/` — a git submodule (`git@github.com:makerspace-gt/funds.git`) containing the club's archive of past funding applications, each itself a submodule (e.g. `macadamia-fund`, `lasercutter-fund`, `replikator-fund`). Its purpose, per `funds/CLAUDE.md`, is to give AI assistance a reference for the club's established writing style, structure, and phrasing when drafting new applications. Run `git submodule update --init --recursive` to populate it; `funds/update-submodules.sh` pulls all fund submodules to their latest remote state.

## Working conventions

- All application content is in German — match the formal, precise register used in [Bürgerstiftung/Förderantrag.md](Bürgerstiftung/Förderantrag.md) and the `funds/` archive when drafting or editing prose.
- When filling in narrative sections (project description, goals, target audience, timeline), check `funds/*/` for how prior successful applications phrased comparable sections before writing from scratch.
- The organization is a registered non-profit (gemeinnütziger e.V., § 52 AO) focused on open workshop access, education, and digital participation — frame project rationale in those terms, consistent with the funder's stated priorities in the Förderrichtlinien.
