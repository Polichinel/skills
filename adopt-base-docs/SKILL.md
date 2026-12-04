---
name: adopt-base-docs
description: Retrofits architectural governance documentation (ADRs + intent contracts) onto an existing project by consuming repo-assimilation output and adapting constitutional templates from base_docs to match what the code actually does. Use when user says "adopt base docs", "add ADRs to this project", "retrofit documentation", "document this architecture", "add governance docs", or "adopt documentation framework". Do NOT use for new/empty projects (use init-base-docs), for projects that already have ADRs (use review-base-docs), or for code refactoring (use tech-debt-cleanup).
---

# Adopt Base Documentation

## Important

Follow these rules strictly.

- Do not write project-specific ADRs (010+). Only constitutional ADRs (000-009) plus the technical risk register ADR, but suggest 010+ candidates in the output.
- Do not refactor or change the behaviour of existing code. Document what exists, even if imperfect. Adding or editing docstrings that hold intent contracts (ADR-006) is the one permitted change to source files.
- Do not fabricate architectural details. If something is unclear from the code, state the ambiguity.
- Always preserve all mandatory sections from each ADR template. Never drop sections.
- Present the ontology mapping (code entities to categories) to the user for confirmation before writing.
- Present the intent-contract candidate list (classes and interfaces a caller could misuse) to the user for confirmation before writing.
- Require repo-assimilation output as a prerequisite. If unavailable, stop and tell the user to run repo-assimilation first.
- Each intent contract states its known deviations where the code does not match it.
- Write one intent contract for each confirmed candidate, once: in its docstring by default, in a `CICs/` file only when it does not fit in a docstring (ADR-006). Never both.

## Critical Constraint

Brownfield documentation must describe what IS, not what should be. ADRs codify existing architectural decisions. Intent contracts describe actual behavior. Aspirational improvements belong in "Open Questions" or "Evolution Notes" sections, not in the core declarations.

Honesty over elegance. If the architecture is messy, the docs should say so.

## Purpose

Retrofit a documentation governance foundation onto an existing project by consuming its repo-assimilation output and adapting base_docs constitutional ADR templates and writing intent contracts to accurately describe the codebase as it exists.

## Procedure

Execute these 11 phases sequentially. For detailed instructions, consult `references/phases.md`.

1. **Locate Base Docs** -- Find and validate the base_docs template directory
2. **Consume Assimilation** -- Load and validate prior repo-assimilation output (required)
3. **Gather Project Identity** -- Collect project name, purpose, confirm domain vocabulary
4. **Map Ontology** -- Map actual code entities to ontological categories, present for confirmation
5. **Select Constitutional ADRs** -- Present 000-009 for selection (default: all)
6. **Adapt ADRs** -- Transform templates grounded in actual code structure
7. **Write Intent Contracts** -- One per confirmed candidate, in its docstring by default (ADR-006)
8. **Set Up Contributor Protocols** -- Copy carbon + silicon protocols (grounded in project tooling); ask about hardened template
9. **Set Up Standards** -- Copy logging standard (grounded in project patterns); ask about physical architecture standard
10. **Set Up Risk Register** -- Use `register-risk` to create `reports/technical_risk_register.md` (if it doesn't exist) and seed it with Technical Risk Inventory from Phase 2 (repo-assimilation output), plus its governing ADR
11. **Write Files** -- Create directory structure, write all documents, include meta-tools
12. **Verify Coherence** -- Check docs match actual code, cross-references valid, run validate_docs.sh

## Required Output Structure

1. Discovery Summary (what was found in the codebase)
2. Ontology Mapping (code entities to categories, confirmed by user)
3. ADR Manifest (numbered list with one-line descriptions)
4. Intent Contract Manifest (each class or interface, and where its contract lives: docstring or CIC file)
5. Adaptation Notes (what was customized, what remains ambiguous)
6. Suggested Project-Specific ADRs (010+ candidates for future)
7. Next Steps (review priority, missing intent contracts, evolution concerns)

## Quality Checklist

Before reporting success, verify:

- All ADRs reference actual code structure (not generic examples)
- ADR-001 ontology categories map to real classes and modules
- All intent contracts reference actual method names; CIC files also reference test files
- Known deviations in each contract are honest about current state
- No contract exists twice (docstring and CIC file saying the same)
- Cross-references between ADRs point to ADRs that exist
- `CICs/README.md` lists every CIC file, or says all contracts are in docstrings
- ADR README navigation matches actual files
- Templates (adr_template.md, cic_template.md) are present and unmodified
- contributor_protocols/ contains carbon + silicon protocols (+ hardened if selected), grounded in project tooling
- standards/ contains logging standard (+ physical architecture if selected), grounded in project patterns
- `reports/technical_risk_register.md` is present, seeded with risks from repo-assimilation
- Technical risk register ADR is present and references the register file
- Register entries have IDs, tiers, triggers, and sources matching assimilation findings
- INSTANTIATION_CHECKLIST.md is present with completed items checked off
- validate_docs.sh is present and passes when run

## Performance Notes

- Phase 2 requires prior repo-assimilation output. Do not proceed without it.
- Phase 4 (Map Ontology) is the highest-value creative work. This is where code becomes governance.
- Write contracts for the classes that carry contracts someone could violate. "Non-trivial" is not a volume target — a contract for a class nobody could misuse is prose a maintainer must read for no return. A docstring is read where the code is; a separate file is one more thing to keep current.
- Honest incompleteness is better than fabricated completeness, and both are better than completeness nobody reads.
- **Every document written here is read by a human later, possibly for years.** Retrofitting governance onto a repo raises the ratio of prose-about-code to code. Keep that ratio in view: if the docs you are about to write would outweigh the module they govern, write less.
