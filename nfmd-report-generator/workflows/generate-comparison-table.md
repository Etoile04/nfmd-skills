<objective>Generate a property comparison table: computed vs experimental vs evaluated values.</objective>

<required_reading>
- references/report-style-guide.md
</required_reading>

<process>
1. **Collect data** for the specified element and property from multiple sources
2. **Group by data type**: experimental, computational (DFT), evaluated, compilation
3. **Build comparison table** with columns: Source | Value | Method | Year | Deviation_from_mean
4. **Compute statistics**:
   - Mean, median, std dev
   - Experimental mean (if available)
   - Computed mean (if available)
   - Deviation of each value from experimental mean
5. **Annotate outliers**: values > 2 sigma from mean
6. **Write summary**:
   - Consensus value (mean of all sources)
   - Experimental consensus (if available)
   - Recommended value for NFMD
   - Uncertainty estimate
7. **Add footnotes**: unit conversions, method notes, citation details
</process>

<success_criteria>
- At least 2 independent sources compared (or explanation)
- Consensus value and uncertainty provided
- Clear recommendation for NFMD use
</success_criteria>
