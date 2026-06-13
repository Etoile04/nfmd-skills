<objective>Verify that a cited source exists, is accessible, and contains the claimed data.</objective>

<process>
1. **Parse the citation** — extract DOI, title, authors, year, journal
2. **DOI lookup** (if DOI provided):
   - Resolve via doi.org
   - Check metadata against Crossref API
   - Verify the DOI is not retracted or corrected
3. **Title search** (if no DOI):
   - Search Google Scholar by title
   - Search arXiv by title
   - Search PubMed by title
4. **Content verification**:
   - Does the paper actually report the claimed property?
   - Is the claimed value consistent with the paper's reported values?
   - What is the data type (experimental/computational/review)?
5. **Reliability assessment**:
   - Journal impact factor / peer review status
   - Citation count (how many times cited)
   - Is it a seminal reference or a derivative?
6. **Report**: verification status (verified / unverifiable / disputed / retracted)
</process>

<success_criteria>
- Citation resolved to a real publication
- Claimed data confirmed to exist in the paper
- Reliability assessment provided
</success_criteria>
