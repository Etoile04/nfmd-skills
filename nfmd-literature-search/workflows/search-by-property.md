<objective>Find all papers reporting a specific physical property (e.g., all elastic constant measurements for tungsten).</objective>

<required_reading>
- references/property-keywords.md
</required_reading>

<process>
1. **Identify the property** and map to search keywords via property-keywords.md
2. **Search evaluated databases**:
   - Materials Project for computed elastic constants, lattice constants, formation energies
   - OpenKIM for potential-function-derived properties
   - IAEA NDS for evaluated nuclear data
3. **Search academic literature**:
   - arXiv: recent computational studies
   - Google Scholar: experimental measurements, classic references
4. **Group results by data type**:
   - Experimental (positional annihilation, X-ray diffraction, ultrasound, etc.)
   - Computational (DFT with GGA/PBE, LDA, hybrid functionals)
   - Compilation/review (assessed data from standard references)
5. **Note value ranges** across sources to identify consensus and outliers
6. **Format output** with property-specific summary table
</process>

<success_criteria>
- Results grouped by data type
- Value ranges summarized across sources
- Outlier values flagged
- At least one primary (non-review) source per data type
</success_criteria>
