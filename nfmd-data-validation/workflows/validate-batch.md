<objective>Validate a batch of NFMD records from a file or query result.</objective>

<required_reading>
- references/canonical-units.md
- references/physical-ranges.md
- references/elastic-relations.md
</required_reading>

<process>
1. **Load input** — parse file (JSON, CSV, or ENDF) or accept array of records
2. **Detect format** — JSON array, CSV with header, ENDF fixed-width
3. **Run validate-single-record.md workflow for each record**
4. **Aggregate cross-record checks**:
   - Duplicate detection (same element + property + temperature + source)
   - Contradictory values (same property, different values > tolerance)
   - Missing required properties per element
5. **Generate batch report**:
   - Per-record findings
   - Cross-record findings
   - Summary statistics (total, critical, warning, info, passed, pass_rate)
</process>

<success_criteria>
- Every record processed through all applicable layers
- Cross-record duplicates and contradictions detected
- Batch summary with actionable statistics
</success_criteria>
