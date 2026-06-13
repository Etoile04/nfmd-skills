<objective>Find literature to fill specific gaps in the NFMD database. Given a list of missing properties, search for sources that can provide values.</objective>

<required_reading>
- references/property-keywords.md
</required_reading>

<process>
1. **Parse gap list** — each gap is (element, property, conditions)
2. **Prioritize gaps** by:
   - Number of independent sources likely available
   - Criticality for NFMD operations
   - Whether computational data is acceptable as fallback
3. **For each gap** (in priority order):
   - Execute find-reference-values.md workflow
   - If found: record source and value
   - If not found: mark as "unfillable" with reason
4. **Compile gap-fill report**:
   - Filled gaps with source citations
   - Partially filled (computational only, no experimental)
   - Unfillable gaps with suggested approaches
5. **Generate import-ready data** in NFMD canonical format
</process>

<success_criteria>
- Every gap in the input list addressed (filled, partial, or unfillable with reason)
- Filled gaps have verified sources
- Import-ready data in canonical units
</success_criteria>
