# nfmd-skills

Claude / Paperclip agent skills for the **NFMD** (Nuclear Fuel Materials Data) domain.

This repository is a **skills monorepo**: each top-level directory is one skill, structured as
`SKILL.md` (router) plus `workflows/`, `references/`, and `templates/` support files.

## Skills

| Skill | Purpose | Files |
| --- | --- | --- |
| `nfmd-data-validation` | 4-layer validation (format → units → ranges → cross-property) for nuclear-fuel-material records; ENDF-6 structure; element bounds (U/Pu/Th/Zr/Fe/W/UO2/U-Zr). | 12 |
| `nfmd-literature-search` | Search 8 sources (IAEA NDS, EXFOR, arXiv, PubMed, NIST, Materials Project, OpenKIM, Scholar) for reference values and gap analysis. | 9 |
| `nfmd-report-generator` | Generate validation / comparison / element-datasheet / gap / dataset reports in md/LaTeX/JSON/CSV, graded A–D. | 10 |

## Composition flow

```
nfmd-literature-search  →  nfmd-data-validation  →  nfmd-report-generator
  (find sources)            (validate records)        (produce reports)
```

## Layout

```
nfmd-skills/
├── nfmd-data-validation/   # SKILL.md + workflows/ + references/ + templates/
├── nfmd-literature-search/ # SKILL.md + workflows/ + references/
└── nfmd-report-generator/  # SKILL.md + workflows/ + references/ + templates/
```

## Install (Paperclip company skill library)

```bash
curl -X POST "$PAPERCLIP_API_URL/api/companies/$PAPERCLIP_COMPANY_ID/skills/import" \
  -H "Authorization: Bearer $PAPERCLIP_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"source":"https://github.com/Etoile04/nfmd-skills"}'
```

Or target a single skill with the `org/repo/skill-name` key:

```bash
-d '{"source":"Etoile04/nfmd-skills/nfmd-data-validation"}'
```
