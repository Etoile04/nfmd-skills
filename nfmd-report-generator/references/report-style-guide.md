<objective>
Style guide for NFMD report formatting. All reports follow these conventions.
</objective>

<general_formatting>
1. **Numbers**: Use fixed decimal places appropriate to the property:
   - Lattice constants: 4 decimal places (e.g., 2.8665 A)
   - Energies: 3 decimal places (e.g., 4.280 eV)
   - Elastic constants: 1 decimal place (e.g., 243.1 GPa)
   - Temperatures: 0 decimal places (e.g., 1811 K)
   - Percentages: 1 decimal place (e.g., 98.7%)
2. **Units**: Always append unit with a space (e.g., "5.08 A", not "5.08A"). Use symbols: A, eV, GPa, K.
3. **Element symbols**: Uppercase first letter, lowercase second (e.g., Fe, U, Zr, not FE, u, ZR).
4. **Crystal structures**: lowercase abbreviations (bcc, fcc, hcp, bct) unless starting a sentence.
5. **Citations**: Use [AuthorYear] format in text (e.g., [Kittel2005], [Zhang2023a]).
</general_formatting>

<markdown_conventions>
- Use pipe tables for data (not HTML tables)
- Bold for element symbols in running text: **U**, **Zr**
- Code blocks for data excerpts
- Horizontal rules between major sections
- Footnotes as `[^1]` style at bottom of report
</markdown_conventions>

<latex_conventions>
- siunitx package for units: \SI{5.08}{\angstrom}
- booktabs for tables: \toprule, \midrule, \bottomrule
- Caption format: "Table N: Description. All values in [units]."
- Label format: \label{tab:element-property}
</latex_conventions>

<section_ordering>
Standard report sections (use all that apply):

1. **Title and Metadata** — always first
2. **Executive Summary** — 3-5 sentences maximum
3. **Methodology** — data sources, validation methods, date range
4. **Results** — tables, figures, key findings
5. **Discussion** — interpretation, comparisons with literature
6. **Conclusions** — actionable takeaways
7. **References** — full citation list
8. **Appendix** — raw data, supplementary tables
</section_ordering>
