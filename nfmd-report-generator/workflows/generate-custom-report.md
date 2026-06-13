<objective>Generate a custom report based on user-specified structure.</objective>

<required_reading>
- references/report-style-guide.md
</required_reading>

<process>
1. **Clarify report structure** with the user:
   - What sections are needed?
   - What data should be included?
   - What format (Markdown, LaTeX, JSON, CSV)?
   - Any specific style requirements?
2. **Select applicable components** from other workflows:
   - Validation findings → generate-validation-report.md
   - Property comparisons → generate-comparison-table.md
   - Element profiles → generate-element-datasheet.md
   - Gap analysis → generate-gap-report.md
3. **Assemble report** following report-style-guide.md conventions
4. **Add metadata block** at the top
5. **Format output** in requested format
</process>

<success_criteria>
- Report matches user-specified structure
- All requested data included
- Follows NFMD style conventions
</success_criteria>
