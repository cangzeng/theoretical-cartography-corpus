# ANCHORING.md — how a register row points at this repository

Every row citing this corpus uses one form:

```text
theoretical-cartography-corpus/<file>@<40-hex-commit-sha>:"<quote-prefix>"
```

Rules:

1. **The sha is a commit, not a branch.** `main` moves; a citation must not. If the file changes
   later, old rows keep their old sha and stay true.
2. **Quote-prefix, not line number.** Line numbers rot on the first edit; a short verbatim prefix
   (ten to twenty characters) survives and is greppable.
3. **Cross-volume references carry the volume number:** `V1:OP1`, `V2:OP3`, `V3:P3-1`, `V4:P4-5`,
   `V5:P5-2`, `V6:Q9`. The numbers are the series' own volume labels, not this repository's
   ordering — a bare `OP1` is ambiguous the moment a second volume contributes one.
4. **Two forms, one direction of strengthening.** The question anchor points at
   `QUESTIONS.md` / `AGENT-FACING.md`. A row may add a second, volume-level anchor of the form
   `attachments/<volume file>@<sha>:"<quote-prefix>"`, with the volume number preserved.
   Adding is allowed; replacing the weaker anchor with a stronger one is allowed; silently
   dropping an anchor is not. `MANIFEST.txt` binds each attached file to its sha256.
5. **A row that cites nothing is not citing this repository.** Empty `source_anchor` is a
   registration defect, not a stylistic choice.
6. **PDF quotes must be literal substrings of the extracted text.** The series owner's standing
   rule: rows anchor the English PDFs' literal substrings; an outline (大纲) summary is not a
   citable object. Hyphenation across line breaks (e.g. `estab-\nlished`) breaks literal
   matching — pick a shorter quote that does not cross a hyphenation point.

## Known weakness, stated

An anchor into `QUESTIONS.md` proves the *question* is filed here. It does not prove the question
is the volume's own open item — that claim rests on the mining pass and on `translation_debt`
inside each row. This corpus points at the exact PDF by sha256, but not at a page: the
quote-prefix is the locator. The difference is recorded rather than smoothed over.
