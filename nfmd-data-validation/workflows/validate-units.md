<objective>Check unit consistency across an NFMD dataset.</objective>

<required_reading>
- references/canonical-units.md
</required_reading>

<process>
1. **Scan all records** for unit fields
2. **Classify units**: canonical vs non-canonical vs unknown
3. **Conversion check**: for each non-canonical unit, verify a conversion factor exists
4. **Cross-record consistency**:
   - Group records by property type
   - Flag records where same property uses different units without explicit conversion
   - Check temperature units are consistently K (or flagged)
5. **Generate conversion report**: list all non-canonical units with suggested conversions
6. **Flag unknowns**: any unit not in references/canonical-units.md conversion tables
</process>

<success_criteria>
- All unit types in the dataset classified
- Conversion factors provided for all non-canonical units
- Unknown units flagged for human review
</success_criteria>
