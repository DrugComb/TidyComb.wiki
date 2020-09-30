# 1. study
Information about the data sources (publications or databases).

* **id**: The unique identifier for studies in [DrugComb](https://drugcomb.fimm.fi) database.
* **sname**: The study name used in [DrugComb]( https://drugcomb.fimm.fi). 
    * For data from publication, it is the name of the first author.
    * For data from public projects, it is the name of the project.
* **pubmed_id**: The article's unique identifier in [PubMed](https://www.ncbi.nlm.nih.gov/pubmed/) database.
* **title**: The title of the publication.
* **journal**: The journal where the article is published on.
* **year**: The publish date of the article, only the year is recorded.
* **doi**: _Digital Object Identifier_ of the article.
 
# 2. Assay 
Information about the drug response detection assay.

* **assay_id**: The unique identifier for assays in [DrugComb](https://drugcomb.fimm.fi) database.
* **assay_type**: The assay type of drug response detection experiment. (e.g. cell viability, caspase)
* **plate_format**: The plate format (number of wells per plate) used in drug screen experiment. (e.g. 384, 1536)
* **cell_per_well**: The number of cells put in each well.
* **detection_technology**: The technology used in experiment to detect drug response. (e.g. CellTiter-Glo, PrestoBlue, Caspase Glow)
* **negative_control**: The compound used as negative control in the assay. (e.g. DMSO)
* **negative_control_conc**: The concentration of negative control used in the assay.
* **positive_control**: The compound used as positive control in the assay. 
* **positive_control_conc**: The concentration of positive control used in the assay.
* **time_h**: The time from adding drugs to the response detecting measured by hour.

# 3. cell_line
Information about the cell lines used for drug response detection. (Data source: [Cellosaurus](https://web.expasy.org/cellosaurus/))

* **name**: The name of cell lines.
* **synonyms**: Other synonyms of the cell line.
* **cellosaurus_assession**: A unique accession number for cell line in ([Cellosaurus](https://web.expasy.org/cellosaurus/)) database.
* **disease_id**: The [NCI Thesaurus](https://ncithesaurus.nci.nih.gov/ncitbrowser/) entry code for the disease suffered by the individual from which the cell line originated.
* **id**: The unique identifier for cell lines in [DrugComb](https://drugcomb.fimm.fi) database.
* **tissue_id**: The unique identifier for tissues in [DrugComb](https://drugcomb.fimm.fi) database.
 
# 4. disease
Information about the disease suffered by the individual from which the tested cell line originated.

* **name**: The name of the disease.
* **id**: The [NCI Thesaurus](https://ncithesaurus.nci.nih.gov/ncitbrowser/) entry code for the disease.

# 5. tissue
Information about the original tissue of the tested cell line.

* **id**: The unique identifier for tissues in [DrugComb](https://drugcomb.fimm.fi) database.
* **tname**: The name of the tissue.

# 6. drug
Information about drugs archived in the database. (Data source: [PubChem](https://pubchem.ncbi.nlm.nih.gov/))

* **dname**: A commonly used name of the drug. (Usually picking the first record in 'synonym' data retrieved from PubChem database)
* **id**: The unique identifier for drugs in [DrugComb](https://drugcomb.fimm.fi) database.
* **chembl_id**: An unique identifier of drug in [ChEMBL](https://www.ebi.ac.uk/chembl/) database.
* **inchikey**: The hashed version of the IUPAC International Chemical Identifier (InChl), a textual identifier for chemical substances.
* **smiles**: The Simplified molecular input line entry specification (SMILES) of the drug.
* **cid**: The unique identifier of compounds in [PubChem](https://pubchem.ncbi.nlm.nih.gov/).
* **molecular_formula**: The molecular formula of the drug.
* **clinical_phase**: The highest clinical trial phase of the drug.
* **cid_m**: The unique identifier for merged compounds in [Stitch](http://stitch.embl.de/) database.
* **cid_s**: The unique identifier for individual compounds in [Stitch](http://stitch.embl.de/) database.
* **stitch_name**: The drug name for compounds used in 
* **drugbank_id**: The unique identifier for compounds in [DrugBank](https://www.drugbank.ca/)
* **kegg_id**: The unique identifier for compounds in [KEGG](https://www.genome.jp/kegg/) database.

# 7. response
Information about the drug response data.

* **block_id**: The unique identifier for drug combination blocks in [DrugComb](https://drugcomb.fimm.fi) database.
* **conc_c**: Concentration of the drug added in the _rows_ of combination block.
* **conc_r**: Concentration of the drug added in the _columns_ of combination block
* **inhibition**: The response of the cell to each drug combination. It is measured by _% inhibition of cell growth_. It is equal to (1 - cell viability).
* **synergy_zip**: The ZIP synergy score for each drug combination.
* **synergy_bliss**: The Bliss synergy score for each drug combination.
* **synergy_loewe**: The Loewe synergy score for each drug combination.
* **synergy_hsa**: The HSA synergy score for each drug combination.

# 8. summary
Summary data about the drug combination response.

* **block_id**: The unique identifier for drug combination blocks in [DrugComb](https://drugcomb.fimm.fi) database.
* **drug_row_id**: The DrugComb ID for the drug added along the row of combination response matrix. It links to "id" column in "drug" table.
* **drug_col_id**: The DrugComb ID for the drug added along the columns of combination response matrix. It links to "id" column in "drug" table.
* **cell_line_id**: The DrugComb ID for the cell line tested in the combination block. It links to "id" column in "cell_line" table.
* **conc_r_unit**: The unit used to measure the concentration of drug added in the row of combination block. 
* **conc_c_unit**: The unit used to measure the concentration of drug added in the column of combination block. 
* **synergy_zip**: The **average** ZIP synergy score of the combinations within a block.
* **synergy_bliss**: The **average** Bliss synergy score of the combinations within a block.
* **synergy_loewe**: The **average** Loewe synergy score of  the combinations within a block.
* **synergy_hsa**: The **average** HSA synergy score of  the combinations within a block.
* **ic50_row**: The relative IC50 of the drug added in the row of combination block.
* **ic50_col**: The relative IC50 of the drug added in the column of combination block.
* **ri_row**: The RI(relative inhibition) score of the drug added in the row of combination block.
* **ri_col**: The RI(relative inhibition) score of the drug added in the column of combination block.
* **css_row**: The CSS of the drug added in the row of combination block. (The IC50 of drug added in the column is used in calculation)
* **css_col**: The CSS of the drug added in the column of combination block. (The IC50 of drug added in the row is used in calculation)
* **S**: The synergy score calculated from CSS.
* **quality**: The quality of original data. If **not all** percentage inhibition values in the block range from -200 to 200, this column should be set as "bad". Otherwise, it should be empty or "NA".
* **css_ri**: The integrated CSS of the two drugs added in the combination block.

# 9. curve
Data about the fitted drug response curve.

* **block_id**: The unique identifier for drug combination blocks in [DrugComb](https://drugcomb.fimm.fi) database.
* **b**: The value of coefficient **b** from fitted model.
* **c**: The value of coefficient **c** from fitted model.
* **d**: The value of coefficient **d** from fitted model.
* **e**: The value of coefficient **e** from fitted model.
* **model**: The model which was used to fit the dose-response curve. ("L.4" or "LL.4")
* **drug_row_id**: The DrugComb ID for the drug added along the row of combination response matrix. It links to "id" column in "drug" table.
* **drug_col_id**: The DrugComb ID for the drug added along the columns of combination response matrix. It links to "id" column in "drug" table.

# 10. surface
* **conc_c**: Concentration of the drug added in the _rows_ of combination block.
* **conc_r**: Concentration of the drug added in the _columns_ of combination block
* **inhibition**: The response of the cell to each drug combination. It is measured by _% inhibition of cell growth_. It is equal to (1 - cell viability).
* **block_id**: The unique identifier for drug combination blocks in [DrugComb](https://drugcomb.fimm.fi) database.
* **synergy_zip**: The average synergy score of each drug combination estimated by _zip score_.
* **synergy_bliss**: The average synergy score of each drug combination estimated by _Bliss score_.
* **synergy_loewe**: The average synergy score of each drug combination estimated by _Loewe score_.
* **synergy_hsa**: The average synergy score of each drug combination estimated by _hsa score_.

# 11. source

* **block_id**: The unique identifier for drug combination blocks in [DrugComb](https://drugcomb.fimm.fi) database.
* **study_id**: The unique identifier for studies in [DrugComb](https://drugcomb.fimm.fi) database.
* **assay_id**: The unique identifier for assays in [DrugComb](https://drugcomb.fimm.fi) database.
