---
name: nfmd-literature-search
description: Searches nuclear material science literature across arXiv, IAEA NDS, PubMed, and domain-specific databases for physical property data, potential function parameters, and reference values. Use when a user needs to find publications, validate a data source, or locate reference values for nuclear fuel materials.
---

<objective>
Search, retrieve, and organize nuclear material science literature from specialized databases to support NFMD data validation, gap-filling, and reference value acquisition.
</objective>

<essential_principles>
<principle>Always start with the most specific nuclear data source (IAEA NDS, EXFOR) before falling back to general academic databases.</principle>
<principle>Record full citation metadata for every result: DOI, authors, year, journal, title.</principle>
<principle>Distinguish between experimental data, computational (DFT/MD) data, and review/compilation data.</principle>
<principle>For physical property searches, specify the element, property, and temperature range upfront to narrow results.</principle>
<principle>Never fabricate DOIs or citation data. If a source cannot be verified, mark it as "unverified".</principle>
</essential_principles>

<intake>
What literature do you need?

1. **Find reference values** — search for published physical property data for a specific element/material
2. **Validate a source** — verify a citation or data source exists and is reliable
3. **Search by topic** — find papers on a nuclear materials topic (e.g., "U-Zr phase diagram")
4. **Search by property** — find all papers reporting a specific property (e.g., elastic constants of W)
5. **Gap analysis sources** — find literature to fill gaps in the NFMD database
6. **Bibliography export** — compile a formatted bibliography from search results
</intake>

<routing>
| Response | Workflow |
|----------|----------|
| 1, "reference", "values" | workflows/find-reference-values.md |
| 2, "validate", "verify", "source" | workflows/validate-source.md |
| 3, "topic" | workflows/search-by-topic.md |
| 4, "property" | workflows/search-by-property.md |
| 5, "gap", "fill" | workflows/gap-analysis-search.md |
| 6, "bibliography", "export", "bibtex" | workflows/export-bibliography.md |
</routing>

<data_sources>
<source name="IAEA NDS" url="https://www-nds.iaea.org/" priority="1">
  International Atomic Energy Agency Nuclear Data Section.
  Best for: Evaluated nuclear data (ENDF/B, JEFF, JENDL, ROSFOND), EXFOR experimental data.
  Access: Public web, some datasets via REST API.
  Key databases: ENDF/B-VIII.0, JEFF-3.3, JENDL-5, EXFOR, ENSDF.
</source>

<source name="EXFOR" url="https://www-nds.iaea.org/exfor/" priority="1">
  Experimental nuclear reaction data. Comprehensive collection of neutron-induced reaction data.
  Best for: Experimental cross sections, resonance parameters.
  Access: Web interface, IAEA REST API.
</source>

<source name="arXiv" url="https://arxiv.org/" priority="2">
  Preprint server. Strong coverage of computational materials science.
  Best for: Recent DFT/MD studies, potential function development papers.
  Access: Public API (export.arxiv.org/api/query).
  Search tips: Use cond-mat.mtrl-sci, physics.comp-ph categories.
</source>

<source name="PubMed" url="https://pubmed.ncbi.nlm.nih.gov/" priority="2">
  Biomedical literature database. Limited but useful for radiation damage biology.
  Best for: Radiation effects on materials, nuclear medicine materials.
  Access: Public E-utilities API.
</source>

<source name="Google Scholar" url="https://scholar.google.com/" priority="3">
  General academic search. Broadest coverage but limited API access.
  Best for: Cross-referencing, finding obscure publications.
  Access: Web search (no official API, use with care).
</source>

<source name="NIST data" url="https://trc.nist.gov/" priority="2">
  NIST Thermodynamic Research Center. Standard reference data.
  Best for: Thermodynamic properties, phase diagrams.
  Access: Public web, some datasets downloadable.
</source>

<source name="Materials Project" url="https://materialsproject.org/" priority="2">
  Computational materials database with DFT calculations.
  Best for: Computed lattice constants, elastic constants, formation energies.
  Access: REST API (requires free API key).
</source>

<source name="OpenKIM" url="https://openkim.org/" priority="2">
  Knowledgebase of Interatomic Models. Potential function repository.
  Best for: Interatomic potential parameters, model comparisons.
  Access: Public API.
</source>
</data_sources>

<search_strategy>
For any search, follow this priority order:
1. **Domain-specific first**: IAEA NDS > EXFOR > OpenKIM > Materials Project
2. **Academic second**: arXiv > Google Scholar > PubMed
3. **Cross-reference**: Verify findings across at least 2 independent sources when possible

For physical property data specifically:
1. Check if evaluated data exists in ENDF/JEFF/JENDL libraries
2. Check EXFOR for experimental data
3. Check Materials Project for computed data
4. Search arXiv for recent computational studies
5. Search Google Scholar for any remaining gaps
</search_strategy>

<output_format>
Every search result must include:

```
LiteratureResult:
  title: string
  authors: string[]
  year: number
  journal_or_source: string
  doi: string | "unverified"
  url: string
  data_type: "experimental" | "computational" | "review" | "compilation" | "theory"
  relevance_score: number    # 0-1, how relevant to the query
  properties_mentioned: string[]  # e.g., ["C11", "C12", "bulk_modulus"]
  elements_covered: string[]      # e.g., ["U", "Zr"]
  notes: string
```
</output_format>

<reference_index>
- references/nuclear-data-glossary.md — Terms and abbreviations in nuclear data literature
- references/property-keywords.md — Search keywords mapped to NFMD property names
</reference_index>
