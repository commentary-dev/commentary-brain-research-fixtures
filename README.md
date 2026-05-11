# Research Provenance And Diff Fixture

This branch adds a claim, changes citation quality, and includes an evaluation example that does not require LLM connectivity.

Expected Commentary outcomes:
- Knowledge diff lists a new claim and a revised claim.
- Provenance shows explicit source references for the cited claim.
- Advanced health flags the uncited claim and missing source path as possible issues.
- Commentable findings can be created against the missing citation.
- Evaluations show a golden question with expected pages and a reviewer grade.

Suggested route:

```text
/review/github/commentary-dev/commentary-brain-research-fixtures/pull/<pr-number>?brain=1&file=claims%2Fretrieval-quality.md
```
