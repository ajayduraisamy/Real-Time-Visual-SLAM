# AI-Based Framework for HER2-Targeted Small-Molecule Drug Discovery and Validation

## Simple Project Guide: How the AI Models Were Trained and How the Website Works

**Purpose of this guide:** Help the project team understand the implemented system, explain it clearly during a 3–10 minute demonstration, and answer basic technical questions.

---

## 1. Project in Simple Words

This project is a computational research platform for analysing small molecules that may interact with the HER2 protein. HER2, also called ERBB2, is a receptor tyrosine kinase associated with HER2-positive breast cancer.

The platform brings several computer-based research activities into one application:

1. Accept a molecule as a SMILES string or as part of a CSV file.
2. Predict its HER2 activity using a trained machine-learning model.
3. Estimate molecular properties and ADMET-related endpoints.
4. Generate structurally related analogues using deterministic chemical transformations.
5. Analyse selected analogues in more detail.
6. Dock selected molecules against the HER2 3RCD protein structure.
7. Display the results in a final molecular analysis report.

A separate supporting page, **Reaction NLP**, extracts chemical information from written reaction procedures.

**Important scientific boundary:** The platform produces computational predictions and structural hypotheses. It does not perform laboratory synthesis, biochemical inhibition assays, cellular testing, or clinical validation. A favourable prediction or docking score does not prove that a molecule is an effective or safe medicine.

---

# Part 1 — How the AI Models Were Trained

## 2. HER2 Potency Prediction Model

### 2.1 What does this model predict?

The HER2 potency model estimates how strongly a molecule may inhibit HER2 based on patterns learned from previously measured compounds. Its outputs are:

- **pChEMBL:** A logarithmic representation of potency values recorded in bioactivity databases.
- **Predicted IC50:** An estimated concentration associated with 50% inhibition, converted from the predicted pChEMBL value.
- **Applicability domain:** An indication of how similar the input molecule is to compounds represented in the training data.

These outputs are estimates from a model. They are not new experimental measurements.

### 2.2 What data were used?

The project dataset contains **2,344 compounds** with activity records associated with human HER2, sourced from ChEMBL target CHEMBL1824.

The data were divided by molecular scaffold rather than by randomly assigning individual rows:

- Training set: **1,875 compounds**
- Validation set: **235 compounds**
- Held-out test set: **234 compounds**

A molecular scaffold describes the central framework of a molecule. Grouping compounds by scaffold before splitting reduces the chance that very similar chemical frameworks appear in both training and test sets. This makes the evaluation more demanding than a simple random split.

### 2.3 How does the computer read a molecule?

A SMILES string is first converted into a standardized molecular structure. The model then uses **2,071 numerical features**:

- **2,048 Morgan fingerprint bits:** These represent local chemical patterns in the molecule.
- **23 molecular descriptors:** These describe properties such as molecular size, composition, and physicochemical characteristics.

The model learns relationships between those numerical features and the HER2 activity values in the training data.

### 2.4 Which models were compared?

Four regression algorithms were evaluated:

1. Random Forest
2. ExtraTrees
3. XGBoost
4. Support Vector Regression (SVR)

The validation set was used to select the model. ExtraTrees was selected as the final HER2 potency model. The held-out test set was then used to report its final evaluation metrics.

### 2.5 HER2 model test results

The reported held-out test metrics are:

- **MAE:** 0.5279 pChEMBL
- **RMSE:** 0.6907 pChEMBL
- **R-squared:** 0.6386
- **Spearman correlation:** 0.8068

Simple meanings:

- **MAE** is the average absolute prediction error. Lower is better.
- **RMSE** measures prediction error while penalising larger errors more strongly. Lower is better.
- **R-squared** describes how much of the variation in the test labels is explained by the model. Higher is generally better.
- **Spearman correlation** measures whether the model tends to order compounds in a similar way to the measured ranking. It is useful for prioritisation.

These values describe performance on the stated held-out dataset. They do not guarantee the same performance on every new molecule or on a different chemical series.

### 2.6 What is the applicability domain?

A model can be less reliable when asked to predict a molecule that is very different from the chemistry represented in its training data. The applicability-domain calculation compares a new molecule with the training compounds using molecular similarity.

The website reports information such as:

- **In domain:** The molecule is within the configured similarity range.
- **Near edge:** The molecule is near the boundary of the configured range.
- **Outside domain:** The molecule is sufficiently dissimilar that the prediction is more extrapolative.
- **Maximum Tanimoto similarity:** The highest fingerprint similarity to a training compound.
- **Nearest training ID:** The identifier of the most similar training record.

A displayed similarity of **1.000** should be checked carefully. It may indicate an exact or near-exact standardized structure match, or it may reflect rounding. The underlying canonical SMILES and InChIKey should be compared before describing a result as independent validation. A scaffold split reduces leakage risk but does not, by itself, prove that every external example is absent from all source records or duplicate structures.

---

## 3. MoleculeNet ADMET and Toxicity Models

### 3.1 What is ADMET?

ADMET stands for:

- **Absorption:** How a substance may enter the body.
- **Distribution:** How it may move through the body.
- **Metabolism:** How it may be chemically changed by the body.
- **Excretion:** How it may be eliminated.
- **Toxicity:** Potential harmful effects.

The application predicts selected molecular endpoints associated with these areas. These models are screening aids, not substitutes for pharmacology, toxicology, or clinical testing.

### 3.2 Datasets and endpoints

The project uses five public MoleculeNet datasets:

- BBBP
- BACE
- ClinTox
- Tox21
- ESOL

The reported training collection contains **13,879 unique molecules** across **17 prediction endpoints**. The endpoints include blood–brain barrier penetration, BACE classification, two ClinTox labels, twelve Tox21 assay labels, and aqueous solubility (ESOL).

### 3.3 Two model families

Two types of models were trained and evaluated.

**A. Classical machine learning — 68 models**

These models use molecular fingerprints together with 15 RDKit descriptors. The compared algorithms include tree-based and linear methods.

**B. Graph neural networks — 51 models**

Graph neural networks read a molecule as a graph:

- Atoms are represented as nodes.
- Chemical bonds are represented as edges.
- The model learns from the atom and bond relationships.

The project includes GCN, GAT, and AttentiveFP architectures. These models were trained locally using CPU execution and early stopping.

The reported total is **123 saved model instances**: four HER2 models plus 68 classical ADMET models plus 51 graph neural-network models. For each endpoint, the deployed application uses the selected model according to the stored validation comparison.

### 3.4 How should ADMET results be explained?

The website may show a label, probability, and sometimes a threshold. A result such as `CT_TOX = 1` means that the model classified the molecule as positive under its configured threshold. It does **not** mean that the molecule has been experimentally proven toxic.

Tox21 results should be described as computational assay alerts. Some thresholds are calibrated from validation data and may be low. A prediction only slightly above a threshold is a weaker signal than a high-confidence prediction, and the biological meaning depends on the endpoint.

Likewise, a ClinTox `FDA_APPROVED` model output is not an official regulatory lookup. It must not replace verified drug-label or regulatory information. Model class encoding, probability direction, and label mapping should be checked when a known approved medicine produces a surprising classification.

---

## 4. Tools That Were Not Trained from Scratch by This Project

It is important to distinguish the project's trained models from established tools or pretrained models that are integrated into the application.

### 4.1 RDKit

RDKit is a cheminformatics toolkit. It is used for molecular parsing, SMILES validation, standardisation-related operations, fingerprints, descriptors, structural checks, and conformer preparation. It is a software toolkit, not a model trained by this project.

### 4.2 AutoDock Vina

AutoDock Vina is a molecular docking program. It searches for possible ligand poses in a prepared protein binding region and evaluates them with a scoring function. The reported Mode 1 score is a computational docking score, normally expressed in kcal/mol.

A more negative score is generally considered more favourable **when comparing results generated with the same engine and compatible settings**. It is not a measured binding free energy, an experimental IC50, or proof of binding.

### 4.3 3Dmol.js

3Dmol.js is used to display molecular structures in the browser. In this project, it visualises the HER2 protein and the ligand pose produced by docking. The viewer can show the protein cartoon, ligand representation, nearby residues, and calculated geometric contacts.

### 4.4 ChEMU BioBERT

ChEMU BioBERT is a pretrained chemical named-entity recognition model used by the separate Reaction NLP tool. It identifies chemical entity spans and reaction-condition expressions in text. It was not trained from scratch as part of the HER2 potency model.

### 4.5 ReactionT5v2 and Z3 — not part of the current primary workflow

Earlier versions of the project included retrosynthesis prediction using ReactionT5v2 and symbolic constraint checks using Z3. These functions are **not displayed as Steps 6 and 7 in the current primary Drug Discovery Workspace**. Do not describe them as required stages of the current user-facing workflow. The current primary demonstration ends with Step 5 docking and the Final HER2 Molecular Analysis Report.

---

# Part 2 — How the Website Works

## 5. Main Navigation and Website Pages

The current website navigation includes the following main areas:

- **Home:** Introduces the HER2 computational drug-discovery platform.
- **About:** Explains the research objective, scope, and approach.
- **Use Cases:** Describes how the platform can support early-stage molecular screening and research.
- **Drug Discovery Workspace:** The main five-step application.
- **Reaction NLP:** A separate supporting chemical-reaction extraction tool.
- **Contact:** Provides the contact information or enquiry route configured in the application.

Account-related pages such as registration, login, or profile should be described according to the current deployed build. Do not claim a particular security implementation, such as CSRF protection or tenant isolation, unless it has been verified in the actual code and deployment.

---

## 6. Drug Discovery Workspace — The Main Five-Step Workflow

The primary workflow consists of **five steps**. The Final HER2 Molecular Analysis Report appears below Step 5; it is a report section, not a separate numbered workflow step.

### Dashboard overview

At the top of the workspace, summary cards show information such as:

- Total workflow runs
- Molecules processed
- Generated candidates
- Completed analyses

These figures are application usage and workflow counters. They are not biological performance metrics.

### Step 1 — Molecule Input

**Purpose:** Accept a molecule and establish its identity.

The user can:

- Enter a single compound ID or name.
- Paste a SMILES string.
- Upload a CSV file containing `compound_id,smiles` columns.
- Use a supported reference molecule if the application provides that option.

The application checks whether the SMILES can be parsed and converted into a valid molecular structure. It produces a canonical SMILES representation and an InChIKey for consistent identity tracking.

For batch input, the workspace supports CSV processing subject to the configured upload and row limits. Larger batches may be processed in the background with progress updates.

**What to say in the demo:**

"In Step 1, we provide a molecule using its SMILES representation. The system validates the structure and creates a canonical representation and InChIKey. This identity is used to track the same molecule through the remaining analysis stages."

### Step 2 — Initial Molecular Analysis

**Purpose:** Evaluate the original input molecule.

The application performs several analyses:

1. Molecular parsing and structure checks using RDKit.
2. HER2 potency prediction using the selected ExtraTrees model.
3. Applicability-domain assessment.
4. Molecular quality calculations such as QED, SA Score, and PAINS alerts.
5. Physicochemical descriptor calculation, such as molecular weight, LogP, and TPSA.
6. MoleculeNet ADMET and toxicity endpoint predictions.
7. Three-dimensional conformer generation using ETKDGv3 and force-field refinement where supported.

The website displays the prediction, descriptors, warning information, and an interactive free-ligand 3D conformer view.

**Important distinction:** A free-ligand conformer is not the same as a protein-bound docking pose. The docking pose is calculated later in Step 5.

**What to say in the demo:**

"Step 2 predicts HER2 potency and estimates selected ADMET endpoints. It also calculates molecular quality and physicochemical properties. The applicability-domain result helps us understand whether the molecule is similar to the training chemistry."

### Step 3 — Deterministic Molecular Analogue Generation

**Purpose:** Create structurally related candidate molecules from a selected seed molecule.

The current implementation uses deterministic RDKit reaction SMARTS transformations. These are predefined chemical transformation rules that make controlled structural modifications, such as supported aromatic substitutions or small-group changes.

This is **not** a neural generative model and should not be presented as one.

Each generated analogue receives its own candidate ID and SMILES. The HER2 model estimates its potency, and the system reports its applicability-domain information and similarity to training compounds.

The transformations are computational suggestions. They do not establish that a compound can be synthesised or that it will be biologically active.

**What to say in the demo:**

"Step 3 generates related analogues using predefined RDKit chemical transformations. We keep the original molecule separate, assign an identity to each analogue, and estimate its HER2 activity."

### Step 4 — Generated Candidate Analysis

**Purpose:** Perform the detailed analysis on selected generated analogues.

The user selects one or more generated candidates. The application computes or retrieves:

- QED and synthetic accessibility score
- PAINS structural alerts
- MoleculeNet ADMET predictions
- Physicochemical descriptors
- Three-dimensional conformers

Already analysed candidates may be skipped to avoid unnecessary repeated computation.

The results help compare the original compound and the generated analogues using multiple types of computational evidence.

**What to say in the demo:**

"Step 4 lets us choose the analogues that deserve more detailed evaluation. The system calculates their molecular quality, ADMET predictions, and 3D conformers so that we can compare them with the original molecule."

### Step 5 — On-Demand HER2 3RCD Docking

**Purpose:** Estimate possible binding poses of selected compounds in the HER2 kinase structure.

The user selects analysed candidates and starts docking. The application runs AutoDock Vina against the prepared HER2 structure, PDB ID **3RCD, Chain A**, using the configured docking protocol.

The current full-docking protocol shown in the workspace uses **exhaustiveness 8**. Each candidate's result must remain associated with its own molecular identity, including its InChIKey. A score must never be copied from an unrelated compound.

The results table shows:

- Candidate ID and role (original or generated)
- InChIKey
- Docking status
- Vina Mode 1 score
- Docking protocol information

The docking engine may run in the background. The interface reports each candidate's status and the score when that candidate's result is saved.

**What does a negative Vina score mean?**

Vina uses a scoring function whose outputs are commonly negative. Under the same engine and compatible settings, a more negative score is generally considered more favourable. For example, -10.0 kcal/mol is more favourable by this score than -8.0 kcal/mol. This does not mean the molecule has experimentally measured binding affinity of that value.

### 3D Protein–Ligand Docking Pose Viewer

After docking, the website uses 3Dmol.js to display the selected protein–ligand pose.

The viewer can show:

- HER2 protein as a cartoon or ribbon representation.
- The docked ligand as a molecular stick representation.
- The ligand's position within the binding pocket.
- Nearby protein residues.
- Geometric contact estimates, including hydrogen-bond candidates and hydrophobic contacts when the required atom information is available.
- Interaction distances in angstroms (Å).

Controls include reset view, zoom to ligand, show/hide protein, show/hide ligand, show/hide interactions, and fullscreen where enabled.

The interaction labels are calculated from the docked coordinates and chemical geometry rules. They are computational estimates, not experimentally confirmed binding interactions.

**What to say in the demo:**

"Step 5 is the final main workflow stage. AutoDock Vina estimates a possible ligand pose in the HER2 3RCD binding region. We can inspect that pose in the 3D viewer and examine nearby residues and calculated contact distances."

---

## 7. Final HER2 Molecular Analysis Report

The Final Report appears directly below Step 5. It consolidates the information collected in the five-step workflow. It is not a separate Step 6 or Step 7.

Depending on the data available for a candidate, the report includes:

- Candidate ID and whether it is the original or a generated analogue
- InChIKey
- Predicted HER2 pChEMBL and estimated IC50
- Applicability-domain status
- QED and SA Score
- PAINS alerts
- Docking status and Mode 1 score
- Docking protocol, such as Full Docking (exhaustiveness 8)
- Candidate-specific warnings and alerts

The report can be exported as CSV. Missing information should be shown as unavailable rather than fabricated or silently converted to zero.

The report helps the researcher compare candidates, but it does not automatically identify a clinically effective drug. Potency, ADMET, and docking are different evidence types and should be interpreted together with their limitations.

**What to say in the demo:**

"The final report brings together the HER2 prediction, applicability domain, molecular quality, ADMET warnings, and docking results for the original molecule and its analogues. We can inspect the evidence side by side and export the report as CSV."

---

## 8. Reaction NLP — Separate Supporting Tool

Reaction NLP is accessible separately from the main Drug Discovery Workspace. It is not one of the five numbered workflow steps.

### 8.1 Input

The user can submit a written chemical reaction procedure. The page supports text input and the document types enabled in the current application, such as text, PDF, and DOCX.

### 8.2 What does it extract?

The ChEMU BioBERT NER model identifies chemical entity mentions such as:

- Starting materials / reactants
- Reagents and catalysts
- Solvents
- Products
- Other chemical compounds

The system also extracts or normalises reaction conditions when they are present in the source text, including:

- Temperature
- Reaction time
- Reported yield
- Quantities and volumes found through text patterns
- Solvent information and selected work-up or purification details

The application keeps source spans and model confidence where available. It may use PubChem to resolve a detected chemical name to a verified chemical identity. A structure should only be shown when the identity resolution is sufficiently supported.

### 8.3 What does it not do?

Reaction NLP is an information-extraction tool. It does not automatically prove a reaction mechanism, infer an unreported product structure, or verify that the described procedure will work experimentally. If a field is absent or a chemical identity cannot be resolved, it should remain `NOT_FOUND` or unresolved rather than being guessed.

**What to say in the demo:**

"Reaction NLP is a separate supporting tool. It reads a written reaction procedure and extracts reactants, reagents, solvents, products, and conditions such as temperature, time, and yield. It preserves the source evidence and reports missing information instead of guessing."

---

# Part 3 — Example Outputs from Demonstration Runs

The following values are examples from individual demonstration workflows. They show what the application displayed in those runs; they are not a controlled head-to-head experiment and are not experimental assay results.

## 9. Lapatinib Demonstration

One Lapatinib test run displayed:

- HER2 predicted potency: 7.79 pChEMBL
- Predicted IC50: 16.3 nM
- Docking Mode 1 score: -10.280 kcal/mol
- Applicability domain and ADMET results were displayed with the prediction.

The molecule's docking pose was visualised against HER2 3RCD Chain A. This example demonstrates identity tracking, prediction, and docking visualisation; the score is not an experimental binding measurement.

## 10. Neratinib Demonstration

The Neratinib test run displayed:

- Predicted HER2 potency: 8.33 pChEMBL
- Predicted IC50: 4.6 nM
- Applicability domain: In domain
- Maximum Tanimoto similarity: 1.000
- Docking Mode 1 score: -9.388 kcal/mol

The reported nearest training ID and 1.000 similarity require an exact structure-overlap audit. Until canonical SMILES and InChIKey comparisons are complete, this should not be described as independent external validation.

The ClinTox FDA_APPROVED endpoint is a model prediction, not an authoritative regulatory-status lookup. A known approved medicine can still receive an imperfect classifier prediction; the model output must remain separate from verified regulatory facts.

## 11. Tucatinib Demonstration

The Tucatinib test run displayed:

- Predicted HER2 potency: 8.13 pChEMBL
- Predicted IC50: 7.4 nM
- Applicability domain: In domain
- Maximum Tanimoto similarity: 1.000
- Docking Mode 1 score: -11.280 kcal/mol

The 1.000 similarity and nearest training ID also require exact overlap checking before this is counted as independent validation. The docking score is a scoring-function result, not proof that Tucatinib binds more strongly than another candidate under experimental conditions.

---

# Part 4 — How to Explain the Project During a Demo

## 12. Short Introduction (about 30–40 seconds)

"Good morning. Our project is titled AI-Based Framework for HER2-Targeted Small-Molecule Drug Discovery and Validation. We developed a computational platform to analyse molecules related to the HER2 target. It combines a trained machine-learning model for HER2 potency prediction, ADMET-related models, RDKit molecular analysis, analogue generation, and AutoDock Vina docking. The main workflow has five steps, and a separate Reaction NLP tool extracts information from chemical reaction procedures. I will now demonstrate the application."

## 13. Six-Minute Demonstration Plan

**0:00–0:40 — Introduction**

Explain HER2, the project purpose, and that this is computational research.

**0:40–1:15 — Step 1**

Show a molecule ID and SMILES. Point to the canonical SMILES and InChIKey.

**1:15–2:10 — Step 2**

Show pChEMBL, predicted IC50, applicability domain, QED, SA, and a few ADMET endpoints. Explain that these are model predictions.

**2:10–3:10 — Steps 3 and 4**

Show the three generated analogues and explain that they come from deterministic RDKit transformations. Point out that Step 4 performs detailed analysis on selected analogues.

**3:10–4:50 — Step 5**

Show the docking table and one candidate's Mode 1 score. Open the 3D viewer and point to the ligand in the HER2 binding pocket, one nearby residue, and an interaction distance.

**4:50–5:40 — Final Report**

Show the side-by-side candidate report and CSV export. Explain how warnings help interpret predictions.

**5:40–6:00 — Closing**

State the computational limitations and future need for experimental validation.

## 14. Short Conclusion to Memorise

"In conclusion, our project integrates molecular input, HER2 activity prediction, ADMET analysis, deterministic analogue generation, 3D conformer analysis, and protein–ligand docking in one computational platform. It helps researchers organise and prioritise molecules for further investigation. Experimental synthesis and biological testing are still required to confirm the predictions. Thank you."

---

# Part 5 — Common Questions and Simple Answers

## 15. Questions About the AI Models

**Q1. What is ChEMBL?**

ChEMBL is a public bioactivity database containing information about compounds and their measured biological activities. This project uses HER2-associated records from ChEMBL for the potency model dataset.

**Q2. Why did you use a scaffold split?**

A scaffold split groups molecules by their central chemical framework before dividing the data. It reduces the chance that closely related molecular frameworks appear in both training and test sets, giving a more demanding evaluation.

**Q3. Why was ExtraTrees selected?**

Four regression models were compared. ExtraTrees was selected using validation performance, and the held-out test set was used to report the final metrics.

**Q4. What is a Morgan fingerprint?**

It is a numerical representation of local chemical patterns around atoms in a molecule. The model uses these bits as input features.

**Q5. What is a graph neural network?**

It is a neural network that processes a molecule as a graph, where atoms are nodes and bonds are edges. It learns from the molecular connectivity.

**Q6. Did you train all the models yourself?**

The HER2 ExtraTrees model and the listed MoleculeNet classical and graph neural-network model instances were trained as part of the project. RDKit and AutoDock Vina are established tools. ChEMU BioBERT and ReactionT5v2 are pretrained models; they were integrated rather than trained from scratch for this project.

## 16. Questions About Chemistry and Docking

**Q7. What is SMILES?**

SMILES is a text notation used to represent a chemical structure.

**Q8. What is an InChIKey?**

It is a compact identifier derived from a chemical structure. It helps the application associate results with the correct molecule.

**Q9. What is QED?**

QED is a quantitative estimate of drug-likeness based on selected molecular properties. It is a screening descriptor, not proof of efficacy or safety.

**Q10. What is SA Score?**

The synthetic accessibility score estimates how difficult a molecule may be to synthesise based on structural features. It is not a verified synthesis route or laboratory result.

**Q11. Why are docking scores negative?**

AutoDock Vina's scoring function commonly produces negative scores. Under the same protocol, a more negative score is generally considered more favourable, but it is not a measured binding affinity.

**Q12. What is the difference between a 3D conformer and a docking pose?**

A conformer is a possible 3D shape of a free molecule. A docking pose is a predicted placement of the ligand in the protein binding region.

**Q13. What does a hydrogen bond in the viewer mean?**

It is a computationally identified geometric interaction candidate based on the docked coordinates and donor/acceptor checks. It is not an experimentally confirmed bond.

## 17. Questions About the Application

**Q14. Why generate analogues?**

Analogues allow researchers to explore how controlled structural changes may affect predicted potency and molecular properties.

**Q15. Is analogue generation done by generative AI?**

No. The current implementation uses deterministic RDKit reaction SMARTS transformations. The HER2 model scores the generated structures.

**Q16. Why do you have a separate Reaction NLP page?**

It has a different purpose. The main workflow analyses candidate molecules, while Reaction NLP extracts chemical information from written reaction procedures.

**Q17. Does the application prove that a compound is a drug?**

No. It supports computational screening and prioritisation. Experimental synthesis, biochemical testing, cellular studies, toxicity evaluation, and further development are required.

---

# Part 6 — Scientific Limitations and Responsible Interpretation

## 18. What the System Can and Cannot Claim

### The system can:

- Validate and standardise supported molecular inputs.
- Estimate HER2 potency using the trained ExtraTrees model.
- Report applicability-domain information.
- Estimate selected ADMET endpoints using trained models.
- Calculate molecular descriptors and structural alerts.
- Generate deterministic analogues using configured RDKit transformations.
- Generate 3D conformers.
- Produce protein–ligand docking poses and scoring-function results.
- Visualise the docked pose and calculate selected geometric contacts.
- Consolidate available outputs in a report.
- Extract chemical entities and reaction conditions from source text using the separate Reaction NLP tool.

### The system cannot claim:

- That a predicted IC50 is a newly measured laboratory value.
- That an ADMET prediction proves that a molecule is safe or toxic.
- That a favourable docking score proves experimental binding.
- That a geometric contact proves a biological interaction.
- That a generated analogue can definitely be synthesised.
- That a molecule is clinically effective or suitable for patients.
- That a model's prediction on a molecule with exact training overlap is independent validation.

## 19. Evaluation Data and Demonstration Data Are Different

The HER2 test metrics (MAE, RMSE, R-squared, and Spearman correlation) describe the held-out test dataset used during model evaluation.

A user-provided CSV containing only compound identifiers and SMILES does not contain experimental HER2 labels. Running predictions or docking on those molecules demonstrates that the pipeline executes; it does not provide an accuracy measurement for those new molecules.

For an independent evaluation, obtain reliable experimental HER2 activity labels for compounds that are not in the training dataset, standardise their structures, check for duplicates and close overlaps, and compare predicted values with the measured values using suitable regression metrics.

## 20. Final Project Summary

The implemented primary application is a five-step computational workflow:

1. Molecule Input
2. Initial HER2 and ADMET Analysis
3. Deterministic Molecular Analogue Generation
4. Generated Candidate Analysis
5. On-Demand HER2 3RCD Docking

The Final HER2 Molecular Analysis Report appears below Step 5. Reaction NLP remains a separate supporting tool. Retrosynthesis and Z3 are not presented as Steps 6 and 7 in the current primary workspace.

The main contribution of the project is the integration of molecular identity tracking, machine-learning predictions, cheminformatics, controlled analogue generation, docking, 3D visualisation, and transparent reporting in one research application.

The platform is intended to support early-stage computational research and candidate prioritisation. Laboratory experiments remain essential for validating any proposed biological or therapeutic value.

---

## Quick Memory Line for the Demo

**Input → Predict → Generate → Analyse → Dock → Report.**

**Reaction NLP is separate.**

**All outputs are computational until experimentally validated.**
