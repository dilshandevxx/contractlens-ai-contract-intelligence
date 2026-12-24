# ContractLens — Contract comparison and obligation tracking

> **Planned project · Documentation only**
> This repository contains the design for a future implementation. All examples are hypothetical. There is no runnable software or measured performance yet.

Compare agreement versions and help reviewers trace proposed deadlines, obligations and clause changes to their original pages.

**Industry** — Procurement, commercial operations and contract administration

## The problem

Procurement teams receive a revised agreement with reordered sections, changed dates and wording that looks nearly identical to the previous version. A plain text diff can obscure the business change. Reviewers need a way to verify every extracted detail before adding it to a shared calendar.

### Who would use it

| User | Decision or task |
| --- | --- |
| Procurement specialist | Compare a supplier revision with the approved template. |
| Contract reviewer | Accept, edit or dismiss suggested changes with evidence. |
| Operations coordinator | Assign a verified obligation and record its completion. |

## A worked example

A fictional vendor agreement changes a notice period from 60 days to 90 days and moves the clause from section 8 to section 11. Align the clauses by content, highlight both numeric values and show both source pages. A reviewer should verify the date convention and effective version before approving any reminder.

### First release workflow

1. Upload two synthetic versions of an agreement and identify the governing template.
2. Parse headings, pages, tables and text spans. Preserve a stable reference to each original page.
3. Match clauses using exact headings and a semantic fallback. Show uncertain alignments for review.
4. Propose structured parties, obligations, dates and changed terms with quoted evidence.
5. Require human approval before creating an internal task. Reopen affected items when a newer revision arrives.

## Proposed design

Keep source ingestion, clause alignment and obligation extraction independently testable. Start with a heading and text-diff baseline. Use semantic similarity to suggest candidates. Preserve raw wording alongside normalized values. Only a reviewer can determine which version applies.

### Technology choices

| Initial stack | Responsibility |
| --- | --- |
| Python and FastAPI | Coordinate extraction, comparison and version-aware review. |
| PostgreSQL and pgvector | Store documents, clause embeddings, accepted decisions and obligations. |
| Transformers | Evaluate semantic matching for moved or paraphrased text. |
| Next.js | Render side-by-side source pages, differences and a task calendar. |

**Later options.** Introduce OCR for scanned agreements after the text-based workflow is measurable. Add a sandbox calendar connector once revision handling is dependable.

### Records and interfaces

Represent agreement families, immutable versions, clause spans, alignment candidates, decisions and tasks. A source span includes document version, page and offsets. Store both the original date phrase and any manually verified interpretation.

| Proposed interface | Expected behavior |
| --- | --- |
| `POST /comparisons` | Accept two authorized version IDs and queue alignment. |
| `GET /comparisons/{id}/changes` | Show source spans, changed values and uncertain matches. |
| `POST /obligations/{id}/confirm` | Bind an approved task to the reviewed version and responsible owner. |

## Correctness and failure handling

- Keep conflicting or relative dates unresolved until the reviewer supplies context.
- If an amended clause changes, flag dependent tasks for review and prevent duplicate reminders.
- Treat uploaded content as data and limit access to the agreement's workspace. Keep quoted text out of application logs.

### Running the first pilot

Use fictional agreements with planted changes and no confidential information. Keep parsing local, log version IDs and monitor missing evidence spans. Provide a manual comparison path when the extraction worker fails.

## Implementation plan

1. Draft paired fixtures containing moved, removed and amended clauses and mark expected differences.
2. Build text extraction, stable source navigation and the deterministic alignment baseline.
3. Evaluate semantic candidates and add approval, owner assignment and reminder previews.
4. Run the amendment scenarios and publish an error analysis covering missed numeric changes.

**Outside the first release.** Legal advice, autonomous contract approval, signing agreements and sending notices to counterparties.

## Acceptance tests

| Scenario | Expected outcome |
| --- | --- |
| A clause moves without changing | The comparison shows a move rather than a new obligation. |
| Two clauses give inconsistent dates | The review screen requests a decision. |
| A confirmed task references an amended clause | Its owner sees a review request before further reminders. |

### What to measure

Track clause alignment accuracy, recall of changed dates and amounts, unsupported suggestions and reviewer edits. Separate text extraction errors from alignment errors and disclose the types of agreements evaluated.

### Evidence for the first working release

Publish a repeatable setup with sample inputs, the acceptance test results and a short walkthrough of the example above. Include a failure and recovery path. Record the version, environment, workload and limitations alongside any measurements. Update the status at the top when an implementation is available.
