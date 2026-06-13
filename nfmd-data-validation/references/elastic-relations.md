<objective>
Elastic stability criteria and cross-property relationships used in Layer 4 validation.
</objective>

<cubic_elastic_stability>
For cubic crystals (e.g., bcc Fe, bcc W, fcc Al), the elastic constants must satisfy:

<condition label="C11 - C12 > 0" severity="CRITICAL" />
<condition label="C11 + 2*C12 > 0" severity="CRITICAL" />
<condition label="C44 > 0" severity="CRITICAL" />

Derived quantities:
<derived name="Voigt bulk modulus">B_V = (C11 + 2*C12) / 3</derived>
<derived name="Voigt shear modulus">G_V = (C11 - C12 + 3*C44) / 5</derived>
<derived name="Reuss shear modulus">5 / G_R = 4 / (C11 - C12) + 3 / C44</derived>
<derived name="VRH shear modulus">G_VRH = (G_V + G_R) / 2</derived>
<derived name="Young's modulus">E = 9 * B * G / (3*B + G)</derived>
<derived name="Poisson's ratio">nu = (3*B - 2*G) / (2 * (3*B + G))</derived>
</cubic_elastic_stability>

<hcp_elastic_stability>
For hcp crystals (e.g., Zr, Ti), the elastic constants must satisfy:

<condition label="C11 > |C12|" severity="CRITICAL" />
<condition label="2*C13 + C33 > 0 (with C13^2 condition)" severity="CRITICAL" />
<condition label="C44 > 0" severity="CRITICAL" />
<condition label="C66 > 0 (C66 = (C11 - C12)/2)" severity="CRITICAL" />
<condition label="(C11 + C12)*C33 > 2*C13^2" severity="CRITICAL" />

Derived quantities:
<derived name="Voigt bulk modulus">B_V = (2*C11 + C12 + 2*C13 + C33) / 9</derived>
</hcp_elastic_stability>

<orthorhombic_stability>
For orthorhombic crystals (e.g., alpha-U), stability requires all 9 independent elastic constants to satisfy:

<condition label="Cii > 0 for i=1..6" severity="CRITICAL" />
<condition label="All 3x3 minors of the 6x6 stiffness matrix have positive determinants" severity="CRITICAL" />
</orthorhombic_stability>

<cross_property_checks>
<check name="Bulk modulus vs elastic constants" tolerance="15%">
  For cubic: B should approximate (C11 + 2*C12) / 3 within 15%
  Deviation > 15% is WARNING, > 30% is CRITICAL
</check>

<check name="Density vs lattice constant" tolerance="5%">
  For cubic: rho_calc = (n_atoms * atomic_mass) / (N_A * a^3)
  Compare with reported density. Deviation > 5% is WARNING.
  For hcp: rho_calc = (n_atoms * atomic_mass) / (N_A * a^2 * c * sqrt(3)/2)
</check>

<check name="Poisson's ratio range" tolerance="0">
  Poisson's ratio must be in range [0.0, 0.5] for isotropic materials
  nu > 0.5 or nu < 0 is CRITICAL
  nu > 0.45 is WARNING (approaching incompressible)
</check>

<check name="Cohesive energy vs bulk modulus" tolerance="50%">
  Approximate relationship: E_coh ~ 10 * B * V_atom / N_A
  This is a very rough check. Only flag > 50% deviation as INFO.
</check>
</cross_property_checks>

<element_specific>
<element symbol="Fe" structure="bcc">
  <expected C11="230" C12="135" C44="116" B="174" unit="GPa" />
</element>
<element symbol="W" structure="bcc">
  <expected C11="523" C12="205" C44="161" B="311" unit="GPa" />
</element>
<element symbol="Zr" structure="hcp">
  <expected C11="144" C12="73" C13="65" C33="165" C44="33" C66="36" B="97" unit="GPa" />
</element>
<element symbol="U" structure="orthorhombic (alpha)">
  <expected C11="215" C12="46" C13="22" C22="199" C23="108" C33="267" C44="124" C55="73" C66="74" B="113" unit="GPa" />
</element>
</element_specific>
