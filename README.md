# Building Books with AI: A Case Study
 
A small, hands-on study of how far AI can go in producing long-form, structured, practical books, using three books I created as test cases.
 
> **Status:** work in progress. Fill in the `TODO` fields with your own process details before publishing.
 
---
 
## Table of contents
 
1. [Goal of the study](#goal-of-the-study)
2. [The books](#the-books)
3. [Research questions](#research-questions)
4. [Workflow](#workflow)
5. [What worked](#what-worked)
6. [Problems and limitations](#problems-and-limitations)
7. [Quality checklist for AI-made books](#quality-checklist-for-ai-made-books)
8. [Ethics, accuracy and disclosure](#ethics-accuracy-and-disclosure)
9. [Repository structure](#repository-structure)
10. [License](#license)
 
---
 
## Goal of the study
 
To explore whether AI can help produce **useful, well-structured, trustworthy** books, not just large amounts of text, and to document where human judgment is still required.
 
The focus is on practical, reference-style books (career guides, technical handbooks), where accuracy, structure and usability matter more than literary style.
 
---
 
## The books
 
| # | Title | Topic | Length | Style |
|---|-------|-------|--------|-------|
| 1 | **The Road to Red Team** (Illustrated Edition, Expanded Appendix) | Cybersecurity career handbook: from IT support to Red Team operator | ~155 pages | Illustrated field guide with role atlas, certification strategy, job search, labs, budget, workbook and glossary |
| 2 | **Git, Everyday** | Terminal handbook for Git, GitHub and SSH | ~33 pages | Beginner tutorial with commands, exercises, a practical project and troubleshooting |
| 3 | **The Ultimate Tech Career Handbook** | Three career paths: Full Stack, Game Development, Cybersecurity | ~96 pages | Merged and generalized edition with project roadmaps and a certification atlas |
 
### How the books relate
 
- Book 3 is a **synthesis**: it combines material from earlier books (including Book 1 and a separate multi-path career book), reorganizes it into three paths and removes personal details.
- Book 2 is a **standalone technical tutorial** with a concrete project (a wallpaper gallery repo).
- Book 1 is the most **personalized and the longest**, built around a specific career situation.
 
> Book 1 was written around a personal profile. Personal details (identity, residence, family, finances) are intentionally **not reproduced** in this repository.
 
---
 
## Research questions
 
1. Can AI keep a **consistent structure** across 30 to 150+ pages?
2. How much **human verification** is needed for prices, exam details, laws and tool behavior that change over time?
3. Does **reusing and merging** existing books (as in Book 3) produce better or worse results than writing from scratch?
4. Which book types suit AI best: tutorials, reference material, strategy or personalized advice?
5. How can the books be designed so that **limitations are visible to the reader**?
 
---
 
## Workflow
 
> TODO: replace this section with your real process. Below is a template to edit.
 
1. **Define the audience and outcome.** Who is the reader, and what should they be able to do afterward?
2. **Create the outline.** Chapters, page budget, recurring page template.
3. **Draft chapter by chapter.** One topic per prompt or session, not the whole book at once.
4. **Add recurring elements.** For example: a *Readiness checkpoint*, *Takeaway*, *Mini exercise* or *Key idea* box on each page.
5. **Fact-check volatile information.** Prices, exam formats, legal and immigration rules, tool commands.
6. **Design and layout.** Illustrations, tables, diagrams, PDF navigation (clickable contents, bookmarks).
7. **Review as a reader.** Run the commands, follow the steps, check links.
8. **Publish with disclosures.** State what is estimated, what was verified and what may be outdated.
 
Tools used: `TODO` (AI model(s), layout/PDF tooling, image generation, etc.)
Prompting approach: `TODO` (example prompts, iteration count, human edit time)
 
---
 
## What worked
 
Observed across the three books:
 
- **Strong, repeatable page templates.** Every page follows a predictable pattern (title, short intro, content blocks, closing box). This makes long books easy to scan and print.
- **Built-in learning loops.** Checkpoints, mastery tests, mini exercises and worksheets turn passive reading into practice.
- **Safety and scope framing.** The security books repeatedly stress authorization, scope, isolated labs and synthetic data.
- **Honest caveats.** Several pages label figures as illustrative estimates, subjective difficulty ratings or items needing verification.
- **Practical technical tutorials.** The Git book includes warnings next to destructive commands, recovery paths and a troubleshooting guide.
- **Reuse across books.** Shared foundations (Git, Python, networking, portfolio evidence) carried over into the multi-path handbook.
 
---
 
## Problems and limitations
 
Things to look for, and fix, when AI generates or assembles a long book:
 
- **Perishable facts.** Prices, exam names and providers, pricing models and job-market examples change. The books themselves note that figures are planning estimates and must be rechecked.
- **Templated repetition.** Some sections (for example, role pages or certification entries) reuse near-identical wording and closing boxes, which can feel padded.
- **Rendering and typography artifacts.** For example, stray characters such as `ATT&CK;` appear in some places.
- **Inconsistent numbering.** Section numbers mix formats (`04.1`, `04.04`, `06.6`), which suggests partially automated assembly.
- **Duplicated entries across sections.** In the multi-path book, some certification entries appear under more than one path.
- **Different rating scales between books.** The same certification can have different difficulty scores depending on the scale used (1 to 10 in one book, 1 to 5 in another). Scales should be unified or clearly labeled.
- **Estimates that look authoritative.** Salary bands, study hours and difficulty scores are editorial estimates. Presentation can make them feel like measured data.
- **Personalization vs. generality.** A book written around one person's situation is not automatically useful to others, and it carries privacy risk.
- **Legal and immigration topics.** These need official sources and professional advice; AI summaries are not a substitute.
 
---
 
## Quality checklist for AI-made books
 
- [ ] Every command, code sample and tool option has been **run and tested**
- [ ] Prices, dates, exam rules and policies are **checked against official sources** and dated
- [ ] Estimates are **labeled as estimates**, with the basis explained
- [ ] Numbering, terminology and rating scales are **consistent**
- [ ] No **duplicated or contradictory** sections after merging
- [ ] Links open and point to the intended destination
- [ ] No **personal or sensitive data** (names, documents, status, finances, private keys, tokens)
- [ ] Safety framing for risky topics (authorization, isolated labs, destructive commands)
- [ ] A **limitations and verification** section is included
- [ ] AI involvement is **disclosed** to readers
- [ ] A human has read the full book end to end as a reader would
 
---
 
## Ethics, accuracy and disclosure
 
- These books are **educational**, not professional, legal, immigration or financial advice.
- Salary, price and difficulty figures are planning estimates unless a source is cited.
- Security content is intended for **authorized, legal practice** only (own systems, isolated labs, training platforms).
- Certification names, logos and provider material belong to their owners; the books use original illustrations and link to official pages.
- Readers should verify anything time-sensitive with the provider or authority before spending money or making life decisions.
 
---
 
## Repository structure
 
```text
.
├── README.md
├── books/
│   ├── the-road-to-red-team.pdf
│   ├── git-everyday.pdf
│   └── ultimate-tech-career-handbook.pdf
├── notes/
│   ├── workflow.md          # process, prompts, iterations
│   ├── fact-check-log.md    # what was verified, when, against which source
│   └── lessons-learned.md
└── LICENSE
```
 
> TODO: adjust to match what you actually publish. Consider whether each PDF should be public, and remove personal details first.
 
---
 
## License
 
TODO: choose a license (for example CC BY-NC 4.0 for the books and MIT for any code or scripts).
 
Third-party names and trademarks remain the property of their respective owners.
 
