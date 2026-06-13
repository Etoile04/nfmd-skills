<objective>Generate a complete data profile for a single element or material.</objective>

<required_reading>
- references/report-style-guide.md
</required_reading>

<process>
1. **Query NFMD** for all records matching the element
2. **Group by property type**
3. **For each property**:
   - List all known values with sources
   - Identify the recommended (best quality grade) value
   - Note temperature and crystal structure dependencies
4. **Crystal structure section**: list known phases with stability ranges
5. **Elastic tensor section**: full Cij matrix if available
6. **Thermodynamic section**: temperature-dependent properties if available
7. **Potential functions**: list available interatomic potentials (EAM, MEAM, MTP, etc.)
8. **Literature references**: full citation list
9. **Quality assessment**: overall data completeness score (what % of NFMD properties have Grade A data)
</process>

<success_criteria>
- All NFMD properties covered (present or noted as missing)
- Recommended value for each available property
- Completeness score calculated
</success_criteria>
