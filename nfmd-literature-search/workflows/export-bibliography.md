<objective>Compile a formatted bibliography from accumulated search results.</objective>

<process>
1. **Collect all LiteratureResult entries** from previous searches
2. **Remove duplicates** by DOI (or title similarity if no DOI)
3. **Sort** by author last name (or year if same author)
4. **Format in requested style**:
   - BibTeX (default for academic use)
   - APA (for reports)
   - RIS (for reference managers)
5. **Generate output file** with proper formatting
6. **Include summary**: total references, by year range, by data type
</process>

<output_template name="bibtex">
@article{{key},
  author = {{{authors}}},
  title = {{{title}}},
  journal = {{{journal}}},
  year = {{{year}}},
  doi = {{{doi}}},
  note = {{NFMD relevance: {{properties}} for {{elements}}}}
}}
</output_template>

<success_criteria>
- No duplicate entries
- All entries have at minimum: title, authors, year, source
- Output in requested format with consistent styling
</success_criteria>
