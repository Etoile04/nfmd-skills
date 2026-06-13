<objective>Validate a single NFMD parameter record end-to-end through all 4 validation layers.</objective>

<required_reading>
Read these references before starting:
- references/canonical-units.md
- references/physical-ranges.md
</required_reading>

<process>
1. **Parse input record** — extract element, property type, value, unit, temperature, crystal structure, source
2. **Layer 1 — Format check**:
   - Verify all required fields present: element, property, value, unit, source
   - Check value is numeric and finite
   - Check element symbol is valid (1-2 chars, in periodic table)
3. **Layer 2 — Unit check**:
   - Convert value to canonical unit using references/canonical-units.md
   - Store original unit alongside converted value
   - If unit is unrecognized, emit CRITICAL finding
4. **Layer 3 — Range check**:
   - Look up element in references/physical-ranges.md
   - Compare converted value against [min, max] and [hard_min, hard_max]
   - If outside hard bounds → CRITICAL
   - If outside typical bounds → WARNING
   - If element not in table → apply generic metal bounds as WARNING
5. **Layer 4 — Cross-property** (if related properties available):
   - Apply elastic stability criteria if Cij values present
   - Check bulk modulus vs Cij consistency
   - Check density vs lattice constant consistency
6. **Generate report** using the output format from SKILL.md
</process>

<success_criteria>
- All 4 layers executed (skip Layer 4 only if no cross-property data available)
- Each finding has severity, layer, field, value, message, and suggestion
- Summary includes pass_rate percentage
</success_criteria>
