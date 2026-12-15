# HER2 AI Drug Discovery — 10-Minute Live Demo & Project Explanation Guide

---

## Opening (0:00 – 0:30)

Good evening everyone. Today I am going to walk you through our project, AI-Based Framework for HER2-Targeted Small-Molecule Drug Discovery and Validation.

In simple words, this is a full-stack computational drug-discovery web platform built with Python, Flask, Machine Learning, Deep Learning, RDKit, AutoDock Vina, 3Dmol.js, and Docker. Instead of running isolated scripts, a researcher can log in, enter a molecule, predict its HER2 potency, check toxicity and ADMET properties, generate structural analogs, dock them into the 3D HER2 protein pocket, visualize protein-ligand interactions in 3D, and even extract synthesis conditions from chemistry papers using NLP — all in one unified workspace.

---

## 1. What is HER2 and How Does It Work? (0:30 – 1:30)

First, what is HER2?
HER2 stands for Human Epidermal Growth Factor Receptor 2, encoded by the ERBB2 gene (ChEMBL target CHEMBL1824). It is a membrane-bound receptor tyrosine kinase. In roughly 15 to 20 percent of breast cancers — known as HER2-positive breast cancer — the HER2 gene is amplified or overexpressed. This causes the receptor to continuously send growth and survival signals inside the cell, driving aggressive tumor growth.

How do small-molecule HER2 drugs work?
Inside the cell, the HER2 protein has an intracellular kinase domain with an ATP-binding pocket. Small-molecule tyrosine kinase inhibitors (TKIs) — such as lapatinib, neratinib, and tucatinib — enter the cell and bind inside this ATP-binding pocket (in our project represented by the crystal structure RCSB PDB 3RCD, Chain A). By occupying that pocket, the small molecule blocks ATP binding and stops HER2 autophosphorylation and downstream cancer signaling.

Why did we build this framework?
Discovering a candidate molecule requires checking multiple questions together:
1. Will it inhibit HER2 strongly (potency)?
2. Is the prediction reliable for this chemical structure (Applicability Domain)?
3. Is it safe and drug-like (ADMET, toxicity, QED, SA Score, PAINS)?
4. Can it physically fit into the HER2 3RCD binding pocket (3D docking)?
5. What reaction conditions are reported in literature (Reaction NLP)?

Our application brings all of these together honestly, without ever fabricating missing data.

---

## 2. Datasets Used and How We Preprocessed Them (1:30 – 3:00)

We built the platform on four curated public scientific datasets:

1. ChEMBL HER2 Bioactivity Dataset (datasets/processed/chembl/):
   - Source: ChEMBL target CHEMBL1824 (Homo sapiens ERBB2).
   - Strict filtering: We kept only quantitative binding IC50 records (assay_type == B, standard_relation == '=', standard_units == 'nM') and excluded functional IC50, Ki, Kd, and EC50 so the target endpoint is clean and consistent.
   - Cleaning & standardization: Starting from 2,757 strict-clean records across 2,349 source compounds (304 assays, 249 documents), RDKit stripped disconnected salts deterministically and merged 5 duplicate salt groups, leaving 2,344 unique standardized compounds across 928 Bemis-Murcko scaffolds.
   - Target label: We aggregated multi-assay measurements using a two-stage median (median within assay, then median across assays) on the pChEMBL scale (where IC50 in nM = 10^(9 - pChEMBL)), ranging from 4.01 to 10.40 (median 6.89).
   - Scaffold splitting (preventing data leakage): Instead of random splitting, we used deterministic greedy Bemis-Murcko scaffold assignment targeting 80/10/10:
     - Train: 1,875 compounds (479 scaffolds)
     - Validation: 235 compounds (225 scaffolds)
     - Test: 234 compounds (224 scaffolds)
     Zero scaffolds cross between splits.

2. MoleculeNet ADMET & Toxicity Benchmarks (17 endpoints across 5 datasets):
   - BBBP (1 endpoint: blood-brain barrier penetration)
   - BACE (1 endpoint: BACE-1 off-target inhibition)
   - ClinTox (2 endpoints: FDA_APPROVED, CT_TOX clinical toxicity)
   - Tox21 (12 endpoints: nuclear receptor and stress-response toxicity assays)
   - ESOL (1 regression endpoint: aqueous solubility logS)
   - Preprocessing: Missing Tox21 labels are masked rather than treated as negative, and scaffold splits are used.

3. HER2 Crystal Structure (prepared/docking/):
   - RCSB PDB 3RCD Chain A (human HER2 kinase domain co-crystallized with TAK-285) prepared as receptor_3RCD_chainA.pdbqt (for AutoDock Vina) and receptor_3RCD_chainA_hydrogens.pdb (for 3Dmol.js visualization and contact analysis).

4. USPTO-50K Reaction Dataset (datasets/processed/uspto50k/uspto50k_model_ready.csv):
   - Pre-cleaned reaction splits used to benchmark retrosynthesis accuracy.

---

## 3. Step-by-Step Model Training and Algorithms (3:00 – 5:00)

In total, our project uses 41 ML/DL models (38 trained in this project + 3 pretrained open-source Hugging Face models), plus 3 non-ML computational tools (RDKit, AutoDock Vina, and Z3).

### Step A: HER2 Potency Models (4 Trained Models)
- Feature Engineering (2,071 features per molecule):
  - 2,048-bit binary Morgan circular fingerprint (radius 2) from RDKit.
  - 23 RDKit physicochemical descriptors (MolWt, MolLogP, TPSA, HBD, HBA, RotatableBonds, aromatic/aliphatic ring counts, FractionCSP3, etc.).
  - Imputation (median) and StandardScaler (for SVR) are fit strictly on the 1,875 training compounds only.
- Algorithms Trained and Compared (training/train_her2_models.py):
  We trained 4 regression algorithms with hyperparameter grid search and selected the champion using lowest validation MAE:
  - ExtraTrees (Champion, combined features): Val MAE = 0.5262, Test MAE = 0.5279, Test RMSE = 0.6907, Test R^2 = 0.6386, Test Spearman = 0.8068.
  - RandomForest (morgan): Test MAE = 0.5453, Test R^2 = 0.6078, Spearman = 0.7717.
  - XGBoost (morgan): Test MAE = 0.5756, Test R^2 = 0.5476, Spearman = 0.7638.
  - SVR (combined, scaled): Test MAE = 0.6631, Test R^2 = 0.4529, Spearman = 0.6986.
- Applicability Domain (AD) Calculation:
  For any new molecule, we compute its maximum Morgan Tanimoto similarity against the 1,875 training compounds using training leave-one-out percentiles:
  - In domain: similarity >= 0.783 (25th percentile and above)
  - Near edge: 0.636 to < 0.783 (5th to 25th percentile)
  - Outside domain: < 0.636 (below 5th percentile — flagged as an extrapolative, low-support prediction)

### Step B: MoleculeNet ADMET Models (17 Classical ML + 17 GNN = 34 Trained Models)
- Classical ML (training/train_moleculenet_models.py): Trained RandomForest, ExtraTrees, and XGBoost on Morgan fingerprints + 15 RDKit descriptors, saving the best model per endpoint (17 .joblib models).
- Graph Neural Networks (training/train_moleculenet_gnn.py): Trained GCN, GAT, and AttentiveFP on PyTorch molecular graphs (atom/bond features) on CPU (total training time 5,412.74 seconds), saving the best GNN per endpoint (17 .pt models).
- Validation-Based Routing & Calibration (services/property_inference.py):
  Per endpoint, the system automatically selects whichever family achieved higher validation ROC-AUC (or lower RMSE for ESOL), and applies Youden's J thresholds calibrated strictly on the validation split (threshold_calibration.json). For example, GAT/GCN won on ClinTox (FDA_APPROVED 0.9303, CT_TOX 0.9053) and 7 Tox21 assays, while XGBoost/RandomForest/ExtraTrees won on BBBP (0.8690), BACE (0.8490), ESOL, and the remaining Tox21 assays.

### Step C: Pretrained Open-Source Hugging Face Models (3 Models)
1. ChEMU BioBERT NER (mpkato/chemu-biobert-ner, CC-BY-NC-3.0): Used in /reaction-nlp to extract chemical reaction entities from text, PDF, and DOCX documents.
2. ChemBERTa-77M-MLM (DeepChem/ChemBERTa-77M-MLM, MIT): Integrated in services/chemberta_service.py as an optional CPU backend service for SMILES tokenization, 384-dim encoder embeddings (~50.8 ms), and masked-token prediction (~33.0 ms). Kept strictly separate from HER2/ADMET scoring.
3. ReactionT5v2 (sagawa/ReactionT5v2-retrosynthesis, MIT): Optional/backend retrosynthesis transformer evaluated on USPTO-50K.

### Step D: Non-ML Computational Tools
- RDKit 2024.9.6: Standardization, InChIKeys, QED, SA Score, PAINS, 2D SVGs, ETKDGv3 3D conformers, and deterministic SMARTS analog generation.
- AutoDock Vina 1.2.7 + Meeko 0.8.0: Physics-based 3D protein-ligand docking against HER2 3RCD Chain A.
- Z3 SMT Solver 5.5.0.0: Optional/backend symbolic constraint verification.

---

## 4. Technology Stack and Why We Use Docker (5:00 – 6:00)

- Backend: Python 3.10, Flask 3.0.3, Flask-Login, Flask-WTF (CSRF + CSP security headers), SQLAlchemy + SQLite (database/her2_web.db), Gunicorn.
- Frontend: HTML5, Tailwind CSS + custom design tokens (design-system.css), Vanilla JavaScript (live polling, multi-select), and 3Dmol.js (interactive 3D molecules and protein-ligand poses).
- AI / Cheminformatics: RDKit, Scikit-learn, XGBoost (CPU), PyTorch (CPU), Hugging Face Transformers, pypdf, python-docx, AutoDock Vina, Meeko.

Why Docker (Dockerfile, docker-compose.yml, run.bat)?
1. Eliminates Windows dependency and DLL issues: On Windows, native binaries like AutoDock Vina, Meeko, Z3, and some Python C-extensions can fail or require manual WSL configuration. Docker packages Python 3.10.16-slim-bookworm, AutoDock Vina 1.2.7, Meeko, Z3, RDKit, and CPU PyTorch into one reproducible Linux container.
2. One-click startup: Double-clicking run.bat builds/starts the container and opens http://127.0.0.1:5050 automatically.
3. Preserves data safely: docker-compose.yml bind-mounts models/, datasets/, database/, predictions/, prepared/, final_test_dataset/, and hf_cache/ from the host, so restarting never loses user accounts, workflow history, or cached models.

---

## 5. Page-by-Page Walkthrough and Live 5-Step Demo (6:00 – 9:30)

Now let us walk through every page of the application and how the live demo flows:

### Public & Account Pages
1. Home (/): Landing page introducing HER2, the platform workflow, and Sign In / Register / Workspace links.
2. About (/about): Explains scientific scope, frozen HER2 model benchmarks (ExtraTrees vs RF/XGBoost/SVR), and computational disclaimers.
3. Use Cases (/use-cases): Presents key research workflows (lead triage, analog exploration, 3RCD docking, literature NLP).
4. Contact (/contact): Researcher contact form (validates fields and stores local POSTs in contact_messages, with CSP allowing Web3Forms submission).
5. Register (/register) & Login (/login) & Logout (/logout): Account creation with scrypt password hashing, session login, and ownership enforcement across all runs.
6. Profile (/profile): Update display name/email or change password, and view personal run counts.

### Main Application: Drug Discovery Workspace (/workflow and /workflow/<id>)
This single workspace hosts our complete 5-step pipeline, KPI cards (Total Workflow Runs, Molecules Processed, Generated Candidates, Completed Analyses), and Workflow History & Resume:

- Step 1 — Molecule Input:
  Enter a single SMILES string (or upload a CSV batch up to 500 rows; batches over 25 rows run asynchronously with progress polling). RDKit validates the structure, strips salts, and generates the canonical SMILES and InChIKey.
- Step 2 — Initial Molecular Analysis:
  Automatically displays ExtraTrees HER2 potency (pChEMBL + IC50 nM), Applicability Domain + Max Tanimoto + Nearest Training Compound ID, Molecular Quality (QED, SA Score, PAINS), Physicochemical properties (MW, LogP, TPSA), 17-endpoint MoleculeNet ADMET table (listing positive Tox21 endpoints), and an interactive 3Dmol.js free-ligand conformer viewer (ETKDGv3 + MMFF94s/UFF, with Stick / Ball & Stick / Space-fill buttons).
- Step 3 — Deterministic Molecular Analog Generation:
  Select a seed molecule and click Generate Analogs. RDKit reaction SMARTS enumerates valid structural analogs, deduplicates them, and scores them with ExtraTrees (returning the top GENERATION_DEFAULT_ANALOGS = 3 by default, max 30) along with their Max Tanimoto and Nearest Training Compound ID.
- Step 4 — Generated Candidate Analysis:
  Select any generated analogs (Select All / Deselect All) and click Analyze Selected Analogs to compute their full QED, SA Score, PAINS, MoleculeNet ADMET, and 3D conformers.
- Step 5 — On-Demand HER2 3RCD Docking (AutoDock Vina):
  Choose Full Docking (exhaustiveness=8) or Rapid Screening (exhaustiveness=2, preliminary), select candidates, and click Run AutoDock Vina (Selected). Docking runs in a background thread against prepared HER2 3RCD Chain A with live status polling (/api/workflow/<id>/docking-status).
  Once docked, the HER2 3RCD Protein-Ligand Docking Pose Viewer renders the actual Mode 1 Vina pose inside 3RCD Chain A using 3Dmol.js, with toolbar controls (Reset View, Zoom to Ligand, Hide Protein/Ligand/Interactions, Fullscreen) and coordinate-based interaction estimates (H-bonds <= 3.5 A, salt bridges <= 4.5 A, hydrophobic <= 4.0 A, halogen/close contacts <= 3.5 A).
- Final HER2 Molecular Analysis Report (#final-report):
  Appears directly below Step 5, consolidating HER2 potency, Applicability Domain, QED/SA, 3RCD Docking score + protocol badge, and structured Warnings & Alerts (OUTSIDE_DOMAIN, ADMET_CT_TOX, ADMET_TOX21, PAINS_ALERT, MISSING_DOCKING), with one-click Download CSV.

### Supporting Standalone Page: Reaction NLP (/reaction-nlp)
- Users paste reaction text or upload .txt, .pdf (embedded text via pypdf), or .docx (python-docx) files.
- ChEMU BioBERT NER extracts STARTING_MATERIAL, REAGENT_CATALYST, SOLVENT, REACTION_PRODUCT, TEMPERATURE, TIME, and YIELD_PERCENT.
- Rule-based text patterns (services/reaction_analysis.py) extract literal amounts and solvent ratios/volumes, and PubChem PUG REST verifies chemical names with RDKit + formula cross-checks. Missing parameters are honestly marked NOT_FOUND.

(Legacy routes /predictions and /generation also remain available, while /dashboard and /history redirect directly into /workflow.)

---

## 6. Benchmarks, Limitations, and Closing (9:30 – 10:00)

We also ran formal reproducible benchmarks (scripts/evaluate_synopsis_benchmarks.py -> reports/synopsis_benchmark_report.md):
- Reaction NLP (5 labeled reaction cases): Micro Precision = 0.9737, Micro Recall = 0.9737, Micro F1 = 0.9737.
- USPTO-50K Retrosynthesis (ReactionT5v2 on 20 held-out test reactions): 0.95 valid SMILES rate; Top-1 = 0.05, Top-3 = 0.15, Top-5 = 0.20.
- ChemBERTa-77M-MLM CPU benchmark: 12.23s cached load, 50.8 ms embedding, 33.0 ms masked-token prediction, +333.8 MB RAM, 3/3 unit tests passing.
- Closed-loop & Z3 simulation (SYNHER2_0513, 2 cycles, 9 unique candidates): Logs exact warning counts and candidate ranking progression.

Key Scientific Limitations to Remember:
All outputs — predicted IC50, MoleculeNet ADMET probabilities, AutoDock Vina kcal/mol scores, pose contacts, and NLP extractions — are computational prioritization tools, not experimental measurements or clinical safety proof. Outside-domain predictions (< 0.636 Tanimoto) are extrapolative and always flagged.

Thank you — I am happy to take any questions or show a live run in the browser.
