<objective>Check all physical values against known element-specific bounds.</objective>

<required_reading>
- references/canonical-units.md
- references/physical-ranges.md
</required_reading>

<process>
1. **Ensure canonical units** — run unit conversion first if needed
2. **Group records by element and property**
3. **For each record**:
   - Look up element + property in references/physical-ranges.md
   - If found: check value against [min, max] (WARNING) and [hard_min, hard_max] (CRITICAL)
   - If not found: apply generic metal ranges as WARNING, flag for expert review
4. **Temperature check**: verify 0 < T < melting_point for the element
5. **Phase check**: if crystal structure specified, verify lattice constant matches expected phase
6. **Outlier detection**: within same element+property, flag values > 3 sigma from group mean
7. **Report**: element-by-element breakdown of range violations
</process>

<success_criteria>
- Every value checked against element-specific bounds
- Outliers within homogeneous groups detected
- Temperature-phase consistency verified
</success_criteria>
