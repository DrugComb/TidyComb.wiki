[[_TOC_]]


---

 ![46v4exhg.png](/.attachments/46v4exhg-4edcd8e7-7ee5-4091-8962-709a048d7586.png)

---

# 1. study
Information about the data sources (publications or databases).

* **block_id**: DrugComb's interaction block identifier, a non-zero integer for a unique _drug interaction block_ archived in database. 
* **id**: DrugComb's study identifier, a non-zero integer for a unique _study_ archived in database.
* **name**: DrugComb's study name. 
    * For data from publication, it is the name of the first author.
    * For data from public projects, it is the name of the project.
* **pubmed_id**: The article's unique identifier in [PubMed](https://www.ncbi.nlm.nih.gov/pubmed/) database. Recorded if the data comes from publication.
* **title**: The title of the publication. Recorded if the data comes from publication.
* **journal**: The journal where the article is published on. Recorded if the data comes from publication.
* **year**: The publish date of the article, only the year is recorded. Recorded if the data comes from publication.
* **doi**: _Digital Object Identifier_ of the article. Recorded if the data comes from publication.
 
# 2. Assay 
Information about the drug response detection assay.

* **study_id**: DrugComb's assay identifier, a non-zero integer for a unique _assay_ archived in database. 
* **type**: The assay type of drug response detection experiment. (e.g., cell viability)
* **plate_format**: The plate format used in drug screen experiment.
* **detection_technology**: The technology used in experiment to detect drug response.(e.g., CellTiter-Glo)
* **negative_control**: The compound used as negative control in the assay. (e.g., DMSO)
* **negative_control_conc**: The concentration of negative control assay.
* **positive_control**: The compound used as positive control in the assay. 
* **positive_control_conc**: The concentration of positive control used in the assay.
* **time_h**: Thetime from adding drugs to the response detecting measured by hour.

# 3. cell_line
Information about the cell lines used for drug response detection. (Data source: [Cellosaurus](https://web.expasy.org/cellosaurus/))

* **name**: The name of cell lines.
* **synonyms**: Other synonyms of the cell line.
* **cellosaurus_assession**: A unique accession number for cell line in ([Cellosaurus](https://web.expasy.org/cellosaurus/)) database.
* **disease_id**: The NCI Thesaurus entry code for the disease suffered by the individual from which the cell line originated.
* **id**: DrugComb's cell line identifier, a non-zero integer for a unique _cell line_ archived in the database.
* **tissue_id**: DrugComb's tissue identifier, a non-zero integer for a unique _tissue_ archived in database.

# 4. disease
Information about the disease suffered by the individual from which the tested cell line originated.

* **name**: The name of the disease.
* **id**: The NCI Thesaurus entry code for the disease.

# 5. tissue
Information about the original tissue of the tested cell line.

* **id**: DrugComb's tissue identifier, a non-zero integer for a unique _tissue_ archived in database.
* **name**: The name of the tissue.

# 6. drug
Information about drugs archived in the database. (Data source: [PubChem](https://pubchem.ncbi.nlm.nih.gov/))

* **name**: A commonly used name of the drug. (Usually picking the first record in 'synonym' data retrieved from PubChem database)
* **id**: DrugComb's drug identifier, a non-zero integer for a unique _drug_ archived in the database. 
* **chembl_id**: An unique identifier of drug in [ChEMBL](https://www.ebi.ac.uk/chembl/) database.
* **inchikey**: The hashed version of the IUPAC International Chemical Identifier (InChl), a textual identifier for chemical substances.
* **smiles**: The Simplified molecular input line entry specification (SMILES) of the drug.
* **cid**: The unique identifier of compounds in [PubChem](https://pubchem.ncbi.nlm.nih.gov/).
* **molecular_formula**: The molecular formula of the drug.
* **clinical_phase**: The highest clinical trial phase of the drug.

# 7. response
Information about the drug response data.

* **block_id**: DrugComb's interaction block identifier, a non-zero integer for a unique _drug interaction block_ archived in database. 
* **conc_c**: Concentration of the drug added in the _rows_ of interaction block.
* **conc_r**: Concentration of the drug added in the _columns_ of interaction block
* **inhibition**: The response of the cell to each drug combination. It is measured by _% inhibition of cell growth_. It is equal to (1 - cell viability).
* **synergy_zip**: The ZIP synergy score for each drug combination.
* **synergy_bliss**: The Bliss synergy score for each drug combination.
* **synergy_loewe**: The Loewe synergy score for each drug combination.
* **synergy_hsa**: The HSA synergy score for each drug combination.

# 8. summary
Summary data about the drug combination response.

* **block_id**: DrugComb's interaction block identifier, a non-zero integer for a unique _drug interaction block_ archived in database. 
* **ic50_row**: The IC50 of the drug added in the row of interaction block.
* **ic50_col**: The IC50 of the drug added in the column of interaction block.
* **css**: The integrated CSS of the two drugs added in the interaction block.
* **dss_row**: The DSS(drug sensitivity scoring) of the drug added in the row of interaction block.
* **dss_col**: The DSS(drug sensitivity scoring) of the drug added in the column of interaction block.
* **css_row**: The CSS of the drug added in the row of interaction block. (The IC50 of drug added in the column is used in calculation)
* **css_col**: The CSS of the drug added in the column of interaction block. (The IC50 of drug added in the row is used in calculation)
* **synergy_zip**: The **average** ZIP synergy score of the combinations within a block.
* **synergy_bliss**: The **average** Bliss synergy score of the combinations within a block.
* **synergy_loewe**: The **average** Loewe synergy score of  the combinations within a block.
* **synergy_hsa**: The **average** HSA synergy score of  the combinations within a block.
* **drug_row_id**: The *drug_id* of the drug added in the row of interaction block.
* **drug_col_id**: The *drug_id* of the drug added in the column of interaction block.
* **cell_line_id**: DrugComb's cell line identifier, a non-zero integer for a unique _cell line_ archived in database.
* **conc_r_unit**: The unit used to measure the concentration of drug added in the row of interaction block. 
* **conc_c_unit**: The unit used to measure the concentration of drug added in the column of interaction block. 

# 9. curve
Data about the fitted drug response curve.

* **block_id**: DrugComb's interaction block identifier, a non-zero integer for a unique _drug interaction block_ archived in database. 
* **b**: The value of coefficient **b** from fitted model.
* **c**: The value of coefficient **c** from fitted model.
* **d**: The value of coefficient **d** from fitted model.
* **e**: The value of coefficient **e** from fitted model.
* **model**: The model which was used to fit the dose-response curve.
* **drug_row_id**: The *drug_id* of the drug added in the row of interaction block.
* **drug_col_id**: The *drug_id* of the drug added in the column of interaction block.

# 10. surface
* **conc_c**: Concentration of the drug added in the _rows_ of interaction block.
* **conc_r**: Concentration of the drug added in the _columns_ of interaction block
* **inhibition**: The response of the cell to each drug combination. It is measured by _% inhibition of cell growth_. It is equal to (1 - cell viability).
* **block_id**: DrugComb's interaction block identifier, a non-zero integer for a unique _drug interaction block_ archived in database. 
* **synergy_zip**: The average synergy score of each drug combination estimated by _zip score_.
* **synergy_bliss**: The average synergy score of each drug combination estimated by _Bliss score_.
* **synergy_loewe**: The average synergy score of each drug combination estimated by _Loewe score_.
* **synergy_hsa**: The average synergy score of each drug combination estimated by _hsa score_.
