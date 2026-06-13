<objective>Validate ENDF-6 format compliance of a nuclear data file.</objective>

<required_reading>
- references/endf-structure.md
</required_reading>

<process>
1. **Open file** — read line by line
2. **Record length check**: every line must be exactly 80 characters
3. **Field extraction**: parse columns 67-80 for MAT, MF, MT, NS
4. **Structure validation**:
   - Verify SEND records (NS=99999) exist at end of each MT section
   - Verify FEND records exist at end of each MF section
   - Verify MEND record at end of each MAT section
   - Verify TEND record at end of file
5. **Data field check**: verify 6 data fields of 11 chars each in columns 1-66
6. **HEAD record validation**: first record of each MT must have valid ZA, AWR
7. **Interpolation law check**: TAB1/TAB2 INT values must be 1-12
8. **Report**: list of format violations with line numbers and error descriptions
</process>

<success_criteria>
- Every record in the file checked
- All SEND/FEND/MEND/TEND boundaries verified
- Format violations listed with line numbers
</success_criteria>
