<objective>Run all validation layers on a dataset for a comprehensive audit.</objective>

<required_reading>
- references/canonical-units.md
- references/physical-ranges.md
- references/elastic-relations.md
- references/endf-structure.md
</required_reading>

<process>
1. **Discover data** — list all files in the target directory or query all records from the database
2. **Format audit** (Layer 1):
   - For ENDF files: validate record structure per references/endf-structure.md
   - For JSON/CSV: validate schema compliance
   - Report: format_error_count, format_warning_count
3. **Unit audit** (Layer 2):
   - Scan all records for unit fields
   - Flag any non-canonical units
   - Generate conversion suggestions
   - Report: unit_mismatch_count, conversion_needed_count
4. **Range audit** (Layer 3):
   - Validate every value against references/physical-ranges.md
   - Generate element-by-element summary
   - Report: out_of_range_count by element
5. **Cross-property audit** (Layer 4):
   - Group records by element and crystal structure
   - Apply elastic stability checks per references/elastic-relations.md
   - Apply bulk modulus vs Cij consistency
   - Apply density vs lattice constant consistency
   - Report: cross_property_violations
6. **Synthesize final report** with:
   - Executive summary (overall health score)
   - Layer-by-layer breakdown
   - Top 10 most critical findings
   - Recommended actions
</process>

<success_criteria>
- All 4 layers executed across the full dataset
- Executive summary with health score (0-100)
- Actionable findings with suggested fixes
</success_criteria>
