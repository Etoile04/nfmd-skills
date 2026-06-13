# Element Data Sheet: {{element_symbol}}

**Generated:** {{timestamp}}
**Record Count:** {{record_count}}
**Completeness:** {{completeness_score}}%

## Basic Properties

| Property | Value | Unit | Source | Quality |
|----------|-------|------|--------|---------|
| Atomic Number | {{Z}} | — | — | A |
| Atomic Mass | {{mass}} | amu | IUPAC | A |
| Crystal Structure (RT) | {{crystal_structure}} | — | — | A |
| Melting Point | {{melting_point}} | K | {{mp_source}} | {{mp_quality}} |
| Density (RT) | {{density}} | g/cm^3 | {{density_source}} | {{density_quality}} |

## Lattice Parameters

| Phase | Structure | a (A) | b (A) | c (A) | alpha | beta | gamma | T (K) | Source | Quality |
|-------|-----------|-------|-------|-------|-------|------|-------|-------|--------|---------|
{{#each lattice_records}}
| {{phase}} | {{structure}} | {{a}} | {{b}} | {{c}} | {{alpha}} | {{beta}} | {{gamma}} | {{temperature}} | {{source}} | {{quality}} |
{{/each}}

## Elastic Properties

### Elastic Constants

| Cij | Value (GPa) | T (K) | Source | Quality |
|-----|-------------|-------|--------|---------|
{{#each elastic_records}}
| C_{{ij}} | {{value}} | {{temperature}} | {{source}} | {{quality}} |
{{/each}}

### Derived Elastic Properties

| Property | Value | Unit | Source | Quality |
|----------|-------|------|--------|---------|
| Bulk Modulus | {{bulk_modulus}} | GPa | {{bm_source}} | {{bm_quality}} |
| Shear Modulus (VRH) | {{shear_modulus}} | GPa | {{sm_source}} | {{sm_quality}} |
| Young's Modulus | {{youngs_modulus}} | GPa | {{ym_source}} | {{ym_quality}} |
| Poisson's Ratio | {{poisson_ratio}} | — | {{pr_source}} | {{pr_quality}} |

## Thermodynamic Properties

| Property | Value | Unit | T (K) | Source | Quality |
|----------|-------|------|-------|--------|---------|
| Cohesive Energy | {{cohesive_energy}} | eV/atom | 0 | {{ce_source}} | {{ce_quality}} |
| Vacancy Formation Energy | {{vacancy_energy}} | eV | {{vfse_temp}} | {{vfse_source}} | {{vfse_quality}} |
| Thermal Expansion | {{thermal_expansion}} | 1e-6/K | {{cte_temp}} | {{cte_source}} | {{cte_quality}} |
| Specific Heat | {{specific_heat}} | J/(mol*K) | {{cp_temp}} | {{cp_source}} | {{cp_quality}} |

## Available Interatomic Potentials

| Name | Type | Year | Source | Properties Validated |
|------|------|------|--------|---------------------|
{{#each potentials}}
| {{name}} | {{type}} | {{year}} | {{source}} | {{validated_properties}} |
{{/each}}

## References

{{#each references}}
[^{{index}}] {{citation}}
{{/each}}

## Data Completeness

| Category | Available | Total | Coverage |
|----------|-----------|-------|----------|
| Basic Properties | {{basic_available}} | {{basic_total}} | {{basic_pct}}% |
| Elastic Properties | {{elastic_available}} | {{elastic_total}} | {{elastic_pct}}% |
| Thermodynamic | {{thermo_available}} | {{thermo_total}} | {{thermo_pct}}% |
| **Overall** | **{{total_available}}** | **{{total_total}}** | **{{completeness_score}}%** |
