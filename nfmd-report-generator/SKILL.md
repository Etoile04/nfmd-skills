---
name: nfmd-report-generator
description: Generates standardized reports from nuclear material data — validation reports, data summaries, comparison tables, literature reviews, and dataset documentation. Use when output from NFMD analysis needs to be formatted into a structured, citable document.
---

<objective>
Generate publication-quality reports from NFMD data in standardized formats: validation summaries, property comparison tables, literature reviews, gap analyses, and dataset documentation.
</objective>

<essential_principles>
<principle>Every report includes metadata: generation timestamp, data source, record count, and the skill version.</principle>
<principle>All values in reports use NFMD canonical units (Angstrom, eV, GPa, K) with original units in footnotes if different.</principle>
<principle>Citations follow a consistent format — BibTeX keys are the authoritative reference identifier.</principle>
<principle>Reports are immutable artifacts — generate a new report rather than editing an existing one.</principle>
<principle>Tables use consistent column ordering: Element, Property, Value, Unit, Source, Year, Method.</pripline>
</essential_principles>

<intake>
What report do you need?

1. **Validation report** — summarize validation findings from nfmd-data-validation
2. **Property comparison** — compare computed vs experimental vs evaluated values for a property
3. **Element data sheet** — complete data profile for a single element/material
4. **Gap analysis report** — document missing data and recommended sources
5. **Dataset documentation** — describe a dataset for sharing or publication
6. **Custom report** — specify your own structure
</intake>

<routing>
| Response | Workflow |
|----------|----------|
| 1, "validation" | workflows/generate-validation-report.md |
| 2, "comparison", "compare" | workflows/generate-comparison-table.md |
| 3, "element", "data sheet", "profile" | workflows/generate-element-datasheet.md |
| 4, "gap", "analysis", "missing" | workflows/generate-gap-report.md |
| 5, "dataset", "documentation" | workflows/generate-dataset-doc.md |
| 6, "custom" | workflows/generate-custom-report.md |
</routing>

<report_metadata>
Every report begins with this metadata block:

```
ReportMetadata:
  title: string
  report_type: validation | comparison | datasheet | gap_analysis | dataset_doc | custom
  generated_at: ISO-8601
  generator: nfmd-report-generator
  data_source: string          # Database query, file path, or API endpoint
  record_count: number
  elements_covered: string[]
  properties_covered: string[]
  canonical_units: boolean     # true if all values in NFMD canonical units
  references: string[]         # BibTeX keys or DOIs cited
```
</report_metadata>

<output_formats>
| Format | Extension | Use Case |
|--------|-----------|----------|
| Markdown | .md | Default — human-readable, version-control friendly |
| LaTeX | .tex | Academic publication preparation |
| JSON | .json | Machine-readable, API consumption |
| CSV | .csv | Spreadsheet import, data analysis |
| BibTeX | .bib | Reference export only |
</output_formats>

<table_conventions>
All property data tables follow this convention:

| Column | Description | Required |
|--------|-------------|----------|
| Element | Chemical symbol (e.g., U, Zr) | Yes |
| Property | NFMD property name (e.g., lattice_constant) | Yes |
| Value | Numerical value in canonical unit | Yes |
| Unit | Canonical unit (e.g., A, eV, GPa, K) | Yes |
| Uncertainty | ± value or range, if available | No |
| Temperature | Measurement temperature in K | No |
| Crystal_Structure | Phase (e.g., bcc, fcc, hcp) | No |
| Source | Citation key or "computed" / "evaluated" | Yes |
| Year | Publication year | Yes |
| Method | DFT-PBE, experimental-ultrasound, etc. | No |
| Quality | NFMD quality grade (A/B/C/D) | No |
</table_conventions>

<quality_grades>
| Grade | Criteria |
|-------|----------|
| A | Verified by 3+ independent experimental sources, or evaluated library data |
| B | Verified by 1-2 experimental sources, or consistent DFT from 2+ groups |
| C | Single source (experimental or computational), within expected range |
| D | Unverified, outlier, or from unreliable source — requires review |
</quality_grades>

<reference_index>
- references/report-style-guide.md — Formatting and style conventions
- templates/ — Output templates for each report type
</reference_index>
