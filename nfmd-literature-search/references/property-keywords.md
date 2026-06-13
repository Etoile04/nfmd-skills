<objective>
Maps NFMD property names to search keywords used in academic databases. Use these terms when constructing search queries.
</objective>

<mappings>
<property nfmd_name="lattice_constant">
  <arxiv_query>"lattice constant" OR "lattice parameter" OR "equilibrium lattice" OR "lattice spacing"</arxiv_query>
  <pubmed_query>lattice constant[Title/Abstract]</pubmed_query>
  <scholar_query>"lattice constant" {element} {structure}</scholar_query>
  <materials_project_query>structure.energy_above_hull, structure.lattice</materials_project_query>
  <notes>Always specify crystal structure (bcc/fcc/hcp) in the query. Include temperature if looking for thermal expansion data.</notes>
</property>

<property nfmd_name="cohesive_energy">
  <arxiv_query>"cohesive energy" OR "binding energy" OR "atomization energy" OR "total energy"</arxiv_query>
  <pubmed_query>cohesive energy[Title/Abstract]</pubmed_query>
  <scholar_query>"cohesive energy" {element} DFT OR "ab initio"</scholar_query>
  <notes>DFT values may use different reference states (atom in vacuum). Check pseudopotential type (PAW, ultrasoft).</notes>
</property>

<property nfmd_name="bulk_modulus">
  <arxiv_query>"bulk modulus" OR "compression modulus" OR "equation of state" OR "EOS"</arxiv_query>
  <pubmed_query>"bulk modulus"[Title/Abstract]</pubmed_query>
  <scholar_query>"bulk modulus" {element} experimental OR measured</scholar_query>
  <materials_project_query>elasticity.K_VRH</materials_project_query>
  <notes>VRH (Voigt-Reuss-Hill) average is the standard. DFT values often 5-10% different from experiment.</notes>
</property>

<property nfmd_name="elastic_constants">
  <arxiv_query>"elastic constants" OR "elastic moduli" OR "stiffness tensor" OR "C11" OR "C12" OR "C44"</arxiv_query>
  <pubmed_query>"elastic constants"[Title/Abstract]</pubmed_query>
  <scholar_query>"elastic constants" {element} {structure} ab initio OR DFT OR experimental</scholar_query>
  <materials_project_query>elasticity.C11, elasticity.C12, elasticity.C44</materials_project_query>
  <notes>Specify full tensor for non-cubic: C11, C12, C13, C33, C44 for hcp. 9 independent for orthorhombic.</notes>
</property>

<property nfmd_name="vacancy_formation_energy">
  <arxiv_query>"vacancy formation energy" OR "vacancy energy" OR "point defect" OR "monovacancy"</arxiv_query>
  <scholar_query>"vacancy formation energy" {element} DFT OR experimental</scholar_query>
  <notes>Experimental values from positron annihilation or resistometry. DFT values depend on supercell size and k-point sampling.</notes>
</property>

<property nfmd_name="thermal_expansion">
  <arxiv_query>"thermal expansion" OR "thermal expansion coefficient" OR "CTE" OR "linear expansion"</arxiv_query>
  <scholar_query>"thermal expansion coefficient" {element} OR {compound} experimental</scholar_query>
  <notes>Specify temperature range. Linear CTE vs volumetric CTE. May need to specify crystal direction for anisotropic materials.</notes>
</property>

<property nfmd_name="melting_point">
  <arxiv_query>"melting point" OR "melting temperature" OR "solid-liquid" OR "liquidus"</arxiv_query>
  <scholar_query>"melting point" {element} OR {compound} experimental OR measured</scholar_query>
  <notes>For alloys, distinguish liquidus, solidus, and peritectic temperatures. Phase diagram data is essential.</notes>
</property>

<property nfmd_name="density">
  <arxiv_query>"density" OR "mass density" OR "X-ray density"</arxiv_query>
  <scholar_query>"density" {element} OR {compound} g/cm3 OR kg/m3</scholar_query>
  <notes>Can be calculated from lattice constant if structure is known. Check temperature specification.</notes>
</property>

<property nfmd_name="specific_heat">
  <arxiv_query>"specific heat" OR "heat capacity" OR "Cp" OR "Cv" OR "calorimetry"</arxiv_query>
  <scholar_query>"specific heat" OR "heat capacity" {element} OR {compound} J/mol/K</scholar_query>
  <notes>Distinguish Cp (constant pressure) from Cv (constant volume). Cv approaches 3R at high T (Dulong-Petit).</notes>
</property>
</mappings>

<element_keywords>
| Element | Additional Search Terms |
|---------|----------------------|
| U | "uranium", "actinide", "nuclear fuel" |
| Pu | "plutonium", "actinide", "MOX fuel" |
| Th | "thorium", "actinide", "thoria" |
| Zr | "zirconium", "cladding", "Zircaloy" |
| Fe | "iron", "steel", "ferritic", "austenitic", "RAFM" |
| W | "tungsten", "divertor", "plasma-facing" |
| UO2 | "urania", "urania", "nuclear fuel", "fuel pellet", "fluorite" |
| U-Zr | "U-Zr alloy", "metallic fuel", "EBR-II fuel" |
| UPuZr | "UPuZr", "metallic fuel", "fast reactor fuel" |
</element_keywords>
