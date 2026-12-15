# HER2 AI Drug Discovery – Full Project Explanation

**Project title:** AI-Based Framework for HER2-Targeted Small-Molecule Drug Discovery and Validation

**Writing style:** Simple English

**Main workflow:** Five steps

**Separate tool:** Reaction NLP

**Important:** This guide explains the folders and files shown in the uploaded project tree. A file name tells us its likely purpose, but it does not prove every line of code inside it.

---

# PART A – What is this project?

## 1. Project introduction

Our project is a website for studying chemical molecules for HER2-related cancer research.

A user can enter a molecule.

The system checks the molecule.

It predicts its possible activity against HER2.

It checks other properties of the molecule.

It creates changed versions of the molecule.

It estimates how the molecule may fit into the HER2 protein.

The system then shows the results in a final report.

We also have a separate tool called Reaction NLP.

Reaction NLP reads chemical reaction text and finds useful details from it.

## 2. What is HER2?

HER2 is a protein found on the surface of some cells.

It helps cells receive messages about growth.

In some breast cancers, the body makes too much HER2.

This can send too many growth messages and help cancer cells grow faster.

This is called HER2-positive breast cancer.

Our project studies small chemical molecules that may interact with the HER2 protein.

Our computer results do not prove that a molecule can treat cancer. Laboratory testing is still needed.

## 3. Main parts of the project

Our project has these main parts:

1. Main Flask application.
2. Database.
3. Scientific datasets.
4. Trained AI models.
5. Model training code.
6. Backend services.
7. Website pages.
8. Protein and docking files.
9. Prediction and report files.
10. Supporting tools such as Reaction NLP, ChemBERTa, ReactionT5v2 and Z3.

---

# PART B – Project folders and files

## 4. Main project folder

The main folder is:

`HER2_AI_Drug_Discovery`

It contains the main application files and all important project folders.

### Important files

| File | Simple explanation |
|---|---|
| `app.py` | Main Flask application. It connects the website pages and backend functions. |
| `config.py` | Stores application settings and folder locations. |
| `wsgi.py` | Starts the Flask application through the server entry point. |
| `requirements.txt` | Lists the Python packages needed by the project. |
| `README.md` | Gives project setup and usage information. |
| `run.bat` | Helps start the application on Windows. |
| `Dockerfile` | Tells Docker how to prepare the application environment. |
| `docker-compose.yml` | Starts the application and connects its data folders. |
| `.dockerignore` | Keeps selected files out of the Docker build. |

### Simple explanation

`app.py` is the main file of our website.

When a user opens a page or clicks an action, the Flask application handles the request and calls the required backend service.

---

## 5. Database folder

Folder:

`database/`

This folder stores application information.

| File or folder | Simple explanation |
|---|---|
| `models.py` | Defines the database tables. |
| `extensions.py` | Sets up database-related tools used by Flask. |
| `schema_compat.py` | Helps the application work with the existing database structure. |
| `her2_web.db` | The main SQLite database file. |
| `conformers/` | Stores 3D molecule files created during workflow runs. |

### What is SQLite?

SQLite is a small database system.

Our application uses it to store information such as user accounts and workflow records.

### What is the conformers folder?

A molecule can have different 3D shapes.

The application saves generated molecule structures in this folder.

The tree shows separate folders for users and workflow runs.

It also shows files ending in `.sdf` and `.mol`.

These files store chemical structures.

### Simple explanation

The database folder helps us save user information, workflow records and molecule files.

---

## 6. Datasets folder

Folder:

`datasets/`

This folder contains scientific data used by the project.

It has raw data and processed data.

- Raw data means the original downloaded data.
- Processed data means data that has been cleaned and prepared.

### 6.1 ChEMBL dataset

Path:

`datasets/processed/chembl/`

This dataset contains information about molecules tested against HER2.

We used it to train our HER2 prediction models.

After cleaning and standardising the records, we had 2,344 unique molecules.

Important files include:

| File | Simple explanation |
|---|---|
| `unique_compounds.csv` | Contains unique molecule records. |
| `her2_ic50_binding_compound_labels.csv` | Contains the prepared HER2 activity labels. |
| `her2_ic50_binding_scaffold_splits.csv` | Shows which molecules belong to training, validation and test groups. |
| `assays.csv` | Contains assay information. |
| `target_metadata.json` | Contains information about the HER2 target. |
| `processing_report.json` | Summarises data preparation. |

### Simple explanation

ChEMBL gives us information about molecules and their measured HER2 activity.

We use this information to train and test our HER2 prediction models.

### 6.2 MoleculeNet dataset

Path:

`datasets/processed/moleculenet/`

MoleculeNet provides datasets for checking different molecule properties.

Our project uses five datasets.

| Dataset | What it checks |
|---|---|
| BBBP | Whether a molecule may cross the blood-brain barrier. |
| BACE | Activity related to the BACE-1 protein. |
| ClinTox | Drug approval and clinical toxicity information. |
| Tox21 | Different toxicity-related tests. |
| ESOL | How well a molecule may dissolve in water. |

Together, these datasets contain 17 prediction tasks.

### Simple explanation

MoleculeNet helps our application estimate different properties of a molecule.

These results are computer predictions, not laboratory results.

### 6.3 PDBBind dataset

Path:

`datasets/processed/pdbbind/`

This folder contains records about protein and molecule complexes.

It includes information related to binding measurements and protein structures.

### Simple explanation

PDBBind provides additional research information about how molecules and proteins may interact.

### 6.4 USPTO-50K dataset

Path:

`datasets/processed/uspto50k/`

This folder contains chemical reaction data.

It has training, validation and test files.

### Simple explanation

USPTO-50K contains examples of chemical reactions.

It supports our separate retrosynthesis research and evaluation work.

### 6.5 Protein and ligand files

Important files:

- `datasets/protein/3RCD.pdb`
- `datasets/ligand/03P_ideal.sdf`

The first file contains the HER2 protein structure.

The second file contains the reference molecule structure used during docking preparation.

### 6.6 Raw data folder

Path:

`datasets/raw/`

This folder contains original downloaded datasets.

It includes ChEMBL, MoleculeNet, PDBBind and USPTO-50K data.

### Simple explanation

The raw folder keeps the original data.

The processed folder keeps the cleaned data that is ready for project tasks.

---

## 7. Models folder

Folder:

`models/`

This folder stores trained model files and their information.

The project has 41 reported ML/DL model components:

- 38 trained in this project.
- 3 pretrained models added to the project.

### 7.1 HER2 models

Path:

`models/her2_models/`

We have four HER2 prediction models.

| Model | Simple explanation |
|---|---|
| ExtraTrees | Uses many decision trees to make a prediction. |
| Random Forest | Combines predictions from many decision trees. |
| XGBoost | Builds decision trees step by step to improve results. |
| SVR | A machine-learning method used to predict a number. |

We compared the four models.

ExtraTrees was selected as the main HER2 model based on validation performance.

The folder also contains model settings and information files.

### 7.2 MoleculeNet classical models

Path:

`models/moleculenet/`

This folder contains 17 saved classical machine-learning model instances.

Each task has its own saved model and result files.

Some folders also contain:

- `best_model.joblib`
- `metrics.json`
- `metadata.json`
- `test_predictions.csv`
- `model_comparison.png`

### Simple explanation

These files store the trained models and show how they performed.

### 7.3 MoleculeNet GNN models

Path:

`models/moleculenet_gnn/`

This folder contains 17 saved graph-based deep-learning model instances.

A molecule contains atoms and bonds.

A graph-based model learns from how those atoms are connected.

The saved model files use the `.pt` extension.

### Simple explanation

These models study a molecule by looking at its connected atoms and bonds.

### 7.4 Retrosynthesis demo results

Path:

`models/multistep_retrosynthesis_demo/`

The tree shows these files:

- `complete_reaction_tree.json`
- `reaction_steps.json`
- `route_summary.json`
- `selected_candidate.json`
- `terminal_stock_evidence.json`
- `z3_validation.json`

These are saved results from a multistep retrosynthesis demonstration.

### 7.5 Retrosynthesis settings

Path:

`models/retrosynthesis/retrosynthesis_config.json`

This file stores settings for the retrosynthesis module.

### Simple explanation

The models folder stores the trained AI models and some supporting model results.

---

## 8. Training folder

Folder:

`training/`

This folder contains the code used to train our models.

| File | Simple explanation |
|---|---|
| `train_her2_models.py` | Trains and compares the four HER2 models. |
| `train_moleculenet_models.py` | Trains the classical MoleculeNet models. |
| `train_moleculenet_gnn.py` | Trains the MoleculeNet graph-based models. |
| `moleculenet_gnn_models.py` | Contains the graph model definitions. |
| `her2_training_config.json` | Stores HER2 training settings. |
| `README.md` | Gives training instructions. |

### How does model training work?

1. We collect the scientific data.
2. We clean the data.
3. We prepare information about each molecule.
4. We train different models.
5. We compare their results.
6. We save the selected models.
7. The application loads those saved models when it needs to make predictions.

### Simple explanation

The training folder contains the code that teaches our models using scientific data.

The models folder stores the trained model files.

---

## 9. Services folder

Folder:

`services/`

This is one of the most important folders in our project.

It contains the backend files that perform the main work.

| File | Simple explanation |
|---|---|
| `her2_inference.py` | Uses the HER2 model to predict possible HER2 activity. |
| `moleculenet_inference.py` | Runs the classical MoleculeNet models. |
| `moleculenet_gnn_inference.py` | Runs the graph-based MoleculeNet models. |
| `property_inference.py` | Collects the property prediction results. |
| `molecular_quality.py` | Calculates molecule quality values such as QED, SA and PAINS. |
| `molecule_generation.py` | Creates changed versions of a molecule using RDKit rules. |
| `conformer3d.py` | Creates 3D molecule structures. |
| `csv_validation.py` | Checks uploaded CSV files. |
| `docking_results.py` | Reads and prepares docking result information. |
| `docking_pose_analysis.py` | Checks the docked molecule position and nearby protein contacts. |
| `workflow_service.py` | Supports the main five-step workflow. |
| `candidate_ranking.py` | Helps compare and rank molecule candidates. |
| `candidate_report.py` | Prepares the candidate report information. |
| `chemberta_service.py` | Runs our optional ChemBERTa model. |
| `reaction_nlp.py` | Runs the chemical information extraction process. |
| `reaction_analysis.py` | Helps find reaction details from text. |
| `retrosynthesis_inference.py` | Runs the ReactionT5v2 retrosynthesis function. |
| `synthesis_constraints.py` | Contains the Z3 rule-checking functions. |
| `building_block_catalogue.py` | Supports building-block information for synthesis work. |

### Simple explanation

The services folder connects the models and scientific tools to the website.

When a user submits a molecule, the application calls the required services to process it and return the results.

### Important difference

Some services support the main five-step workflow.

Other services, such as ChemBERTa, retrosynthesis and Z3, are supporting backend tools.

They are not extra steps on the main workflow screen.

---

## 10. Hugging Face model cache

Folder:

`hf_cache/`

This folder stores downloaded pretrained model files.

The tree shows three model folders.

### 10.1 ChEMU BioBERT

Used by our Reaction NLP tool.

It helps find chemical names and reaction details from text.

### 10.2 ReactionT5v2

Used for retrosynthesis.

It suggests possible starting chemicals for a target molecule.

### 10.3 ChemBERTa-77M-MLM

Used as an optional molecular language model.

It can:

- Read SMILES text.
- Create number-based molecule descriptions.
- Predict a missing token in a SMILES sequence.

### Simple explanation

The Hugging Face cache stores the downloaded AI model files so the application can load them.

---

## 11. Prepared folder

Folder:

`prepared/`

This folder contains protein and molecule files prepared for docking.

Important files include:

| File | Simple explanation |
|---|---|
| `receptor_chain_A.pdb` | Prepared HER2 Chain A protein file. |
| `reference_ligand_03P.sdf` | Reference molecule file. |
| `preparation_report.txt` | A readable summary of protein preparation. |
| `preparation_report.json` | The same type of information in JSON format. |
| `receptor_3RCD_chainA.pdbqt` | Protein file prepared for AutoDock Vina. |
| `receptor_3RCD_chainA_hydrogens.pdb` | Protein file with hydrogens for viewing and contact analysis. |
| `docking_manifest.json` | Docking preparation information. |

### Docking folder

Path:

`prepared/docking/`

This folder contains:

- Prepared protein files.
- Reference docking files.
- Control docking results.
- Redocking results.
- New candidate docking results.
- Analogue docking results.
- Reproducibility results.
- Workflow docking results.

### Simple explanation

The prepared folder contains the protein and molecule files needed for docking.

It also stores the docking results created by the project.

---

## 12. Predictions folder

Folder:

`predictions/`

This folder contains saved prediction and report files.

The tree shows:

| File | Simple explanation |
|---|---|
| `consolidated_candidate_report.json` | Combined candidate report information. |
| `her2_docking_results.csv` | Docking result table. |
| `her2_invalid_inputs_example.csv` | Example of invalid input records. |
| `her2_predictions_example.csv` | Example HER2 prediction results. |
| `her2_prediction_summary_example.json` | Example prediction summary. |

### Simple explanation

This folder keeps prediction examples and saved result information.

---

## 13. Reports folder

Folder:

`reports/`

The tree shows two files:

- `synopsis_benchmark_report.md`
- `synopsis_benchmark_report.json`

These files store benchmark results.

The Markdown file is easy for people to read.

The JSON file stores the report data in a structured format.

---

## 14. Scripts folder

Folder:

`scripts/`

This folder contains scripts for separate project tasks.

| File | Simple explanation |
|---|---|
| `calibrate_moleculenet_thresholds.py` | Sets prediction cut-off values for MoleculeNet tasks. |
| `dock_selected_candidates.py` | Runs docking for selected molecules. |
| `evaluate_synopsis_benchmarks.py` | Runs benchmark checks. |
| `generate_presentation_assets.py` | Creates charts and images for the presentation. |
| `her2_baseline_features.py` | Prepares molecule information for HER2 prediction. |
| `predict_her2_candidates.py` | Runs HER2 candidate predictions. |
| `run_multistep_demo.py` | Runs the multistep retrosynthesis demo. |
| `validate_new_docking.py` | Checks docking results. |

### Simple explanation

The scripts folder contains separate programs used for training support, prediction, docking, testing and report preparation.

---

## 15. Templates folder

Folder:

`templates/`

This folder contains the HTML files for the website pages.

| File | Simple explanation |
|---|---|
| `home.html` | Home page. |
| `about.html` | About the project. |
| `use_cases.html` | Project use cases. |
| `contact.html` | Contact form. |
| `login.html` | Login page. |
| `register.html` | Account creation page. |
| `profile.html` | User profile page. |
| `dashboard.html` | Dashboard page. |
| `workflow.html` | Main five-step workflow page. |
| `reaction_nlp.html` | Reaction NLP input page. |
| `reaction_nlp_result.html` | Reaction NLP result page. |
| `history.html` | Previous workflow history. |
| `predictions.html` | Prediction page. |
| `prediction_result.html` | Prediction result page. |
| `generation.html` | Molecule generation page. |
| `generation_result.html` | Molecule generation result page. |
| `base.html` | Common layout used by website pages. |

It also contains error pages:

- `400.html`
- `404.html`
- `500.html`

The `components/` folder contains shared design files, icons and Tailwind setup files.

### Simple explanation

The templates folder contains the pages that users see in the browser.

---

## 16. Static folder

Folder:

`static/`

This folder contains website images and JavaScript files.

### JavaScript files

| File | Simple explanation |
|---|---|
| `app.js` | Main website interactions. |
| `generation.js` | Interactions for molecule generation. |
| `predictions.js` | Interactions for prediction pages. |

### Images folder

`static/images/`

The tree shows charts and images related to:

- Model comparison.
- Prediction results.
- Docking scores.
- Molecular interactions.

### Simple explanation

Templates show the pages.

JavaScript helps the buttons and page actions work.

Images folder stores charts and other pictures used by the website.

---

## 17. Docker folder

Folder:

`docker/`

The tree shows:

`entrypoint.sh`

This script is used when the Docker container starts.

### What is Docker?

Docker helps run the application with the required software in one prepared environment.

It reduces setup problems between different computers.

### Simple explanation

Docker helps us start the application in a prepared environment instead of manually setting up every dependency.

---

## 18. Final test dataset folder

Folder:

`final_test_dataset/`

The tree shows:

- `molecules_001.csv`
- `molecules_002.csv`
- `nlp.csv`

These files are kept for testing and evaluation work.

The exact purpose of each file should be confirmed from its content or the script that reads it.

---

## 19. Tests folder

Folder:

`tests/`

The uploaded tree shows:

`test_chemberta_service.py`

This file tests the ChemBERTa service.

It checks whether the service handles inputs and runs the model correctly.

The tree only shows this one file in the top-level tests folder. Other test or verification scripts may be stored elsewhere.

---

# PART C – How the main application works

## 20. Simple application flow

1. The user opens the website.
2. Flask receives the request.
3. Flask opens the correct page.
4. The user submits a molecule.
5. The backend calls the required service.
6. The service uses the required model or scientific tool.
7. The result is returned to the website.
8. The user sees the result.
9. The application stores supported workflow information.

### Simple explanation

The frontend is what the user sees.

The backend does the processing.

The models make predictions.

The database stores information.

---

# PART D – Main five-step workflow

## 21. Step 1 – Molecule Input

The user enters a molecule using SMILES.

SMILES is a text code used to write a chemical structure.

The user can also upload a CSV file.

RDKit checks whether the molecule structure is valid.

The system prepares a standard version of the molecule.

It also creates an InChIKey.

This is a unique chemical ID used to track the molecule.

**Simple explanation:** In Step 1, the user gives the molecule and our system checks the input.

## 22. Step 2 – Initial Molecular Analysis

The system starts checking the molecule.

First, the ExtraTrees model predicts its possible HER2 activity.

The result is shown as pChEMBL and predicted IC50.

Next, the system checks whether the molecule is similar to the training molecules.

This is called the Applicability Domain check.

The system also checks:

- Molecular weight.
- LogP.
- TPSA.
- QED.
- SA Score.
- PAINS.
- ADMET results.

Finally, RDKit creates a 3D view of the molecule.

**Simple explanation:** In Step 2, we check the possible HER2 activity and other important molecule properties.

## 23. Step 3 – Molecular Analogue Generation

An analogue is a changed version of an original molecule.

The system uses RDKit chemical rules to make changes.

It checks the new molecules.

It removes duplicate structures.

ExtraTrees gives predicted HER2 scores to the generated analogues.

The default workflow shows three analogues.

**Simple explanation:** In Step 3, we create changed versions of the original molecule and compare their predicted results.

## 24. Step 4 – Generated Candidate Analysis

The user selects the analogues that need more checking.

The system checks their properties again.

It runs ADMET predictions.

It calculates QED and SA Score.

It checks PAINS patterns.

It creates 3D structures.

**Simple explanation:** In Step 4, we study the selected analogues in more detail.

## 25. Step 5 – HER2 Molecular Docking

Docking is a computer test.

It estimates how a molecule may fit inside a protein.

We use HER2 structure 3RCD, Chain A.

We use AutoDock Vina for docking.

The user can choose:

- Full Docking.
- Rapid Screening.

Full Docking uses more search effort and takes longer.

Rapid Screening uses less search effort and is faster.

After docking, the system shows a score and a predicted molecule position.

The 3D viewer displays the protein and molecule together.

The user can rotate and zoom the structure.

**Simple explanation:** In Step 5, we estimate how the selected molecules may fit inside the HER2 protein.

## 26. Final HER2 Molecular Analysis Report

After Step 5, the final report appears.

It brings the main results together.

It shows:

- HER2 prediction.
- Similarity check.
- Molecule properties.
- ADMET results.
- Warnings.
- Docking results when available.

The user can download the report as a CSV file.

**Simple explanation:** The final report helps users compare the original molecule and its analogues in one place.

---

# PART E – Separate and optional tools

## 27. Reaction NLP

Reaction NLP is a separate tool.

It is not Step 6 of the main workflow.

The user can paste reaction text or upload a TXT, PDF or DOCX file.

ChEMU BioBERT helps find chemical information from the text.

It can find:

- Starting materials.
- Reagents and catalysts.
- Solvents.
- Reaction products.
- Temperature.
- Time.
- Yield.

Text rules also help find amounts and quantities.

PubChem helps check chemical names.

When a detail is missing, the system can show `NOT_FOUND`.

**Simple explanation:** Reaction NLP reads chemical reaction documents and collects the important details.

## 28. ChemBERTa

ChemBERTa is an optional backend model.

It reads molecule information written as SMILES.

It can create a number-based description of the molecule.

It can also predict a missing token in a SMILES sequence.

It is not the HER2 prediction model.

**Simple explanation:** ChemBERTa helps the computer understand molecule text.

## 29. ReactionT5v2

ReactionT5v2 is used for retrosynthesis.

Retrosynthesis means working backwards from a target molecule to possible starting chemicals.

It is kept as a supporting backend tool.

It is not an extra step on the main five-step screen.

**Simple explanation:** ReactionT5v2 suggests possible starting chemicals for making a target molecule.

## 30. Z3

Z3 is a rule-checking tool.

We give it a set of rules.

It checks whether those rules can be satisfied together.

The common results are:

- SAT – The rules can be satisfied.
- UNSAT – The rules cannot all be satisfied together.
- UNKNOWN – The solver cannot decide.

Z3 does not prove that a molecule is safe or effective.

It is a supporting backend tool, not an extra step on the main screen.

**Simple explanation:** Z3 checks whether a set of project rules can be followed together.

---

# PART F – Simple explanation for presentation

## 31. Explain the complete project

Our project is a web application for HER2-related molecule research.

First, users can enter a molecule using SMILES or upload a CSV file.

The system checks the molecule and predicts its possible HER2 activity.

It also checks different properties, including toxicity-related results.

Next, the system creates similar molecules using RDKit chemical rules.

Users can select those molecules and check them in more detail.

After that, we use AutoDock Vina to estimate how the molecules may fit into the HER2 protein.

The application shows the results in a 3D viewer.

Finally, the user can see and download the complete analysis report.

We also have a separate Reaction NLP tool. It reads chemical reaction documents and extracts important information.

We use different AI models and scientific tools for these tasks.

All our results are computer predictions. Laboratory testing is still required.

---

# PART G – Important words in simple English

| Word | Easy meaning |
|---|---|
| HER2 | A protein that helps send cell-growth messages. |
| SMILES | Text code for a chemical molecule. |
| ChEMBL | A public database of chemical research. |
| MoleculeNet | Datasets used for molecule prediction tasks. |
| RDKit | Software for working with chemical structures. |
| InChIKey | A unique ID for a chemical structure. |
| ExtraTrees | A model that uses many decision trees. |
| Random Forest | A model that combines many decision trees. |
| XGBoost | A model that improves predictions step by step. |
| SVR | A model used to predict numerical values. |
| GNN | A model that learns from connected atoms and bonds. |
| ADMET | Checks how a substance may behave in the body. |
| QED | A general drug-like score. |
| SA Score | An estimate of how difficult a molecule may be to make. |
| PAINS | A check for chemical patterns that may affect test results. |
| Analogue | A changed version of a molecule. |
| Conformer | One possible 3D shape of a molecule. |
| Docking | A computer test of how a molecule may fit into a protein. |
| AutoDock Vina | The software used for docking in this project. |
| 3Dmol.js | The tool used to display the protein in 3D. |
| BioBERT | An AI model that reads biological and chemical text. |
| ChemBERTa | An AI model that reads molecule text. |
| ReactionT5v2 | A model that suggests possible starting chemicals. |
| Retrosynthesis | Working backwards to find possible starting chemicals. |
| Z3 | Software that checks written rules. |
| Docker | Software that runs the application in a prepared environment. |
| Flask | The Python tool used to build our website backend. |
| SQLite | The database used by our application. |
| CSV | A table file that can be opened in Excel. |

---

# PART H – Common viva questions

## 1. What is the main aim of your project?

Our aim is to build a platform that helps researchers study molecules for HER2-related cancer research.

## 2. Why did you choose HER2?

HER2 is an important target in some types of breast cancer.

Our project studies molecules that may interact with this protein.

## 3. How many models are in your project?

Our reported inventory contains 41 ML/DL model components.

Thirty-eight were trained in this project, and three are pretrained models.

## 4. What are the four HER2 models?

ExtraTrees, Random Forest, XGBoost and SVR.

## 5. Which is your main HER2 model?

ExtraTrees is our selected HER2 model.

## 6. What is ChEMBL?

ChEMBL is a public database with information about chemical molecules and their research activity.

## 7. How many HER2 molecules did you use?

We used 2,344 unique molecules after cleaning and standardisation.

## 8. What is SMILES?

SMILES is a text code used to represent a chemical molecule.

## 9. What is RDKit?

RDKit is software used to read, check and analyse molecules.

## 10. What is ADMET?

ADMET checks how a substance may enter the body, move through it, change, leave and cause harmful effects.

## 11. What is QED?

QED gives a general score related to drug-like properties.

## 12. What is an analogue?

An analogue is a changed version of an original molecule.

## 13. How do you generate analogues?

We use predefined chemical rules in RDKit to make changes to the original molecule.

## 14. Do you use a neural molecule generator in the main workflow?

No. Our current main workflow uses RDKit chemical rules to generate analogues.

## 15. What is docking?

Docking is a computer test that estimates how a molecule may fit inside a protein.

## 16. Which docking software do you use?

We use AutoDock Vina.

## 17. Which HER2 protein structure do you use?

We use PDB 3RCD, Chain A.

## 18. What is the 3D viewer used for?

It displays the protein and molecule together. Users can rotate and zoom the view.

## 19. What is Reaction NLP?

It reads chemical reaction text and extracts important details.

## 20. What is ChemBERTa?

It reads molecule text and creates number-based molecule information.

## 21. What is ReactionT5v2?

It suggests possible starting chemicals for a target molecule.

## 22. What is Z3?

Z3 checks whether a set of written rules can be satisfied together.

## 23. Are ReactionT5v2 and Z3 part of the five main steps?

No. They are supporting backend tools.

## 24. What does the final report contain?

It combines HER2 predictions, molecule properties, ADMET results, warnings and docking results when available.

## 25. Does your project prove that a molecule can treat cancer?

No. Our project gives computer predictions. Laboratory testing is required.

---

# PART I – Remember these points

## The five main steps

1. Molecule Input.
2. Initial Molecular Analysis.
3. Molecular Analogue Generation.
4. Generated Candidate Analysis.
5. HER2 Molecular Docking.

After Step 5, show the Final HER2 Molecular Analysis Report.

Reaction NLP is a separate tool.

ChemBERTa, ReactionT5v2 and Z3 are supporting backend tools.

## Folder names to remember

| Folder | Remember it as |
|---|---|
| `database/` | Stores application information. |
| `datasets/` | Stores scientific data. |
| `models/` | Stores trained model files. |
| `training/` | Contains model training code. |
| `services/` | Performs backend processing. |
| `templates/` | Contains website pages. |
| `static/` | Contains JavaScript and images. |
| `prepared/` | Stores prepared protein and docking files. |
| `predictions/` | Stores prediction outputs. |
| `reports/` | Stores benchmark reports. |
| `scripts/` | Contains separate project scripts. |
| `hf_cache/` | Stores pretrained AI model files. |

## Final explanation

Our project brings different molecule research tasks into one web application.

The main workflow has five steps.

It checks molecules, predicts possible HER2 activity, creates analogues, studies their properties and runs docking.

The final report brings the main results together.

Reaction NLP is available separately to read chemical reaction documents.

The supporting models and tools provide additional research capabilities.

**Remember:** Explain what each part does in your own simple words. Do not claim that computer predictions prove a medicine is safe or effective.
