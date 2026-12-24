# Jung's mythopoetic in Chapter 7: pass note (24 December 2026)

**Request.** Add Jung's notion of the mythopoetic to support the conspiracism claim, develop Chapter 7, revisit the open questions, and find connections that strengthen the core narrative. First establish how much was already done, by comparing Chapter 7 on the default branch with branch `Claude-Draft-10/2`, `book/notes/ADVERSARIAL-PASS_2026-10-07.md` and `design-log/INBOX.md`.

## What was already done

- **Default branch (`main`).** It holds only `README.md` (the initial commit). There is no Chapter 7 there to compare; the whole book lives on `Claude-Draft-10/2`, which is why this pass branches from it and the pull request targets it.
- **`Claude-Draft-10/2`.** Chapter 7 ("The Critique Is Ambient") had no Jung material and no use of myth, mythopoiesis or rumor. Jung appears only in Chapter 8 (containment, the trickster, the inferior function, the shadow, individuation). The only nearby idea was Chapter 4's phrase "ungoverned myth-making". None of the requested work had been done.
- **`ADVERSARIAL-PASS_2026-10-07.md`.** It records the weaknesses this pass works against: functional explanations accommodate any data (Proposition 5), convergence among thinkers chosen because they converge (Rule 3), and the copying alternative to form-constancy. Its "not repaired" list is unchanged except where noted below.
- **`design-log/INBOX.md`.** Not in the repository on any branch (`main`, `Claude-Draft-10/2`, `claude/elegant-brahmagupta-x0ud11`). Nothing from it could be compared. If it exists elsewhere, the author should point to it.

## What this pass adds

1. **Chapter 7, new section "As myth"** (a fifth vocabulary; the chapter's "four vocabularies" became five). Jung's *visionary rumor*: a story taken up because it gives form to a situation of collective danger. The saucer, the cabal and "the algorithm" are read as one production with three contents: each supplies an agent where the situation contains none a person can reach; whether the agent rescues, persecutes or merely wants is content. The section supplies what the critique is *for*, ties it to the discharge of Chapter 4 and the governor of Chapter 6, and adds one new prediction (assent should track felt strain more than knowledge).
2. **Chapter 6, form-constancy.** One paragraph after "Copying explains how the form travels. Function explains why it lands." Jung faced the same alternative (tradition and migration versus "autochthonous revival", CW 9i ¶262) and answered with inherited structures. The book declines that claim, says why (Jones, 2003; Myers, 2009), and keeps the narrower, testable claim, now with a cultural-evolution anchor (Stubbersfield et al., 2015).
3. **Apparatus.** Glossary: *Mythopoiesis*, *Visionary rumor*. Index terms for both. Appendix C: the form-constancy row updated, two rows added. Appendix D: a selection test (Proposition 6), a strain test (Proposition 18), and one sentence in the standing limit that the book has the form it diagnoses. Appendix E: two new † items. Works Cited: eight new entries; *Aion* relabeled 1959a (Chapter 8 citation updated to match).
4. **Tooling.** `audit_book.py` now reads a year with a letter suffix when there is no original-year slash ("Jung, 1959b"); before, it read that as "1959" and would have failed or, worse, matched the wrong entry. It also folds the two-word surname "Espírito Santo". Run on the unchanged `Claude-Draft-10/2` text, the revised audit still passes (70 entries, 70 citations), so the change hides nothing that was there.

## The form-only rule

The author's construct register narrows Jung's mythopoetic function to a claim about **form only**: no claim about content or about the reality of archetypes, and a later pass must not restore the content claim. Both new passages keep to it. Chapter 6 states and declines Jung's inheritance claim; Chapter 7 says the borrowing is limited to form. The register itself is not in this repository, so this note records the rule here.

## Sources and how each was checked

| Source | Used for | Checked how | Status |
|---|---|---|---|
| Jung (1959b), "A visionary rumour", *J. Analytical Psychology* 4(1), 5–19 | The visionary rumor; "a situation of collective distress or danger" | DOI resolved (OpenAlex); wording from the APA PsycInfo abstract, which quotes it | Quotation † until the printed page is read |
| Jung (1940/1968c), CW 9i ¶262, "The psychology of the child archetype" | "tradition and transmission by migration"; "autochthonous revival" | Quoted at length in Merchant (2021), read in full text through Wiley Scholar Gateway | Quotations †; page range of the essay not entered |
| Merchant (2021), *J. Analytical Psychology* 66(1) | Intermediary for CW 9i ¶262 and ¶153 | Full-text passage read; DOI resolved | Verified |
| Jones (2003), *J. Analytical Psychology* 48(5) | Jung's account of myth-making is inseparable from archetype theory; most psychologists unpersuaded; the "other need" alternative | Full-text passage read; DOI resolved | Verified |
| Myers (2009), *J. Analytical Psychology* 54(4) | The multi-storeyed-house dream traced to Breuer and Claparède | Conclusion read in full text; DOI resolved | Verified |
| Stubbersfield, Tehrani and Flynn (2015), *British J. Psychology* 106(2) | Content bias in retelling; no effect on choosing to read or pass on | Abstract and discussion read in full text; DOI resolved | Verified. Online June 2014; cited by issue year |
| Espírito Santo (2023), *Anthropology and Humanism* 48(2) | Jung set aside the reality of the objects; visitors cast as concerned for human welfare | Full-text passage read; DOI resolved | Verified |
| Tai and Sun (2011), *Sociology of Health & Illness* 33(5) | Jung's ordinary versus visionary rumor | Full-text passage read; DOI resolved | Verified |

None of the new DOIs is flagged as retracted in the Wiley records read. The full Crossref `updated-by` check was not possible this pass (api.crossref.org is blocked from this environment); run it with the next citation-verification pass.

**Not reached.** The printed *Flying Saucers* (CW 10) and CW 9i. archive.org and api.crossref.org are blocked here; the Wiley page for the 1959 article sits behind a human-verification check, which was not attempted. So every new Jung quotation carries †, and nothing is quoted from CW 10.

## Open questions revisited

- **Copying explains travel; function explains uptake** (Ideas Ledger; Appendix C "selection argument untested"). Partly met: content bias in transmission chains is now cited. Still open: whether the *agent-supplying form* is selected; Appendix D gives the selection test.
- **The book has the form of what it diagnoses** (Appendix D). Sharpened, not closed: the mythopoetic reading applies to the book, and only the conduct test separates holding it from repeating it.
- **Rule 3 (convergence is not evidence).** The Jung case is stated in the text as an illustration chosen because it fits.
- **Proposition 5's accommodation problem** (adversarial pass, question 4). Not repaired, and the new section could be read as widening it, because a rescuing and a persecuting agent both fit. The strain test in Appendix D is the counterweight: it can fail.
- **Jung CW 9i ¶472 (Chapter 8 †).** Still open. A 2006 *J. Analytical Psychology* article locates the trickster essay at ¶¶456–488, which is consistent with the locator, but the quoted sentence itself was not found in print.
- Unchanged: the coded-corpus check for Proposition 5, the comparative test of the American frame, the personal paragraph, and the other † and ‡ items.

## Leads found but not used

- Jung's trickster essay describes a soldier who cannot subject orders to ethical scrutiny (CW 9i ¶479, as cited in Rowland, 2006). A possible anchor for anonymous authority in Chapter 2 or 8.
- Jung, *The Undiscovered Self* (CW 10, ¶538, as quoted in a 2025 *J. Analytical Psychology* review): the mass man who "never thinks to ask who is paying for this paradise." Close to the book's answerability argument.
- Rumor research on recurring rumor forms under catastrophe (Prasad, 1935 and 1950, as cited in Tai and Sun, 2011): a possible second anchor for form-constancy.
- The later turn of the saucer story from rescuing visitors to government cover-up (for example Barkun on UFO conspiracism). It would show one content moving between the rescuing and concealing versions of the agent. Not checked; needs the printed source.
- Kalsched (2021, *J. Analytical Psychology*) on conspiracy theories as imagination "hijacked" by collective trauma. Clinical and Jungian; it leans on terms the book avoids, so it was not used.

## For the author

1. Keep the new section as a fifth vocabulary in Chapter 7, or move it to the end of Chapter 6 ("The algorithm and the cabal"), where the saucer-cabal-algorithm triple would sit beside Proposition 19.
2. Whether to keep the two Jung quotations while they are † or reduce them to paraphrase (‡) until the printed pages are in hand. The trickster paragraph raised the same question on 6 October.
3. Rebuild the PDF, EPUB and DOCX. This pass changed only `book/src/` and the master (no TeX here); the page count will move, so the spine width in `KDP-UPLOAD-CHECKLIST.md` (163 pages) needs re-checking.

### Author decisions, 2026-12-24

- Item 1: keep the section in Chapter 7. No change.
- Item 2: keep the two Jung quotations, still marked †, until the printed pages are in hand. No change.
- Where `design-log/INBOX.md` lives: the author is not sure. A Drive search for "INBOX" and "design-log" found margin-notes inbox files but no `design-log/INBOX.md`. The comparison with it stays undone.
