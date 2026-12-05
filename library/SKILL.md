---
name: library
description: Claim-centric research library for managing papers, extracting claims, verifying citations, and semantic search. Use when user says "/library" followed by a command (status, cite, search, find, rebuild, audit, verify, add, add-book).
trigger: /library
---

# Library

## Important

Follow these rules strictly.

- Never modify claim files, metadata files, or index databases directly. All mutations go through `src/library.py` functions.
- Never skip HITL review steps. When extracting claims (`/library add`) or verifying (`/library verify`), always present results and wait for user confirmation before finalizing.
- Always run commands from the library system directory (see Paths below).
- Always use `uv run python` to run Python commands.
- When presenting results, put the most important information first. Evidence and metadata come after.

## Paths

Two paths define where the library lives. Every command in this skill uses them.

| Name | Path | What |
|---|---|---|
| `LIBRARY_ROOT` | `/home/simon/dev/library` | Where papers, claims, gates live |
| `LIBRARY_SYSTEM` | `/home/simon/dev/library/library_system` | Where the Python code lives |

To change the library's location, update these two paths. Nothing else in this file needs to change.

In code blocks below, `$LIBRARY_ROOT` and `$LIBRARY_SYSTEM` are placeholders — substitute the paths from this table when running commands.

One naming trap: a relation's id is the field `id` in the claims files (`papers/_claims/*.json`) and the column `relation_id` in the search index. Query each with its own name.

## Activation

When the user invokes `/library` without a command, load context and present status:

```bash
cd $LIBRARY_SYSTEM && uv run python -c "
import json
from src.library import context_block, get_config
config = get_config()
print(context_block(config))
"
```

Present the output and list available commands.

## Commands

### `/library status`

Show library statistics.

```bash
cd $LIBRARY_SYSTEM && uv run python -c "
import json
from src.library import status, get_config
config = get_config()
result = status(config)
print(json.dumps(result, indent=2))
"
```

Present as a clean summary:
- Paper count, claim count, relation count
- Extraction coverage percentage
- Whether the search index exists
- Recent additions (last 10)

### `/library cite <paper_id>`

Generate a BibTeX citation.

```bash
cd $LIBRARY_SYSTEM && uv run python -c "
from src.library import cite, get_config
config = get_config()
print(cite('PAPER_ID', config))
"
```

Output the BibTeX entry in a code block.

### `/library search <query>`

Semantic search across all indexed content. **First write the user's query, exactly as given, to `/tmp/library_query.txt` with the Write tool** (not with a shell command); the command reads it from there, so apostrophes, quotes, `$` and line breaks are passed unchanged (GitHub #101). Never paste user text into a command. The same applies to `/library find` (write the claim text to `/tmp/library_query.txt`) and `/library verify` (write the claim text to `/tmp/library_claim.txt`, and in Step 3 the verdict JSON to `/tmp/library_verdict.json`). Omit `--k` to use the configured default. An error comes back as `{"error": ...}`.

```bash
cd $LIBRARY_SYSTEM && uv run python -m src.text_cli search --text-file /tmp/library_query.txt --k K
```

Default k=20. Present results as a ranked list with:
- Score and retrieval method
- Text snippet
- Source paper
- Provenance level

Note: First search in a session loads the embedding model (~30-60 seconds).

### `/library find <claim_text>`

Find supporting or contradicting claims for a specific assertion.

```bash
cd $LIBRARY_SYSTEM && uv run python -m src.text_cli find --text-file /tmp/library_query.txt --k K
```

Like search but restricted to claims with graph expansion. Present results emphasizing:
- Whether claims support or contradict the query
- Provenance level and source paper
- Relation paths if any

### `/library rebuild`

Rebuild the search index from all metadata and claims.

```bash
cd $LIBRARY_SYSTEM && uv run python -c "
import json
from src.library import library_rebuild, get_config
config = get_config()
result = library_rebuild(config)
print(json.dumps(result, indent=2))
"
```

This loads the embedding model and processes all papers. Report:
- Papers, claims, relations, and chunks indexed
- Embeddings generated
- Duration
- Any errors

### `/library audit <paper_id>`

Deep audit of a single paper's claims and references.

```bash
cd $LIBRARY_SYSTEM && uv run python -c "
import json
from src.library import audit, get_config
config = get_config()
result = audit('PAPER_ID', config)
print(json.dumps(result, indent=2))
"
```

Present:
- Paper metadata
- All extracted claims with provenance
- Incoming references from other papers' claims

### `/library verify <claim_text> [--paper <paper_id>]`

Verify a claim against its cited source. Two modes:

**Targeted mode** (paper_id provided): Verify against a specific paper.

**Scan mode** (no paper_id): Search for relevant papers and verify against top candidates.

#### Targeted Verification

This is a multi-step process. Claude acts as the LLM for verification.

**Step 1: Prepare evidence**

```bash
cd $LIBRARY_SYSTEM && uv run python -m src.text_cli verify-prepare PAPER_ID --text-file /tmp/library_claim.txt
```

**Step 2: Read the system prompt and user prompt from the output. Produce a verification verdict.**

Read the evidence carefully. Use the `verification_result` tool schema to structure your verdict:

- `verdict`: one of `supported`, `partially_supported`, `not_supported`, `contradicted`, `insufficient_evidence`
- `evidence`: list of evidence passages with location, provenance_level, and relevance
- `drift_type` (optional): if the claim drifts from the source, classify as `scope_narrowing`, `qualification_dropping`, `conclusion_strengthening`, `context_shifting`, or `misattribution`
- `drift_explanation` (optional): explain the drift

**Step 3: Finalize with calibrated confidence**

```bash
cd $LIBRARY_SYSTEM && uv run python -m src.text_cli verify-finalize PAPER_ID PATH_USED --text-file /tmp/library_claim.txt --verdict-file /tmp/library_verdict.json
```

Present the final result:
- Verdict with calibrated confidence
- Evidence passages
- Drift analysis if detected

#### Scan Mode

When no paper_id is provided:

1. Run `/library find` with the claim text
2. Identify the top 1-3 candidate source papers
3. Run targeted verification for each
4. Present comparative results

**Token cost estimate:** ~7-13K tokens per targeted verification. Scan mode multiplies by number of papers checked.

### `/library add <pdf_path>`

Add a new paper to the library. This is a multi-phase HITL workflow.

**Token cost estimate:** ~20-60K tokens depending on paper length.

#### Phase 1: Prepare

**Naming convention (ADR-019):** PDFs in `papers/` use `<FirstAuthorSurname><Year>_<ShortTitle>.pdf`.

- `FirstAuthorSurname`: last name of first author, no accents, capitalized
- `Year`: four-digit publication year
- `ShortTitle`: 2-5 word descriptive title, CamelCase

Examples: `Gneiting2007_StrictlyProperScoringRules.pdf`, `Giacomini2006_TestsConditionalPredictiveAbility.pdf`

Before calling `add_prepare`, rename the PDF to the convention-compliant name (in place, wherever it sits — e.g. `incoming/`). `add_prepare` automatically moves it into `papers/`. It will fail if a PDF with that name already exists in `papers/`.

**Run add_prepare** with the PDF path (can be anywhere — `incoming/`, a download folder, etc.).

```bash
cd $LIBRARY_SYSTEM && uv run python -c "
import json
from src.library import add_prepare, get_config
config = get_config()
result = add_prepare('PDF_PATH', config)
print(json.dumps(result, indent=2, ensure_ascii=False))
"
```

Present to the user:
- Paper ID and metadata (title, authors, year)
- Whether metadata was found or generated
- Text length and estimated token cost
- Every entry in `warnings`, word for word (they are stored in the paper's metadata as `text_warnings`, and computed again from the stored text by `add_build_prompt` and `add_key_passages`). These are problems with the text layer (operator signs replaced by other characters, GitHub issue 43) or with the page layout (two printed pages per PDF sheet). If `add_prepare` stops at the venue gate, its error message carries the same warnings: show them too. Act on each warning as it says. A text-layer warning means reading every number, sign and equation in the claims from the rendered PDF pages, not from the extracted text. A two-page-spread warning means checking every page citation (claims and key passages) against the rendered sheet and citing the printed page of the half where the text sits. The locator gate does not judge printed pages on such a PDF: it returns DEGRADED for any page citation of text it finds, so the check against the rendered sheet is yours alone.

**Token warning gate:** If `estimated_tokens` > 30000, warn the user:
> "This paper is ~{estimated_tokens} tokens. Extraction will use a significant portion of conversation context. Proceed?"

Wait for user confirmation before continuing.

If metadata was generated (not from existing sidecar), ask the user to confirm or correct the title, authors, and year before proceeding. If the paper_id needs correcting (wrong name, typo), use `add_confirm_metadata` with `new_paper_id` to rename the paper's files (if a step fails, the files already moved are put back):

```bash
cd $LIBRARY_SYSTEM && uv run python -c "
from src.library import add_confirm_metadata, get_config
config = get_config()
result = add_confirm_metadata('OLD_PAPER_ID', 'TITLE', ['AUTHOR1', 'AUTHOR2'], YEAR, new_paper_id='NEW_PAPER_ID', config=config)
print(result)
"
```

This renames the meta sidecar, extracted text, and PDF. Rename before building the prompt: the rename is refused once the paper has a claims file, corrections or a prompt record (they would be left behind under the old id), and when the new id already belongs to another paper. If a paper with claims has the wrong id, report it to the user; do not rename files by hand. A paper already in the search index keeps its old id there until the next `/library rebuild`.

#### Phase 2: Build extraction prompt

```bash
cd $LIBRARY_SYSTEM && uv run python -c "
import json
from src.library import add_build_prompt, get_config
config = get_config()
result = add_build_prompt('PAPER_ID', config)
print('WARNINGS:', json.dumps(result['warnings'], indent=2))
print('BUILT_ID:', result['built_id'])
print(json.dumps({k: v for k, v in result.items() if k not in ('tools', 'warnings', 'built_id')}, indent=2, default=str))
"
```

**Show every entry under WARNINGS to the user, and keep BUILT_ID: pass it to `add_finalize` as `build_id`** (GitHub #224). **Check the result's `result_ledger` field.** If `true` (config `extraction.result_ledger`, on since 2026-12-04, #265, library PR #304), write the result ledger the guidelines describe to `ledger_path` before writing any claim; `add_validate` warns when it is missing or older than the build. **Check the result's `chunked` field.** If `false`, this is a standard single-pass extraction. If `true`, follow the chunked workflow below.

**Standard (single-pass) extraction:**

Read the system prompt and user prompt. Follow the extraction guidelines. Extract claims using the `extract_claims` tool schema:

- `claims`: list of claims, each with `text`, `type` (question/claim/evidence), `confidence` (proven/argued/empirical/conjectured), `provenance_level` (quote/passage/paper), optional `provenance_detail`, and a required `anchor`
- `anchor` (required since 2026-11-27, GitHub #94): one sentence or short span, 20–400 characters, copied exactly from the extracted text (the paper text in the prompt, not the PDF and not retyped), that the claim rests on. Prefer a prose sentence: formulas rarely match the stored text. Keep its qualifiers, numbers and citations. `add_validate` warns about a missing or non-verbatim anchor; `add_finalize` refuses the whole batch until every claim's anchor is found in the paper text (papers without stored text are exempt). Fix the anchor, do not drop the claim.
- `relations`: list of relations between claims, each with `source_claim_index`, `target_claim_ref`, `relation_type` (supports/contradicts/extends/contextualizes), and `confidence`

Extract 3-8 claims per paper. Stay close to the paper's language. Propose cross-paper relations when existing claims are provided.

**Provenance formatting:** In `provenance_detail`, single quotes delimit verbatim text from the paper. When referencing a section by name, use parentheses instead: write `Section 3.2 (Combinatorial generalization)` not `Section 'Combinatorial generalization'`. The integrity checker verifies single-quoted text against the extracted text — section titles in single quotes trigger false warnings.

**Chunked extraction (large documents >400K chars):**

The result contains `"chunked": true` and a `"chunks"` list. Each chunk has its own `system_prompt`, `user_prompt`, and `tools`. Process each chunk sequentially:

1. For each chunk (in order), read its `system_prompt` and `user_prompt`. Extract claims from that chunk only - do not re-extract claims from the abstract unless the chunk materially extends it.
2. Collect raw extraction outputs from all chunks.
3. After all chunks are processed, run deduplication:

```bash
cd $LIBRARY_SYSTEM && uv run python -c "
import json
from src.extraction import deduplicate_proposals
from src.schema import ClaimProposal
claims = [ClaimProposal(**c) for c in ALL_CLAIMS_JSON]
unique, duplicate_pairs = deduplicate_proposals(claims, threshold=0.85)
print(json.dumps({
    'unique_claims': [c.model_dump() for c in unique],
    'duplicate_pairs': duplicate_pairs,
}, indent=2))
"
```

4. If duplicate pairs are found, present them side by side for the user to resolve (keep one, merge, or discard).
5. Proceed to Phase 3 with the deduplicated claims as a single combined extraction.

#### Phase 3: Validate extraction

```bash
cd $LIBRARY_SYSTEM && uv run python -c "
import json
from src.library import add_validate, get_config
config = get_config()
raw_output = RAW_EXTRACTION_JSON
result = add_validate('PAPER_ID', raw_output, config)
print(json.dumps(result, indent=2))
"
```

**Pre-submission self-check (run before presenting to user):**

1. **Relations — "extends" gate:** For each relation typed "extends," state what mathematical or conceptual apparatus the source paper adds beyond the target. If you cannot, change to "contextualizes."
2. **Confidence — provenance gate:** For each claim with confidence "proven," confirm the proof appears in this paper, not cited from another. If cited, change to "argued."
3. **Completeness — boundary check:** For each theorem or positive construction captured, check whether the paper states an impossibility or failure condition. If yes, consider whether it warrants a separate claim or passage.
4. **Formulas — OCR verification:** Any formula extracted from OCR text must be spot-checked (plug in a small case, check dimensions, verify coefficients). OCR reliably drops superscripts, subscript nesting, and fraction structure.
5. **Numbers — source verification:** Any specific count or number stated in a claim must appear in THIS paper. If the paper doesn't state the number, use approximate language ("over 30") rather than a precise count. When a number is flagged for review, verify the correction against this paper's own tables and text only — do not import values from other papers' tables. A confident wrong correction is worse than the original uncertainty.
6. **Relations — rationale verification:** For each cross-paper relation, verify that every technique or vocabulary the rationale attributes to the target paper actually appears in that paper. If the rationale names a method, term, or comparison the target paper doesn't contain, rewrite the rationale to state only what both papers actually say. Prefer contrast ("both constrain σ(W) via independent mechanisms") over derivation ("applies X's technique").
7. **Section-coverage check:** Run `check_section_coverage` to identify sections with no claim content. Review each unmapped section and decide whether it warrants a claim. Pay special attention to unmapped sections that contain enumerated items (technique N of M), boundary conditions, or definitional content that bridges claimed sections. Boundary-condition sections use varied titles — flag as HIGH-PRIORITY unmapped any section matching: "taking it too far", "when is X OK", "limitations", "caveats", "exceptions", "not always", "how far", "danger of". These sections typically qualify a claim already in the set. Sections flagged as "locator-only" are claims whose locator spans the section but whose text carries none of its content — verify whether the claim actually represents that section or just overlaps by locator range. **Adequacy threshold for unmapped sections:** an unmapped section is a coverage gap only if (a) its content is not derivable from a claimed section and (b) someone would cite the paper specifically for that content.

```bash
cd $LIBRARY_SYSTEM && uv run python -c "
import json
from src.library import check_section_coverage, get_config
config = get_config()
claims = PROPOSED_CLAIMS_LIST
result = check_section_coverage('PAPER_ID', claims, config)
print(json.dumps(result, indent=2))
"
```

Not every unmapped section needs a claim — example sections, supporting illustrations, and minor subsections may be intentionally uncovered. But the check ensures the decision is explicit, not accidental.

Present validated proposals to the user:
- Each claim with type, confidence, and provenance
- Each relation with source, target, and type
- Any validation warnings

**HITL checkpoint:** Ask the user to review:
- Accept all, reject some, or edit specific claims
- For each edit, track the original proposal and changes

Wait for user response. Do not finalize without explicit approval.

#### Phase 4: Finalize

Collect the user's decisions:
- `accepted_claims`: list of claim dicts (may include user edits)
- `accepted_relations`: list of relation dicts
- `corrections`: list of correction entries (edits, rejections) or null
- `hitl_log` (required, GitHub #95; at least one accepted/edited decision per accepted claim, no repeated `proposal_index`): one entry per proposed claim the user reviewed, `{"proposal_index": i, "action": "accepted" | "edited" | "rejected", "field_changes": [...]}`

`add_finalize` takes the prompt hash and extraction span from the record `add_build_prompt` wrote (`papers/_prompt_records/PAPER_ID.json`); it refuses a new extraction when that record or the `hitl_log` is missing, before any claim ID is taken. Each record serves one finalize, including one where every proposal was rejected: a re-extraction needs `add_build_prompt` again. Show every entry in the `warnings` of `add_build_prompt` and of `add_finalize`: a build that replaces an unused record means claims extracted from the earlier build must not be finalized with the new one. `append=True` is exempt and keeps the extraction's stored hash, span, model, author and date (appended claims carry their own author and date); it refuses a `prompt_hash`, `extraction_span`, `model_used` or `hitl_log`, and it refuses a paper with no claims file or with 0 claims (use a plain finalize or `replace=True`). Pass `extracted_by` to label only the appended claims. The result's `claims_stored` is the file's total; `claims_added` and `claim_ids` are what this call added. The record also carries `prompt_template_hash` (the prompt version: the same for every paper built from the same prompt files and prompt layout) and `skill_hash` (this skill file, whose extraction rules you follow); finalize stores both, so extractions can be compared by version (GitHub #15).

```bash
cd $LIBRARY_SYSTEM && uv run python -c "
import json
from src.library import add_finalize, get_config
config = get_config()
accepted_claims = ACCEPTED_CLAIMS_JSON
accepted_relations = ACCEPTED_RELATIONS_JSON
corrections = CORRECTIONS_JSON_OR_NULL
hitl_log = HITL_LOG_JSON
result = add_finalize('PAPER_ID', accepted_claims, accepted_relations, corrections, config, hitl_log=hitl_log, build_id='BUILT_ID')
print(json.dumps(result, indent=2))
"
```

**Appending claims to an existing paper:** If the paper already has claims (e.g., adding a claim after an opponent audit), pass `append=True` to preserve existing claims:

```bash
cd $LIBRARY_SYSTEM && uv run python -c "
import json
from src.library import add_finalize, get_config
config = get_config()
accepted_claims = NEW_CLAIMS_JSON
accepted_relations = NEW_RELATIONS_JSON
corrections = CORRECTIONS_JSON_OR_NULL
result = add_finalize('PAPER_ID', accepted_claims, accepted_relations, corrections, config, append=True)
print(json.dumps(result, indent=2))
"
```

If the paper already has a claims file, `add_finalize` refuses unless you pass `append=True` (keep its claims and add these) or `replace=True` (GitHub #17). To fix one claim, use `claim_update`: it keeps the claim's id. `replace=True` is a full re-extraction: every claim gets a new id, so correction records that name the old ids point at nothing. The paper's claims, its relations (including those to other papers) and its extraction record are replaced: propose the relations again. The old extraction is archived in the file under `replaced_extractions` (its record and notes, its review log, and the ids of the deleted claims and relations), and the result lists them as `replaced_claim_ids` and `replaced_relation_ids`. Tags and in-file notes are kept. Ask the user before passing it. It is refused with no claims, and refused while relations in other papers name this paper's claims (the error lists them).

Report:
- Claims stored (with assigned IDs)
- Relations stored
- Corrections stored
- BibTeX entry
- Citation key: show the auto-generated default key (e.g., `bessac2021`) from the result's `citation_key` field

**Citation key check:** The result includes `citation_key` (the generated default) and `citation_keys` (the full list on the sidecar). Show the default key and ask: "This paper is registered with citation key `<key>`. If you use a different key in your `.bib` files (e.g., `bessac2021forecast`), tell me and I'll add it as an alias." If the user provides aliases, save them:

```bash
cd $LIBRARY_SYSTEM && uv run python -c "
from src.library import get_config, update_metadata
config = get_config()
def add_aliases(meta):
    for key in ['ALIAS1', 'ALIAS2']:
        if key not in meta.citation_keys:
            meta.citation_keys.append(key)
meta = update_metadata('PAPER_ID', config, add_aliases)  # under the paper's metadata lock
print(f'Citation keys: {meta.citation_keys}')
"
```

**If the ID counter is broken** (an error naming `src.library.repair_counter`): run `uv run python -c "from src.library import repair_counter, get_config; print(repair_counter(get_config()))"` from `library_system/`, report the result to Simon, then retry. It rebuilds `_counter.json` from every id the store still names and keeps a copy of the old file. Never edit `_counter.json` by hand (GitHub #242).

**Corpus integrity gate (automatic since 2026-11-27, GitHub #95):** before writing anything, `add_finalize` runs the Rust integrity checker on a staged copy of the claims store with this paper's new file in it (no dangling relation targets, no duplicate claim or relation IDs, counter consistency, required fields). The result is returned as `integrity`:
- `passed`: proceed.
- New failures caused by this paper: `add_finalize` raises `ValueError` "would break corpus integrity (nothing was written)". Fix the listed problems and finalize again; no IDs were used.
- `failed_elsewhere`: the store already fails the check for other papers; this paper was written and is not the cause. **Report the `warning` to the user** and file an issue for the listed failures.
- Checker not built: `add_finalize` raises `RuntimeError`. Build it (`cd $LIBRARY_ROOT/gates && cargo build --release`). Only if the user agrees, pass `require_integrity_check=False`.
- The checker could not check the store (it could not start, stopped, timed out, or the store has an unreadable `.json`): `add_finalize` raises `RuntimeError` "could not check the store" with the cause (GitHub #203). Fix the cause and finalize again. Only if the user agrees, pass `require_integrity_check=False`; the result then has status `not_run` and a `warning`: **report the warning to the user**.
- `quote_warnings` in the result lists this paper's quotes that the checker did not find in its text (advisory). Show each to the user and check the quote against the PDF.

To run the full checker by hand (it also reports advisory quote warnings):

```bash
cd $LIBRARY_ROOT && ./gates/target/release/check-integrity papers/_claims
```

The checker also reports **advisory provenance warnings** — quotes in `provenance_detail` that don't match the extracted text. If the newly added paper produces any warnings, investigate before proceeding: check whether the quote appears in the extracted text (re-extract with `pdftotext` if needed), whether the provenance_level is "passage" (paraphrases at passage level are expected), or whether math notation caused the mismatch. A warning on a new paper is a signal — most are harmless, but a fabricated quote would appear here too.

If clean ("hard checks passed"): proceed.

After finalization, update the search index incrementally:

```bash
cd $LIBRARY_SYSTEM && uv run python -c "
import json
from src.library import library_index_add, get_config
config = get_config()
result = library_index_add(['PAPER_ID'], config)
print(json.dumps(result, indent=2))
"
```

Show every entry in `warnings`, word for word. A "relation not indexed" warning means a relation in this paper's claims file was refused (usually its target claim is not indexed yet): index the target's paper first, then re-run `library_index_add` for this paper. A "relation from another paper removed from the index" warning means a relation in another paper's file points at a claim that no longer exists: retarget or remove it in that file.

This takes ~6-10 seconds per paper vs ~55 minutes for a full rebuild. Use `/library rebuild` only for first-time index creation or after schema changes.

#### Phase 5: Opponent Audit (required)

After claims are finalized, send the paper to the opponent for falsification audit. This is a **mandatory gate** — do not skip it and do not proceed to Phase 6 without it. The opponent audits claims, not key passages — key passages come after.

**Step 1: Check opponent availability**

Run `ListAgents` and look for a session named `opponent-3a` (or any session with "opponent" in the name).

- **If found:** proceed to Step 2.
- **If not found:** **STOP.** Tell the user: "No opponent session is available. The opponent audit is a required step. Should I proceed without it, or do you want to start an opponent session first?" Do not proceed until the user explicitly answers. If the user says proceed without, log in the quality register that this paper was extracted without opponent audit.

**Step 2: Send for audit**

Send the opponent the paper ID(s) and ask it to run `/falsify` on each paper's claims. Include:
- Paper ID(s)
- Claim ID ranges
- Key passage count
- Relation count
- Any domain-specific focus areas (e.g., "this is from our domain" for VIEWS/conflict papers)

Use `notify_when_idle: true` to get notified when the opponent finishes.

**Step 3: Integrate findings**

When the opponent returns findings:
- Review each finding against the extracted text
- Apply fixes for confirmed hard/soft falsifications: `claim_update` (`/library edit`) for an existing claim, which keeps its id; `add_finalize` with `append=True` only for claims the extraction missed; `/library relate` for a missed relation. There is no route yet to change or remove a relation or remove a claim in place (GitHub #195); park such a fix for the user
- Track findings for the quality register update in Phase 7

If extracting a batch of papers, send all papers in the batch to the opponent together — do not send one-at-a-time.

#### Phase 6: Key Passages

After the opponent audit is complete, identify the paper's key quotable passages. Key passages are complementary to claims: claims capture what the paper asserts (epistemic), key passages capture how the paper formulates important concepts (definitional, methodological, characterizing).

**Selection heuristics (follow in order):**

1. **Contributions first.** Identify 3-5 things you would cite this paper for that you couldn't cite from a textbook. Start from the results/methods/discussion sections, not the introduction.
2. **Title check.** If the paper is called "Decomposition of X" and no passage mentions the decomposition, you are missing the paper's central contribution.
3. **Quote over paraphrase.** Default to verbatim text from the paper with exact location (section, equation, page). When the original is too notation-heavy to stand alone, paraphrase minimally and flag it. Never introduce terminology the paper does not use.
4. **Definitions are secondary.** Include definitional passages only when this paper gives the canonical or most-cited formulation. If the definition appears in every textbook on the topic, it is not a key passage for this paper.

**Procedure:**

1. Present proposed key passages to the user as a table: label, passage text, location.
2. Wait for user review. The user may accept, edit, reject, or add passages.
3. After approval, store them with `add_key_passages` (GitHub #95). If the paper's stored text has warnings (broken signs, two printed pages per sheet), it refuses until you have checked every passage's text and page against the rendered PDF and pass `checked_against_pdf=True`. The call sets the paper's whole list: if the paper already has key passages it refuses unless you pass `replace=True` with the full list (include existing passages you want to keep). It runs the locator gate on every passage and saves only if all pass (PASS, SPLICED_PASS or DEGRADED); otherwise it refuses with each failing passage's status and saves nothing. It also updates the search index. Do not write `meta.key_passages` directly.

```bash
cd $LIBRARY_SYSTEM && uv run python -c "
import json
from src.library import add_key_passages, get_config
config = get_config()
passages = [
    {'text': 'PASSAGE_TEXT', 'location': 'LOCATION', 'label': 'LABEL'},
]
result = add_key_passages('PAPER_ID', passages, config)
print(json.dumps(result, indent=2, default=str))
"
```

If a passage is refused, read its status (see `opponent/audit_protocol.md` §4 for what NOT_FOUND, PAGE_MISMATCH and TOKEN_MISMATCH mean), fix the text or location, and run it again. Report the number of key passages stored.

#### Phase 7: Update Extraction Quality Register

**Key passages gate:** Before updating, check that `key_passages` is not empty for the paper being registered. If it is empty, **STOP** and tell the user: "Key passages (Phase 6) have not been completed for this paper. Complete Phase 6 before updating the quality register." Do not proceed.

After key passages and opponent audit findings have been addressed, update `reports/extraction_quality_register.md`:

1. **Per-paper audit log** (Section 5): Append an entry with paper ID, archetype, finding count, error types, surprises, verdict, and protocol used.
2. **Cumulative statistics** (Section 1): Update the totals table.
3. **Active patterns** (Section 2): For each audit finding, check whether it matches an existing pattern. If yes, increment the count and update "last observed." If a finding represents a genuinely new pattern, add a new P-entry.
4. **What's working** (Section 3): If any probe categories passed cleanly or the user confirmed quality without changes, note what worked and why.
5. **Surprises** (Section 4): If anything unexpected happened — a new error type, an intervention that failed or succeeded unexpectedly, an unusual result — add an S-entry.
6. **Active experiments** (Section 6): If the paper is part of an active experiment (e.g., two-pass trial), update the experiment metrics.
7. **Workflow update history** (Section 7): If the audit led to a process change, log it.

Do this automatically after every audit cycle. Do not ask the user whether to update — just do it and report what changed.

### `/library edit <paper_id> <claim_id>`

Edit a finalized claim. This is the supported path for post-audit corrections — replaces direct JSON editing.

#### Procedure

**Step 1: Present current claim**

```bash
cd $LIBRARY_SYSTEM && uv run python -c "
import json
from src.claim_store import load_claims
from pathlib import Path
cf = load_claims('PAPER_ID', Path('../papers/_claims'))
claim = next(c for c in cf.claims if c.id == 'CLAIM_ID')
print(json.dumps(claim.model_dump(), indent=2))
"
```

Present the current claim state to the user. Show all fields.

**Step 2: Collect changes**

Ask the user which fields to change. Editable fields: `text`, `confidence`, `provenance_level`, `provenance_detail`, `anchor`. The `id`, `source_paper`, `extracted_by`, and `extraction_date` fields are not editable; `claim_update` refuses `id`, `source_paper` and `anchor_verified`. Pass `UPDATES_DICT` as a dict. A new `anchor` (or one not yet verified) must be found in the stored paper text (copy a prose sentence), or it is refused; if the paper has no stored text, the anchor is saved with `anchor_verified` false. A quote-level `provenance_detail` must be found in the stored text, or use `passage`. `source_paper` can only be set to this paper's own id (a repair after a rename). `claim_update` refuses and changes nothing when the paper's corrections log cannot be read or belongs to another paper, when the claims file names another paper_id, or when the claim id is stored twice: report these to the user, since the files need repair first. An update that changes nothing is not logged.

**Step 3: Apply update**

```bash
cd $LIBRARY_SYSTEM && uv run python -c "
import json
from src.library import claim_update, get_config
config = get_config()
result = claim_update('PAPER_ID', 'CLAIM_ID', UPDATES_DICT, config)
print(json.dumps(result, indent=2))
"
```

This atomically updates the claim, validates via Pydantic, and logs a correction entry in the corrections store (which feeds the few-shot bank for future extractions).

**Step 4: Re-index**

```bash
cd $LIBRARY_SYSTEM && uv run python -c "
import json
from src.library import library_index_add, get_config
config = get_config()
result = library_index_add(['PAPER_ID'], config)
print(json.dumps(result, indent=2))
"
```

Report: which fields changed, that the correction was logged, and that the index was updated. Show every entry in the re-index result's `warnings` word for word: a correction that changes or removes a claim can drop relations that point at it.

### `/library relate <source_claim> <target_claim> <type>`

Add one relation between two claims that are both already stored: a link found after both papers were finalized, such as between two chapters of a book (add-book Steps 4b/4c propose such links). This is the only supported way; never write a relation into a claims file by hand.

1. Apply the add path's relation checks first: Phase 3 check 1 (the 'extends' gate) and check 6 (the rationale says why the relation holds, checked against both claims' sources).
2. Run a dry run, which writes nothing and returns any warnings (a reverse relation, or a contradiction next to this paper's other relations to the target).
3. Show the user both claims' text, the type, the confidence, the rationale and every warning word for word, and ask them to confirm.
4. Run it for real with the same arguments and `"dry_run": false`.

Put the arguments in the JSON between the quoted heredoc markers, so apostrophes, `$`, backticks and LaTeX in the rationale reach the library unchanged:

```bash
cd $LIBRARY_SYSTEM && uv run python - <<'PYEOF'
import json
from src.library import add_relation, get_config
args = json.loads(r"""
{"source_claim": "C-1", "target_claim": "C-2", "relation_type": "extends", "confidence": 0.7,
 "confirmed_by": "WHO_CONFIRMED", "rationale": "ONE SENTENCE: why the relation holds",
 "dry_run": true}
""")
result = add_relation(args.pop("source_claim"), args.pop("target_claim"), args.pop("relation_type"),
                      args.pop("confidence"), get_config(), **args)
print(json.dumps(result, indent=2, ensure_ascii=False))
PYEOF
```

It refuses, and writes nothing, for a relation from a claim to itself, a claim that is not stored, a pair that already has a relation in this direction, or an empty `confirmed_by`. After the real run, show every entry in `warnings` word for word: "stored but not indexed" means re-run `library_index_add` for the named paper.

### `/library add-book <book_dir>`

Add chapters from a book. This is a multi-session workflow that wraps `/library add` with book-specific tracking and batch management. See ADR-022 for the full decision rationale.

**Prerequisites:** Split chapter PDFs in `incoming/<BookDir>/`. Filenames should be descriptive (e.g., `Chapter_03_Embracing_Risk_p48_p61.pdf`).

#### Step 1: Create or load book brief

Check if `incoming/<BookDir>/book_brief.md` exists. If not, create it:

```markdown
# Book Brief: <Title>

- **Author(s):** <authors>
- **Year:** <year>
- **BookShort:** <BookShort>
- **Book tag:** book:<AuthorYear_BookShort>

## Chapter Manifest

| Ch | Title | Status | Session Date | Paper ID |
|----|-------|--------|-------------|----------|
| 1  | Introduction | pending | | |
| 2  | ... | pending | | |
...

## Session Log

## Skip Rationale
```

Populate the manifest from the split PDFs. If the book brief already exists, read it to understand what has been extracted and what remains.

#### Step 2: Select batch

Suggest 3-5 chapters for this session. Selection strategy:

- **First batch:** Pick chapters that stress-test the structure - one foundational, one dependent, one applied, one edge case (short/conclusion/appendix).
- **Subsequent batches:** Group by thematic cluster rather than sequential order.

Present the suggested batch and wait for user confirmation. The user may adjust.

#### Step 3: Extract each chapter

For each chapter in the batch, run the standard `/library add` workflow (Phases 1-5). Book-specific adjustments:

- **Naming:** `<FirstAuthor><Year>_<BookShort>_Ch<NN>_<ChapterTopic>.pdf`
- **Metadata confirmation:** Set `venue` to the book title. Ensure `authors` and `year` match the book.
- **Locators:** Section-only (no page numbers). Extracted text has no folios; page numbers sourced from summary documents or tables of contents drift systematically. Section numbers are stable and verifiable.
- **Finalization:** Pass `tags: ["book:<AuthorYear_BookShort>"]` plus any thematic tags.
- **Section-coverage check:** Mandatory for chapters (they have regular heading structure).

Present all chapters in the batch together at HITL checkpoints when practical.

#### Step 4: Opponent pre-finalization review (required)

**Do not finalize claims before this step.** Send the full batch to the opponent before finalization. This step produces a required artifact: the opponent's dossier path or review message. A step with no artifact output can be skipped silently — this one cannot.

The opponent runs accuracy review (pre-finalization): are these claims faithful? Apply fixes before finalization.

#### Step 4b: Opponent adequacy pass (post-finalization)

After claims are finalized with IDs, send the batch to the opponent for adequacy review: what was missed? The opponent checks section coverage, relation completeness, and key passage adequacy.

#### Step 4c: Challenge round (standing)

Do not rubber-stamp the adequacy findings. Challenge each proposed gap: is the content (a) not derivable from a claimed section and (b) independently citable? Challenge relation types against the ontology definitions. Present recommendations to the user with the challenge results.

Both the adequacy pass and the challenge round are needed. Skip only if the user explicitly opts out for this batch.

#### Step 5: Update book brief

After each batch, update `book_brief.md`:
- Mark extracted chapters as `extracted` with today's date and paper_id
- Mark any skipped chapters as `skipped`
- Add a session log entry noting what was extracted, any cross-chapter observations, and opponent findings
- Add skip rationale for any chapters marked skipped

#### Step 6: Update extraction quality register

Follow the standard Phase 6 procedure. Book chapters use the same archetype tracking as journal articles (accuracy patterns are the same; coverage requires section-coverage check).

#### When to skip chapters

Not every chapter warrants extraction. Skip chapters that are:
- Purely introductory (previews the book without its own argument)
- Redundant with extracted chapters (summary when substantive chapters exist)
- Outside library scope (tooling chapter when you only need the conceptual framework)

Always log the skip rationale in the book brief.

## Error Handling

| Error | Cause | Response |
|-------|-------|----------|
| `FileNotFoundError: PDF not found` | Bad path | Ask user for correct path |
| `FileNotFoundError` on paper_id | Paper not in library | List available papers with `/library status` |
| `FileNotFoundError: Index needs rebuild` | No search index | Tell user to run `/library rebuild` |
| `ValueError: No claims or extracted text` | Paper has no evidence | Suggest adding claims or extracted text first |
| `RuntimeError: All PDF extraction methods failed` | PDF parsing failed | Ask user to provide a `.md` sidecar with extracted text |

## Output Format

1. Results first (verdict, claims, search hits)
2. Evidence next (passages, provenance, confidence)
3. Metadata last (model used, path, warnings)

Keep output concise. Use tables for lists of claims. Use code blocks for BibTeX. Use bullet points for search results.
