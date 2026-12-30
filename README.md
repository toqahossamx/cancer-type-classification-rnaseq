# Cancer type classification from gene activity

Predicting which of **32 cancer types** a tumor is, from its RNA-seq gene activity. The model is trained on TCGA and also tested on CPTAC-3, a different project.

## Results

| Test | Patients | Accuracy | Macro-F1 |
|---|---|---|---|
| Hidden TCGA patients (32 cancers) | 1,530 | **96.8%** | 0.950 |
| CPTAC-3, another project (10 cancers) | 1,742 | **83.9%** | 0.859 |

- **Final model:** an MLP with layers 3,000 → 512 → 128 → 32.
- **It is practically tied with a simple linear model**, so we do not claim that the neural network is better.
- **Most CPTAC-3 mistakes (78%) are in two cancers:** GBM (confused with LGG, also brain) and STAD (confused with colon and pancreas). On the other eight, accuracy is 95.6%.

## Pipeline

1. Read the RNA-seq files and check every label against the official GDC database
2. Build one table (10,195 patients × 19,962 protein-coding genes) and apply log2(TPM + 1)
3. Split the patients 70 / 15 / 15, keeping the class proportions
4. Keep the 3,000 most variable genes and standardize them, using training patients only
5. Compare a linear model, an MLP and a 1D CNN, on genes and on autoencoder features
6. Tune with random search, then grid search (3-fold cross-validation)
7. Test on hidden TCGA patients, then on CPTAC-3

## How to run

1. Open `cancer-type-classification-tcga-and-cptac-3.ipynb` in Kaggle.
2. Attach the dataset [ahmedhamdi906/tcga-pancan](https://www.kaggle.com/datasets/ahmedhamdi906/tcga-pancan).
3. Turn on GPU and Internet, then *Save & Run All*. It takes about an hour.

CPTAC-3 is downloaded automatically from the [GDC](https://portal.gdc.cancer.gov/projects/CPTAC-3).

## Limitations

- Only 10 of the 32 cancers were tested outside TCGA.
- Rare cancers have very few test patients.
- CPTAC-3 does not give the exact kidney cancer type, so those patients are counted as KIRC.

This was a university team project. It is not a medical tool.
