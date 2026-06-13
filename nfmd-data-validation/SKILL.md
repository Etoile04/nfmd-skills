---
name: nfmd-data-validation
description: Validates nuclear material data for physical consistency, unit correctness, and ENDF format compliance. Use when ingesting, reviewing, or auditing NFMD parameter records, potential function data, or reference values.
---

<objective>
Validate nuclear material data records against domain-specific rules: physical quantity ranges, unit consistency, ENDF format compliance, and cross-property logical constraints.
</objective>

<essential_principles>
<principle>All validation is immutable — return a new validation report, never modify the input data.</principle>
<principle>Physical ranges are element-specific. Always resolve the element before applying range checks.</principle>
<principle>Units must be normalized to the NFMD canonical unit system before comparison.</principle>
<principle>Report severity levels: CRITICAL (data corruption risk), WARNING (suspicious but possible), INFO (format suggestion).</principle>
</essential_principles>

<intake>
What validation do you need?

1. **Single record validation** — validate one NFMD parameter record (end-to-end)
2. **Batch validation** — validate a set of records from a file or query result
3. **ENDF format check** — verify ENDF-6 format compliance of a data file
4. **Unit consistency audit** — check unit consistency across a dataset
5. **Physical range audit** — check all values against known physical bounds
6. **Full audit** — run all validation layers on a dataset
</intake>

<routing>
| Response | Workflow |
|----------|----------|
| 1, "single", "record" | workflows/validate-single-record.md |
| 2, "batch", "set" | workflows/validate-batch.md |
| 3, "endf", "format" | workflows/validate-endf-format.md |
| 4, "unit", "consistency" | workflows/validate-units.md |
| 5, "range", "physical", "bounds" | workflows/validate-ranges.md |
| 6, "full", "audit", "all" | workflows/full-audit.md |

Before running any workflow, read references/canonical-units.md and references/physical-ranges.md for the validation constants.
</routing>

<validation_layers>
Validation operates in 4 ordered layers. Each layer produces findings independently.

**Layer 1 — Format Validation**
- ENDF-6 record structure compliance (80-column fixed width, material ID, MF/MT numbers)
- JSON schema validation for NFMD API records
- Required field presence checks

**Layer 2 — Unit Consistency**
- All values expressed in NFMD canonical units (see references/canonical-units.md)
- Cross-field unit agreement (e.g., if elastic constants are in GPa, bulk modulus must also be in GPa)
- Temperature and pressure units normalized

**Layer 3 — Physical Range Checks**
- Element-specific bounds for each property (see references/physical-ranges.md)
- Temperature range validation (0 K < T < melting point)
- Pressure range for given crystal structure
- Energy value sign conventions (cohesive energy negative in some conventions, positive in others)

**Layer 4 — Cross-Property Logic**
- Voigt-Reuss-Hill consistency: bulk modulus should approximate (C11 + 2*C12) / 3 for cubic crystals
- Elastic stability: C11 - C12 > 0, C11 + 2*C12 > 0, C44 > 0 for cubic
- Lattice constant vs density consistency (within 5% tolerance)
- Cohesive energy vs bulk modulus approximate relationship
</validation_layers>

<severity_levels>
| Level | Meaning | Example |
|-------|---------|---------|
| CRITICAL | Data is physically impossible or corrupt | Negative lattice constant, C11 < 0 for stable metal |
| WARNING | Value is outside typical range but not impossible | Lattice constant 2x expected value, unusual crystal structure |
| INFO | Format or convention suggestion | Non-canonical unit used, missing temperature specification |
</severity_levels>

<output_format>
Every validation produces a report with this structure:

```
ValidationReport:
  source: string          # File path or record ID
  timestamp: ISO-8601
  total_records: number
  findings:
    - severity: CRITICAL | WARNING | INFO
      layer: format | unit | range | cross-property
      field: string
      value: any
      message: string
      suggestion: string
  summary:
    critical: number
    warning: number
    info: number
    passed: number
    pass_rate: string      # e.g. "98.7%"
```
</output_format>

<reference_index>
- references/canonical-units.md — NFMD canonical unit system and conversion factors
- references/physical-ranges.md — Element-specific physical property bounds
- references/elastic-relations.md — Elastic stability criteria and Voigt-Reuss-Hill formulas
- references/endf-structure.md — ENDF-6 file format reference (MF/MT codes, record layout)
</reference_index>
