<objective>Find published reference values for a specific physical property of a nuclear material.</objective>

<required_reading>
- references/property-keywords.md
</required_reading>

<process>
1. **Clarify the query** — ensure element, property, and (optionally) temperature/pressure/crystal structure are specified
2. **Check evaluated data first**:
   - Search IAEA NDS for evaluated data in ENDF/JEFF/JENDL libraries
   - Search Materials Project API for computed values
   - Search OpenKIM for potential-function-derived values
3. **Search experimental data**:
   - Search EXFOR for neutron data (if applicable)
   - Search arXiv for recent experimental papers using property-keywords.md terms
   - Search Google Scholar for classic experimental references
4. **Search computational data**:
   - Search arXiv cond-mat.mtrl-sci for DFT/MD studies
   - Note computational method (DFT functional, pseudopotential, k-points)
5. **Rank results** by:
   - Data type priority: experimental > evaluated > computational > review
   - Recency (within 10 years preferred, classic references acceptable)
   - Relevance to exact element + property + conditions
6. **Format output** using the LiteratureResult structure from SKILL.md
7. **Cross-reference**: if multiple sources agree within 5%, note the consensus value
</process>

<success_criteria>
- At least 3 independent sources found (or explanation of why not)
- Each result has complete citation metadata
- Data type (experimental/computational/review) clearly labeled
- Consensus value noted when sources agree
</success_criteria>
