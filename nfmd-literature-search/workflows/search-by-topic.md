<objective>Search for papers on a nuclear materials topic (e.g., "U-Zr phase diagram", "EAM potential for uranium").</objective>

<required_reading>
- references/property-keywords.md
- references/nuclear-data-glossary.md
</required_reading>

<process>
1. **Parse the topic** into structured components:
   - Element(s) or compound
   - Property or phenomenon
   - Method (if specified)
2. **Construct search queries** using property-keywords.md:
   - arXiv query with category filters
   - Google Scholar query with exact phrases
   - IAEA NDS topic search
3. **Execute searches** in priority order:
   - arXiv (recent preprints, computational focus)
   - Google Scholar (comprehensive, older papers)
   - Domain databases (IAEA NDS, EXFOR for specific data)
4. **Deduplicate results** by DOI or title similarity
5. **Rank by relevance** to the specific topic
6. **Format output** using LiteratureResult structure
</process>

<success_criteria>
- At least 5 relevant results (or explanation if topic is too narrow)
- Results cover both classic and recent work
- Each result has complete metadata
</success_criteria>
