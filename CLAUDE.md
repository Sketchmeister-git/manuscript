# CLAUDE.md

This repository holds two kinds of work. Follow the section for the folder you are working in.

- **`book/`**: *The Lion's Problem*, built into a KDP paperback. Rules: "The Lion's Problem (`book/`)" below.
- **The workspace folders** (`00_inbox/` to `90_archive/`, `scripts/`, `.claude/skills/`). Rules: "Workspace governance" below.

Inside `book/`, the book rules win wherever the two sections differ. In particular, the YAML frontmatter and file-naming standards in "Workspace governance" do not apply to `book/src/*.md` (the build assembles those files into the master, and its names are set in `book/build/book_config.py`), and corrections to the book are logged in `book/notes/CHANGELOG.md`.

## The Lion's Problem (`book/`)

*The Lion's Problem: Refusal, Anonymous Authority, and the Capacity to Build*: a philosophical manuscript built into a KDP paperback (6 × 9 in). `README.md` has the file map. This is a writing project with a small build pipeline, not a software project.

### Source rule

- **Edit `book/src/*.md` only.** Chapters are in reading order by filename prefix.
- `book/LP_KDP-Trade_*.md` (the master) is **generated**. `build_kdp.py` rewrites it from `src/` on every run, so edits made to it are lost. A hook blocks direct edits.
- Never edit `book/output/` (build artifacts) or `book/reference/primary/` (public-domain texts that verify the quotations). Hooks block both.
- `book/notes/` (pass report, changelog, incident log, ideas ledger, KDP checklist) is hand-written and safe to edit.

### Commands (run from the repo root)

```bash
python3 book/build/build_kdp.py --master   # reassemble the master from src/ (fast, stdlib only)
python3 book/build/audit_book.py           # citation sweep + quotation audit; exits 1 on failure
python3 book/build/build_kdp.py            # full interior PDF + layout checks (needs TeX; see below)
python3 book/build/build_cover.py          # covers (needs PyMuPDF and the interior PDF's page count)
python3 book/build/build_formats.py        # EPUB and Word (.docx) from the master (needs pandoc; run --master first)
```

A PostToolUse hook runs the first two after every edit to `book/src/`, `index_terms.py` or `audit_book.py`. A SessionStart hook installs XeLaTeX, makeindex, the fonts and PyMuPDF in cloud sessions. Locally you need pandoc, XeLaTeX (TeX Live), makeindex, TeX Gyre Pagella, DejaVu Serif and PyMuPDF.

### Conventions

- **† and ‡ mark unverified items.** The build strips them from the body above `<!-- MARKS-KEPT-BELOW -->` and keeps them in the appendix. Never delete that marker; `build_kdp.py` refuses to build without it.
- **A quotation without † must be word-for-word in a primary text.** Add each new one to `VERIFIED_QUOTATIONS` in `audit_book.py`. The audit checks every listed fragment against the primary texts **and against the master**, so changing or removing a listed quotation in `src/` fails it. **Known gap:** a quotation you do not list is never checked; list it, or re-check by hand (or with `quotation-integrity`).
- **Citations are APA 7.** The sweep fails on an in-text citation with no Works Cited entry (including an author with no entry at all) and on an entry that is never cited. It reads both "Surname, I. (Year)" and "Name. (Year)." entries. **Known limit:** a citation is recognised only in APA form ("Name, 2001" or "Name (2001)"); a name and year written any other way is invisible to it.
- New index terms go in `book/build/index_terms.py`. Title, author, trim, margins and the master's dated name live only in `book/build/book_config.py`.
- **Weaknesses go in `book/notes/`, not in the book.** An objection enters the text only once a strengthening has been found. Appendix D is the one place the book states its limits.
- Log each correction in `notes/CHANGELOG.md` with the error it replaces, and each problem in `notes/INCIDENT-LOG.md`.

### Skills to use for the next-pass queue

| Task | Skill |
|---|---|
| Reader stress test on the final proof | `document-reader-stress-test` |
| Retraction and editorial-notice check on every DOI | `citation-verification` (Scite `editorialNotices`) |
| Construct-overlap audit, Proposition 10 | `construct-overlap-audit` |
| Find further sources (the three gaps from the first pass are closed; see `notes/PASS-REPORT_2026-10-06.md`) | `literature-access`, `literature-review` |
| Attack the recorded weaknesses | `adversarial-pass` |
| Check verbatim quotations | `quotation-integrity` |
| Another KDP build or a new version | `self-published-book-pass` |
| Pre-upload gate | `publication-release-gate` |

### Open items

- `TODO(author)`: the 26 Sep 2026 "standing rulings" are cited in `notes/` (KDP rules checked as of that date; "weaknesses in notes, claims stated plainly in the book") but their text is not in this repo. Add it here so it is not re-derived each pass.
- **Spelling is American** (author ruling, 6 Oct 2026). Write new text in American spelling and punctuation. Verbatim quotations keep their source spelling (for example Jung's "saviour", Common's translation).
- Before upload: replace the placeholders for the real ISBN (`ISBN_PAPERBACK`, currently `xxx-xxx-xxxxx`), the author bio (`build_cover.py`), the personal paragraph and city in `src/01-message.md`, and re-check the KDP rules (`notes/KDP-UPLOAD-CHECKLIST.md`).

## Workspace governance

Applies to the workspace folders listed above, not to `book/`.

### Core Directives & Style
1. **Objective Stance**: Maintain an intellectually rigorous, non-apologetic, and direct tone. Never use conversational filler, hollow moralizing, or unearned superlatives.
2. **Differential Change Accounting**: When editing any chapter, draft, or outline, always prepend the output with an explicit change log detailing:
   - Specific sections and paragraphs modified.
   - Conceptual, theoretical, or stylistic rationale for each adjustment.
3. **Three-Register Methodological Separation**:
   - *Phenomenological*: Lived experience structured from within the lifeworld (descriptive, not explanatory).
   - *Psychoanalytic*: Unconscious defensive architectures, split ego dynamics, and compensatory idolatry (Fromm, Becker).
   - *Cognitive / Neurobiological*: Predictive processing, sensory gating, brainstem default responses (default passivity, moral distress).
   - *Rule of Transition*: Never borrow an adjacent register to lend unearned authority. Formulate phenomenological structures prior to metaphysical abstractions.

### Token Optimization & Context Stewardship
- **200k Token Lifecycle**:
  - `0k - 60k`: Prime drafting and deep dialectical synthesis.
  - `60k - 120k`: Active section drafting.
  - `120k - 160k`: Conclude chapter sprint; avoid importing new reference books.
  - `> 160k`: Mandatory checkpoint execution and session restart.
- **Reference Ingestion**: Ingest targeted Knowledge Items (tagged quotes with page citations) rather than whole PDFs.
- **Session Scoping**: Limit working chat context to 1–2 chapters at a time.

### File Naming & Frontmatter Standards
- Naming Convention: `[Project]_[Edition]_[Version]_[Descriptor]_[YYYY-MM-DD].[ext]`
  - Editions: `FULL` (Working treatise), `CORE` (Academic monograph), `ESSAY` (Platform/trade condensation).
- Mandatory YAML Frontmatter on all notes and drafts:
  ```yaml
  ---
  id: "YYYY-MM-DDTHH:mm:ss-05:00"
  title: "Chapter or Note Title"
  volume: "Vol I | Vol II | Vol III"
  edition: "FULL | CORE | ESSAY"
  version: "v4.0"
  status: "Working | Superseded | Canonical"
  created: "YYYY-MM-DDTHH:mm:ss-05:00"
  last_modified: "YYYY-MM-DDTHH:mm:ss-05:00"
  stratum: "Stratum C (Canonical Philosophical Manuscript)"
  tags: [manuscript, philosophy, phenomenology, whole-mind-health]
  aliases: []
  ---
  ```
