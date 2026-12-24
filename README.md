# hr-attrition-prediction
End-to-end employee attrition prediction on an imbalanced dataset: CRISP-DM, leak-free scikit-learn pipelines, stratified cross-validation and honest evaluation.

[Versión en español](README.es.md)

## Data

This project uses the "IBM HR Analytics Employee Attrition & Performance"
dataset, published on Kaggle by pavansubhash:
https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset

The dataset is fictional. According to its description, it was created by
IBM data scientists, so results do not describe real employees.

**License of the data:** Kaggle lists the database under the Open Database
License (ODbL) v1.0 and its contents under the Database Contents License
(DbCL) v1.0:
- https://opendatacommons.org/licenses/odbl/1-0/
- https://opendatacommons.org/licenses/dbcl/1-0/

The original file is included unmodified in `data/raw/` under those terms.
It is not covered by this repository's MIT license. Charts and tables in
this repository are produced works based on that database. The code
generates processed data in `data/processed/`, which is not redistributed.

## License

The source code in this repository is released under the MIT License
(see `LICENSE`). The dataset keeps its own licenses, described above.