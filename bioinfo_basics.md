# Time Management
* Date: 2020-01-19
* Start: 10:28
* End: --:--
* Time Used: --min
# Objectives
* Review bioinformatics basics section.
# Progress
* 
# Conclusion and Outlook
* 
# Notes
1. Abstraction of Bioinformatics
* First step in making biology computable. Its value relies on our ability to map it back to biological entities
* Problems: Abstractions may not be
  * Rich enough
  * Ambiguous
  * Unique
* Examples
| entities  | Abstraction | DB |
| ------------- | ------------- | ------------- | 
| Polymer  | 20 letter aa code  | Genbank, GenPept, RefSeq | 
| Molecular conformation   | XYZ coordinates, matrices  | PDB | 
| Molecular interactions  | node-edge graphs  | STRING, IntAct | 
| Function  | Ontology, DAG  | Gene Ontology | 
| Taxonomy  | Hierarchy  | NCBI/EBI/DDBJ/Taxon | 
| Evolutionary relationship  | Tree  | TreeBase | 
* Structuring an abstraction
  * define labels -> unique
     * numerically controlled vocabularies
     * synonym constrained vocabularies
  * structure relationships
     * ontologies: set of terms + relationships b/w
2. Storing data
* Ways to store data
  * .txt
  * spreadsheets
  * R (df)
  * MySQL
* Datamodel
3. Bioinformatics databases
* Types
  * Primary: archives of experimental results
     * GenBank, dbEST, PDB, PubMed
  * Secondary: curate compilations, and interpretations
     * SwissProt, RefSeq, UniGene, PDBsum, KEGG, OMIM
4. NCBI database and services
* Searching
  * boolean operators: `AND`, `OR`, `NOT`
  * wildcards: `*`
  * limits
  * filters
  * search by keyword
  * search by gene/protein name
  * restrict a search to particular organism
# References
