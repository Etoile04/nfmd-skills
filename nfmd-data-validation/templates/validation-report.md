# NFMD Validation Report Template

## Metadata

| Field | Value |
|-------|-------|
| Source | {{source_path_or_query}} |
| Timestamp | {{iso_timestamp}} |
| Total Records | {{total_records}} |
| Validator | nfmd-data-validation skill |

## Summary

| Severity | Count |
|----------|-------|
| CRITICAL | {{critical_count}} |
| WARNING | {{warning_count}} |
| INFO | {{info_count}} |
| Passed | {{passed_count}} |
| **Pass Rate** | **{{pass_rate}}** |

## Findings

### CRITICAL

{{#each critical_findings}}
- **[{{layer}}]** {{field}} = {{value}} — {{message}}
  - Suggestion: {{suggestion}}
  - Record: {{record_id}}
{{/each}}

### WARNING

{{#each warning_findings}}
- **[{{layer}}]** {{field}} = {{value}} — {{message}}
  - Suggestion: {{suggestion}}
  - Record: {{record_id}}
{{/each}}

### INFO

{{#each info_findings}}
- **[{{layer}}]** {{field}} = {{value}} — {{message}}
{{/each}}

## Element Breakdown

| Element | Records | Critical | Warning | Info | Pass Rate |
|---------|---------|----------|---------|------|-----------|
{{#each element_breakdown}}
| {{element}} | {{records}} | {{critical}} | {{warning}} | {{info}} | {{pass_rate}} |
{{/each}}

## Recommended Actions

1. {{action_1}}
2. {{action_2}}
3. {{action_3}}
