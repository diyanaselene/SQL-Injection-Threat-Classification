# Notebook Guide: SQL Injection Classification Using Synthetic Data

**COSC 3364 Final Project, Diana Gonzalez.** A short walk-through of the seven notebooks and their cells.

## Key terms
| Term | Meaning |
|---|---|
| SQL injection (SQLi) | Sending harmful SQL through an input so the database runs it |
| Payload | One injected string, e.g. `' OR 1=1 --` |
| Signature rule | A regex pattern that spots one attack type |
| Synthetic data | Attacks written by Llama 3, used only for training and validation |
| Leakage | Test data slipping into training; prevented by removing overlaps |
| TF-IDF n-grams | Counts of short character sequences, weighted by rarity |
| XGBoost | A decision-tree model that learns from labeled examples |
| Macro-F1 | The average F1 of all classes, so every class counts equally |

## Classes
| Class | What it does | Typical signature |
|---|---|---|
| union_based | Adds rows from other tables to the page | `UNION SELECT` |
| error_based | Forces database errors that reveal data | `EXTRACTVALUE`, `CONVERT(INT,…)` |
| boolean_based | Asks true/false questions, or makes a condition always true | `AND 1=1`, `OR 'a'='a'` |
| time_based | Reads answers from response delays | `SLEEP(5)`, `WAITFOR DELAY` |
| out_of_band | Sends data out another way (email, DNS, HTTP) | `LOAD_FILE('\\host')`, `UTL_HTTP`, `xp_sendmail` |

## Common cells
* **Colab setup** (first code cell). Connects Drive and opens the project folder on Colab; does nothing elsewhere.
* **Setup** (02-07). Loads `data/config.json` from 01, with a clear error if it is missing.

## 01 · Configuration and Setup
Holds all settings, checks them, and gets the real dataset.

| Cell | What it does |
|---|---|
| 1. Settings | The only cell to edit: seed, `SAMPLES_PER_CLASS = 1000`, the five classes and their definitions, generation, Ollama model (`llama3`), data, features, model and paths. |
| 2. Check and save settings | Checks every value and stops with a `ConfigError` naming a bad one. Creates folders, saves `data/config.json`, checks packages. |
| 3. Real dataset | Downloads the dataset if missing, checks its SHA-256 and its labels. |

## 02 · Synthetic Data Generation
Asks Llama 3 for attack examples and saves them to `data/synthetic/raw_generated.jsonl`.

| Cell | What it does |
|---|---|
| 1. Setup | Loads the settings. |
| 2. Ollama client and prompt | Stops with `OllamaUnavailableError` if Ollama or the model is missing. The prompt gives the class definition plus random database, input-location and style hints. |
| 3. Reading replies and retrying | Pulls attack strings out of each reply; retries empty, refused or failed replies. |
| 4. Generation loop | Fills each class to `samples_per_class × oversample`, skipping near-duplicates. Saves after every batch, so a re-run continues where it stopped. |
| 5. Run generation | Runs the loop, prints a report and shows a few samples. |

## 03 · Labeling and Cleaning
Labels every example with fixed rules and builds the training, validation and test files.

| Cell | What it does |
|---|---|
| 1. Class definitions | One line: the rules follow standard SQLi definitions (OWASP, PortSwigger, sqlmap). |
| 2. Rule labeler | Checks rules in order (out-of-band > union > time > error > boolean); the first match wins. |
| 3. Cleaning helpers | Decoding, normalising, near-duplicate keys, cleaning, and loaders for both datasets. |
| 4. Build the datasets | Drops examples whose rule label differs from the requested class, removes overlap with the real data, keeps 1000 per class, splits train/validation and saves the files. |

## 04 · Label Check of the Real Dataset
Checks whether the real labels match our rules.

| Cell | What it does |
|---|---|
| 1. Dataset label vs. rule label | Table and heatmap of dataset label against rule label, per-class agreement, and the size of the matching subset. |
| 2. Findings | Union (~99%) and time (~93%) match, boolean ~55%, error and out-of-band ~1%. The rules are not tuned to the test labels. |

## 05 · Features and Training
Turns text into numbers and trains XGBoost on synthetic data only.

| Cell | What it does |
|---|---|
| Setup and data | Loads the train, validation and real test files. |
| 1. Features | 98 hand-made features (quotes, comments, brackets, keywords, functions) plus up to 5,000 TF-IDF character patterns, learned from training data only. |
| 2. Tuning and training | Tries several settings and keeps the best by validation macro-F1. Saves the model and predictions. |
| 3. Classify new input | `classify([...])` gives the class and confidence for any strings. |

## 06 · Evaluation
Scores the model.

| Cell | What it does |
|---|---|
| Setup | Loads predictions for the real test set, the matching-label subset and the synthetic validation set. |
| 1. Metrics and confusion matrices | Precision, recall, F1, macro-F1, accuracy and confusion matrices; saves `results/summary.json`. |
| 2. Feature importance | Top 20 features. |
| 3. Interpretation | What worked, what did not, and limits. |

## 07 · Detection Demo
Uses the trained model as a defense on a toy database, with a small Gradio page.

| Cell | What it does |
|---|---|
| Setup and model | Rebuilds the feature extractor and loads the saved model. |
| Severity and the block rule | Gives High/Medium/Low from the predicted class and blocks input at or above `CONFIDENCE_THRESHOLD`. The model has no "safe" class. |
| Toy database and safe lookup | A fake `users` table searched with a parameterized query (`WHERE username = ?`). |
| Example inputs | Known attack strings, synthetic examples and normal names. |
| Live demo (Gradio) | Opens a page to try inputs (public link on Colab). |

## Error checking and reusability
* **Reusable:** all settings are in notebook 01; changing classes, counts, model or paths needs no code edits.
* **Error checks:** bad settings, missing files ("run notebook N first"), Ollama not running, dataset checksum and labels, retries, resume, and too-small classes.

## Running
Run 01 to 07 in order. On Colab, keep the Drive folder named `sqli-synthetic-notebooks` (or change `COLAB_PROJECT_DIR`), and use a T4 GPU for 02.
