# Notebook

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/PoiLson/contextual-word-representations/blob/main/data_processing_eda/data_processing_eda.ipynb)
  

# Dataset

We are using the [Word-in-Context (WiC) dataset](https://pilehvar.github.io/wic/), which contains 3 folders:
* dev
* test
* train

Each of them contain two .txt files, one containg the data and one containing the ground truth for each data.

## Data Processing 

We want to analyze the WiC dataset, its characteristics, labels, sentence lengths and target words.


| Split | Purpose | Pairs | True Labels (T) | False Labels (F) | Class balance |
| --- | --- | --- | --- | --- | --- |
| ```dev``` | Validation Set | 638 | 319 | 319| 50% / 50% |
| ```test``` | Test Set | 1400 | 700 | 700 | 50% / 50% |
| ```train``` | Training Set | 5428 | 2714 | 2714 | 50% / 50% |

how many are verbs and how many are nouns?



## EDA
