<objective>
Element-specific physical property ranges for nuclear material validation. Values are approximate typical ranges at room temperature (293 K) and zero pressure unless noted.
</objective>

<usage>
For a given element and property, check if the value falls within [min, max]. Values outside range trigger a WARNING. Values outside [hard_min, hard_max] trigger CRITICAL.

- **min/max** — typical range for well-characterized measurements or DFT calculations
- **hard_min/hard_max** — physically implausible beyond these bounds
</usage>

<metals>
<element symbol="U" name="Uranium" z="92">
  <property name="lattice_constant" unit="A" min="2.76" max="3.18" hard_min="2.0" hard_max="4.5" note="alpha-U orthorhombic a=2.85, b=5.87, c=4.95" />
  <property name="cohesive_energy" unit="eV/atom" min="4.0" max="6.0" hard_min="1.0" hard_max="10.0" />
  <property name="bulk_modulus" unit="GPa" min="90" max="135" hard_min="30" hard_max="250" />
  <property name="C11" unit="GPa" min="200" max="300" hard_min="50" hard_max="500" />
  <property name="C12" unit="GPa" min="80" max="160" hard_min="20" hard_max="300" />
  <property name="C44" unit="GPa" min="70" max="130" hard_min="20" hard_max="250" />
  <property name="melting_point" unit="K" min="1400" max="1410" hard_min="1000" hard_max="2000" />
  <property name="density" unit="g/cm^3" min="18.5" max="19.2" hard_min="15.0" hard_max="22.0" />
  <property name="vacancy_formation_energy" unit="eV" min="1.5" max="2.5" hard_min="0.5" hard_max="5.0" />
</element>

<element symbol="Pu" name="Plutonium" z="94">
  <property name="lattice_constant" unit="A" min="3.0" max="3.35" hard_min="2.2" hard_max="4.8" note="delta-Pu fcc a=4.64 (different phase)" />
  <property name="cohesive_energy" unit="eV/atom" min="3.0" max="5.0" hard_min="1.0" hard_max="10.0" />
  <property name="bulk_modulus" unit="GPa" min="30" max="70" hard_min="10" hard_max="150" />
  <property name="melting_point" unit="K" min="900" max="920" hard_min="500" hard_max="1200" />
  <property name="density" unit="g/cm^3" min="15.0" max="20.0" hard_min="12.0" hard_max="23.0" />
  <property name="vacancy_formation_energy" unit="eV" min="0.5" max="2.0" hard_min="0.2" hard_max="4.0" />
</element>

<element symbol="Th" name="Thorium" z="90">
  <property name="lattice_constant" unit="A" min="5.0" max="5.12" hard_min="3.5" hard_max="6.5" note="fcc a=5.08" />
  <property name="cohesive_energy" unit="eV/atom" min="5.5" max="7.0" hard_min="2.0" hard_max="12.0" />
  <property name="bulk_modulus" unit="GPa" min="50" max="70" hard_min="20" hard_max="150" />
  <property name="melting_point" unit="K" min="2000" max="2030" hard_min="1500" hard_max="2500" />
  <property name="density" unit="g/cm^3" min="11.0" max="12.0" hard_min="8.0" hard_max="15.0" />
</element>

<element symbol="Zr" name="Zirconium" z="40">
  <property name="lattice_constant" unit="A" min="3.2" max="3.25" hard_min="2.5" hard_max="4.5" note="hcp a=3.23, c=5.15" />
  <property name="cohesive_energy" unit="eV/atom" min="6.0" max="7.0" hard_min="3.0" hard_max="10.0" />
  <property name="bulk_modulus" unit="GPa" min="85" max="105" hard_min="30" hard_max="200" />
  <property name="C11" unit="GPa" min="130" max="160" hard_min="50" hard_max="300" />
  <property name="C12" unit="GPa" min="60" max="80" hard_min="20" hard_max="200" />
  <property name="C44" unit="GPa" min="40" max="55" hard_min="10" hard_max="150" />
  <property name="melting_point" unit="K" min="2120" max="2140" hard_min="1500" hard_max="2600" />
  <property name="density" unit="g/cm^3" min="6.4" max="6.6" hard_min="4.0" hard_max="9.0" />
  <property name="thermal_expansion" unit="1e-6/K" min="4.0" max="7.0" hard_min="1.0" hard_max="15.0" />
</element>

<element symbol="Fe" name="Iron" z="26">
  <property name="lattice_constant" unit="A" min="2.82" max="2.88" hard_min="2.2" hard_max="3.8" note="bcc a=2.87" />
  <property name="cohesive_energy" unit="eV/atom" min="4.0" max="4.5" hard_min="2.0" hard_max="8.0" />
  <property name="bulk_modulus" unit="GPa" min="160" max="180" hard_min="50" hard_max="350" />
  <property name="C11" unit="GPa" min="220" max="245" hard_min="80" hard_max="400" />
  <property name="C12" unit="GPa" min="130" max="150" hard_min="40" hard_max="300" />
  <property name="C44" unit="GPa" min="110" max="125" hard_min="30" hard_max="250" />
  <property name="melting_point" unit="K" min="1800" max="1815" hard_min="1200" hard_max="2200" />
  <property name="density" unit="g/cm^3" min="7.8" max="7.9" hard_min="5.0" hard_max="10.0" />
  <property name="vacancy_formation_energy" unit="eV" min="1.4" max="2.0" hard_min="0.5" hard_max="4.0" />
  <property name="thermal_expansion" unit="1e-6/K" min="10.0" max="13.0" hard_min="3.0" hard_max="20.0" />
</element>

<element symbol="W" name="Tungsten" z="74">
  <property name="lattice_constant" unit="A" min="3.14" max="3.18" hard_min="2.5" hard_max="4.2" note="bcc a=3.16" />
  <property name="cohesive_energy" unit="eV/atom" min="7.5" max="9.0" hard_min="4.0" hard_max="14.0" />
  <property name="bulk_modulus" unit="GPa" min="290" max="330" hard_min="100" hard_max="500" />
  <property name="C11" unit="GPa" min="500" max="540" hard_min="200" hard_max="800" />
  <property name="C12" unit="GPa" min="190" max="220" hard_min="80" hard_max="400" />
  <property name="C44" unit="GPa" min="150" max="165" hard_min="50" hard_max="300" />
  <property name="melting_point" unit="K" min="3600" max="3700" hard_min="2500" hard_max="4500" />
  <property name="density" unit="g/cm^3" min="19.0" max="19.4" hard_min="15.0" hard_max="23.0" />
  <property name="vacancy_formation_energy" unit="eV" min="3.0" max="4.0" hard_min="1.0" hard_max="7.0" />
</element>
</metals>

<alloys_and_compounds>
<system name="U-Zr">
  <property name="lattice_constant" unit="A" min="2.8" max="3.5" hard_min="2.0" hard_max="5.0" note="Interpolates between U and Zr; depends on composition" />
  <property name="density" unit="g/cm^3" min="6.0" max="19.0" hard_min="4.0" hard_max="22.0" note="Linear interpolation by atomic fraction approximate" />
</system>

<system name="UO2">
  <property name="lattice_constant" unit="A" min="5.44" max="5.50" hard_min="4.5" hard_max="6.5" note="Fluorite structure" />
  <property name="bulk_modulus" unit="GPa" min="200" max="250" hard_min="80" hard_max="400" />
  <property name="melting_point" unit="K" min="3100" max="3150" hard_min="2500" hard_max="3800" />
  <property name="density" unit="g/cm^3" min="10.5" max="11.0" hard_min="8.0" hard_max="13.0" />
  <property name="thermal_expansion" unit="1e-6/K" min="8.0" max="12.0" hard_min="3.0" hard_max="20.0" />
</system>
</alloys_and_compounds>

<universal_rules>
1. **Temperature dependence**: Properties at T > 0 K may differ from room-temperature values. Apply thermal correction factors where available.
2. **Pressure dependence**: Properties at high pressure (> 1 GPa) may differ significantly. Flag ambient-pressure ranges applied to high-pressure data.
3. **Phase transitions**: Some elements have multiple crystal phases (e.g., alpha-U vs gamma-U). The correct range depends on the phase.
4. **DFT accuracy**: First-principles calculations may systematically deviate from experiment. Allow wider ranges for computational data.
5. **Unknown elements**: If the element is not in this table, apply generic metal ranges as WARNING-level bounds and flag for expert review.
</universal_rules>
