<objective>Document missing data in the NFMD database and recommend sources to fill gaps.</objective>

<required_reading>
- references/report-style-guide.md
</required_reading>

<process>
1. **Define expected coverage**: for each element, list all NFMD properties that should exist
2. **Compare with actual data**: query NFMD for existing records
3. **Identify gaps**: element + property combinations with no data
4. **Classify gaps**:
   - **Fillable**: data likely exists in literature (based on element commonality)
   - **Computable**: can be filled with DFT calculation
   - **Unfillable**: no known data, requires new measurement
5. **For fillable gaps**: suggest specific databases or search terms (use nfmd-literature-search skill)
6. **For computable gaps**: note recommended method and software
7. **Priority ranking**: gaps ranked by impact (how many downstream analyses depend on this value)
8. **Generate action plan**: numbered steps with estimated effort
</process>

<success_criteria>
- Complete gap inventory (all elements x all properties)
- Each gap classified as fillable/computable/unfillable
- Action plan with priorities
</success_criteria>
