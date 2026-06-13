# NFMD Gap Analysis Report

**Generated:** {{timestamp}}
**Elements Analyzed:** {{element_count}}
**Total Properties Expected:** {{total_expected}}
**Total Properties Available:** {{total_available}}
**Overall Coverage:** {{overall_coverage}}%

## Summary

| Metric | Count | Percentage |
|--------|-------|------------|
| Grade A (verified) | {{grade_a}} | {{grade_a_pct}}% |
| Grade B (limited verification) | {{grade_b}} | {{grade_b_pct}}% |
| Grade C (single source) | {{grade_c}} | {{grade_c_pct}}% |
| Grade D (unverified) | {{grade_d}} | {{grade_d_pct}}% |
| Missing (no data) | {{missing}} | {{missing_pct}}% |

## Gap Inventory

### Fillable Gaps (data likely exists in literature)

| Element | Property | Suggested Source | Priority | Estimated Effort |
|---------|----------|-----------------|----------|-----------------|
{{#each fillable_gaps}}
| {{element}} | {{property}} | {{suggested_source}} | {{priority}} | {{effort}} |
{{/each}}

### Computable Gaps (can be filled with DFT/MD calculation)

| Element | Property | Recommended Method | Priority | Estimated Effort |
|---------|----------|-------------------|----------|-----------------|
{{#each computable_gaps}}
| {{element}} | {{property}} | {{method}} | {{priority}} | {{effort}} |
{{/each}}

### Unfillable Gaps (requires new measurements)

| Element | Property | Reason | Notes |
|---------|----------|--------|-------|
{{#each unfillable_gaps}}
| {{element}} | {{property}} | {{reason}} | {{notes}} |
{{/each}}

## Element-by-Element Coverage

| Element | Available | Missing | Coverage | Top Priority Gap |
|---------|-----------|---------|----------|-----------------|
{{#each element_coverage}}
| {{element}} | {{available}} | {{missing}} | {{coverage}}% | {{top_gap}} |
{{/each}}

## Recommended Action Plan

### Phase 1 — Quick Wins (1-2 days)
{{#each phase1_actions}}
1. {{action}}
{{/each}}

### Phase 2 — Literature Search (1-2 weeks)
{{#each phase2_actions}}
1. {{action}}
{{/each}}

### Phase 3 — Computation (2-4 weeks)
{{#each phase3_actions}}
1. {{action}}
{{/each}}

### Phase 4 — New Measurements (long-term)
{{#each phase4_actions}}
1. {{action}}
{{/each}}

## References

{{#each references}}
[^{{index}}] {{citation}}
{{/each}}
