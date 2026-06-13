<objective>
NFMD canonical unit system. All values stored in NFMD must be converted to these units before validation and storage.
</objective>

<canonical_units>
| Property | Canonical Unit | SI Equivalent | Notes |
|----------|---------------|---------------|-------|
| lattice_constant | Angstrom (A) | 1e-10 m | Convention in crystallography |
| cohesive_energy | eV/atom | 1.602e-19 J | Per atom, not per mole |
| elastic_constants (Cij) | GPa | 1e9 Pa | C11, C12, C44, C33, etc. |
| bulk_modulus | GPa | 1e9 Pa | Derived or measured |
| vacancy_formation_energy | eV | 1.602e-19 J | Per vacancy |
| thermal_expansion | 1e-6 /K | 1e-6 K^-1 | Linear thermal expansion coefficient |
| melting_point | K | K | Kelvin, not Celsius |
| density | g/cm^3 | 1000 kg/m^3 | At room temperature (293.15 K) unless noted |
| specific_heat | J/(mol*K) | J/(mol*K) | Molar specific heat capacity |
| temperature | K | K | Always Kelvin in canonical form |
| pressure | GPa | 1e9 Pa | When applicable |
| energy (general) | eV | 1.602e-19 J | Including formation, migration energies |
</canonical_units>

<conversion_tables>
<conversion from="Rydberg" to="eV">value * 13.605693</conversion>
<conversion from="Hartree" to="eV">value * 27.211386</conversion>
<conversion from="kcal/mol" to="eV/atom">value * 0.043364</conversion>
<conversion from="kJ/mol" to="eV/atom">value * 0.010364</conversion>
<conversion from="Pa" to="GPa">value / 1e9</conversion>
<conversion from="MPa" to="GPa">value / 1e3</conversion>
<conversion from="Mbar" to="GPa">value * 100.0</conversion>
<conversion from="C" to="K">value + 273.15</conversion>
<conversion from="F" to="K">(value - 32) * 5/9 + 273.15</conversion>
<conversion from="a.u. (Bohr)" to="Angstrom">value * 0.529177</conversion>
<conversion from="pm" to="Angstrom">value / 100.0</conversion>
<conversion from="nm" to="Angstrom">value * 10.0</conversion>
<conversion from="kg/m^3" to="g/cm^3">value / 1000.0</conversion>
<conversion from="lb/ft^3" to="g/cm^3">value * 0.016018</conversion>
</conversion_tables>

<temperature_references>
| Reference | Value (K) |
|-----------|-----------|
| Absolute zero | 0 |
| Room temperature | 293.15 |
| Standard conditions | 298.15 |
| Liquid nitrogen | 77.36 |
| Boiling water | 373.15 |
</temperature_references>

<rules>
1. Always convert to canonical units BEFORE storage or comparison
2. Store the original unit alongside the value for traceability
3. Log any conversion with source unit, target unit, and conversion factor
4. If unit is ambiguous (e.g., "energy" without specifying eV vs Ry), flag as WARNING
5. Dimensionless quantities should be stored as-is with unit field set to "dimensionless"
</rules>
