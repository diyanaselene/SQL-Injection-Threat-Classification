# SQL Injection Classification Using Synthetic Data

**COSC 3364 Final Project, Diana Gonzalez**

Llama 3 writes fake SQL-injection attacks, and simple fixed rules label them. A machine-learning model (XGBoost) trained on these fake attacks is then tested on a real attack dataset (Multi-Class SQLi, Kaggle).

## Folder layout
* `01` to `07` notebooks: the project, run in order
* `data/`: settings, real dataset, generated attacks and cleaned files
* `models/`: the trained model
* `results/`: scores and charts
* `docs/`: `notebook_guide.md` (what each notebook does) and `course_alignment.md` (links to the course slides)

## Run order
1. `01_config_and_setup`: settings and real dataset download
2. `02_synthetic_generation`: make fake attacks with Llama 3
3. `03_labeling_and_preprocessing`: label and clean the data
4. `04_real_dataset_and_label_audit`: check the real dataset's labels
5. `05_features_and_training`: train the model
6. `06_evaluation`: score the model
7. `07_demo`: live detection demo

## Key results
| Test set | Rows | Accuracy | Macro-F1 |
|---|---:|---:|---:|
| Real test set | 18,109 | 0.6698 | 0.5566 |
| Real rows where labels match our rules | 9,769 | 0.9472 | 0.633 |

Union and time-based attacks are detected well. Error-based and out-of-band score low, mostly because the real dataset labels them differently from the standard definitions.

## Google Colab note
Put the project in Google Drive under My Drive in a folder named `sqli-synthetic-notebooks`. If you use another name, change `COLAB_PROJECT_DIR` in the first code cell.
