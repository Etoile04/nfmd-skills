<objective>Generate a structured validation report from nfmd-data-validation findings.</objective>

<required_reading>
- references/report-style-guide.md
</required_reading>

<process>
1. **Collect validation findings** from nfmd-data-validation output
2. **Write metadata block** with source, timestamp, record count
3. **Executive summary**: 3 sentences covering pass rate, critical count, top issue
4. **Severity breakdown table**:
   - Count by severity level
   - Count by validation layer
   - Count by element
5. **Critical findings detail**: table with field, value, expected range, message, suggestion
6. **Warning findings detail**: grouped by element
7. **Info findings**: brief list
8. **Element breakdown**: per-element pass rates
9. **Recommended actions**: numbered, actionable list
10. **Format output** in requested format (default: Markdown)
</process>

<success_criteria>
- All findings from validation input accounted for
- Pass rate clearly stated
- Actionable recommendations for every CRITICAL finding
</success_criteria>
