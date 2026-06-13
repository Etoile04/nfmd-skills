<objective>
ENDF-6 (Evaluated Nuclear Data File) format reference for format validation.
</objective>

<file_structure>
An ENDF file consists of materials (MAT numbers), each containing files (MF), each containing sections (MT).

<structure>
ENDF File = MAT section(s)
  MAT = MF section(s)
    MF = MT section(s)
      MT = Records (80-column fixed width)
</structure>
</file_structure>

<record_format>
Each ENDF record is exactly 80 characters:

| Columns | Field | Description |
|---------|-------|-------------|
| 1-66 | Data | Up to 6 data fields of 11 characters each |
| 67-70 | MAT | Material number |
| 71-72 | MF | File number |
| 73-75 | MT | Section number |
| 76-80 | NS | Sequence number within section |

Field format: 11 columns per data value, right-justified floating point or integer.
</record_format>

<key_mf_numbers>
| MF | Content |
|----|---------|
| 1 | Descriptive data and directory |
| 2 | Resonance parameter data |
| 3 | Reaction cross sections |
| 4 | Angular distributions |
| 5 | Energy distributions |
| 6 | Energy-angle distributions |
| 7 | Thermal neutron scattering law data |
| 8 | Radioactivity and decay data |
| 10 | Photon production cross sections |
| 12 | Photon production multiplicities |
| 13 | Photon cross sections |
| 14 | Photon angular distributions |
| 15 | Continuous photon energy spectra |
| 23 | Photo-atomic cross sections |
| 26 | Electro-atomic cross sections |
| 27 | Atomic form factors |
| 30 | Angular distributions (covariance) |
| 31 | Covariance data (covariance) |
| 33 | Covariance data (covariance) |
| 40 | Covariance data (covariance) |
</key_mf_numbers>

<key_mt_numbers>
| MT | Reaction |
|----|----------|
| 1 | Total neutron cross section |
| 2 | Elastic scattering |
| 4 | Inelastic scattering |
| 18 | Total fission |
| 102 | Radiative capture (n,gamma) |
| 103 | (n,p) |
| 107 | (n,alpha) |
| 201-207 | Damage energy production |
| 452 | Total neutron yield |
| 454 | Fission product yield (independent) |
| 459 | Fission product yield (cumulative) |
</key_mt_numbers>

<validation_rules>
1. **Record length**: Every record must be exactly 80 characters (no more, no less)
2. **MAT format**: 4-digit integer, right-justified in columns 67-70
3. **MF format**: 2-digit integer, right-justified in columns 71-72
4. **MT format**: 3-digit integer, right-justified in columns 73-75
5. **NS format**: 5-digit integer, right-justified in columns 76-80
6. **SEND record**: MAT/MF/MT = */*/MT with NS=99999 marks end of MT
7. **FEND record**: MAT/MF/MT = */*/* with NS=0 marks end of MF
8. **MEND record**: All zeros marks end of MAT
9. **TEND record**: All zeros with NS=99999 marks end of tape/file
10. **Data fields**: 6 fields per data record, each 11 chars wide, right-justified
11. **HEAD record**: First record of each MT section contains ZA, AWR, L1, L2, N1, N2
12. **CONT records**: Control records with 2 real + 4 integer fields
13. **LIST records**: NPL values in N2 records following a CONT record
14. **TAB1 records**: 1-D tabulated data with interpolation law
15. **TAB2 records**: 2-D tabulated data with secondary interpolation law
</validation_rules>

<common_errors>
| Error | Description | Detection |
|-------|-------------|-----------|
| Short record | Record < 80 chars | Column count check |
| Long record | Record > 80 chars | Column count check |
| Invalid MAT | Non-numeric MAT field | Regex check columns 67-70 |
| Missing SEND | MT section has no closing record | Look for NS=99999 |
| Broken interpolation | TAB1 with invalid interpolation scheme | INT check (1-12 valid) |
| ZA mismatch | ZA value doesn't match MAT | Cross-reference MF1/MT451 |
| Temperature units | Temperature in eV instead of K (or vice versa) | Check TEMP card against MF1/MT451 |
</common_errors>
