# HER2 AI Drug Discovery – Expanded 10-Minute Live Demo Guide
**Project title:** AI-Based Framework for HER2-Targeted Small-Molecule Drug Discovery and Validation
**Presentation length:** Approximately 10 minutes
**Audience:** Project evaluators, faculty members, researchers, and students
**Current application flow:** Five main steps, followed by the Final HER2 Molecular Analysis Report
**Separate supporting page:** Reaction NLP (`/reaction-nlp`)
---

## How to use this guide
- Lines marked **SAY** are the core words to speak during the ten-minute presentation. The core spoken script is approximately 1,430 words.
- Lines marked **OPTIONAL** are extra spoken details moved out of the timed script so you can use them if an evaluator asks for more detail. Do not read every OPTIONAL line during the ten-minute demo.
- Lines marked **DO** are actions to perform on the application screen.
- Lines marked **BACKUP** are additional technical explanations; use them only if the evaluator asks a question or more detail is needed.
- The timed presentation is designed to fit approximately ten minutes when spoken at a clear pace and combined with the screen actions.
- The complete guide is intentionally much longer than the spoken script so you have detailed explanations available for rehearsal and viva questions.
- Do not read every BACKUP line aloud during the ten-minute demo.
- Use a previously completed molecule run for the live demonstration rather than starting a long new docking run in front of the evaluators.
- Keep the five-step workflow unchanged during the presentation.
- Do not describe optional backend capabilities as if they were visible steps in the main user interface.
---

# Part A – Ten-minute spoken presentation and live demonstration

## 0:00–0:35 – Opening and project overview
**SAY 1:** Good morning everyone.  |  **SAY 2:** Today I am presenting our project titled **AI-Based Framework for HER2-Targeted Small-Molecule Drug Discovery and Validation**.  |  **SAY 3:** This project is a computational drug-discovery platform developed to support early-stage research on small molecules that may interact with the HER2 protein.
**OPTIONAL 4:** We have brought multiple research tasks into one web application.  |  **SAY 5:** These tasks include molecular input, HER2 activity prediction, ADMET analysis, molecular analogue generation, molecular docking, and three-dimensional visualization.  |  **OPTIONAL 6:** We have also developed a separate Reaction NLP workspace to extract chemical reaction information from scientific text and documents.
**OPTIONAL 7:** The application uses machine learning, deep learning, cheminformatics, and computational chemistry tools.  |  **SAY 8:** The main user-facing drug-discovery workflow contains five steps.  |  **SAY 9:** After those five steps, the application displays a combined HER2 Molecular Analysis Report.
**DO 001:** Open the application home page.  |  **DO 002:** Show the project name and the main navigation briefly.  |  **DO 003:** Move to the Drug Discovery Workspace without spending time explaining every public page.

## 0:35–1:25 – What is HER2 and why is it important?
**SAY 10:** First, I will explain what HER2 means.  |  **SAY 11:** HER2 stands for Human Epidermal Growth Factor Receptor 2.  |  **OPTIONAL 12:** It is a protein found on the surface of cells.
**SAY 13:** The protein is encoded by a gene called ERBB2.  |  **OPTIONAL 14:** HER2 belongs to a family of receptor proteins involved in cell signalling and growth regulation.  |  **SAY 15:** In some breast cancers, the HER2 gene is amplified or the HER2 protein is overexpressed.
**SAY 16:** These cancers are commonly described as HER2-positive breast cancer.  |  **OPTIONAL 17:** Excess HER2 signalling can contribute to uncontrolled cell growth.  |  **SAY 18:** This makes HER2 an important target for cancer research.
**OPTIONAL 19:** Some existing HER2-targeted medicines are small-molecule kinase inhibitors.  |  **SAY 20:** Examples include lapatinib, neratinib, and tucatinib.  |  **OPTIONAL 21:** These medicines are designed to interact with the intracellular kinase region of HER2.
**OPTIONAL 22:** Our project studies the HER2 target computationally.  |  **SAY 23:** We use the HER2 protein structure identified by PDB ID 3RCD, specifically Chain A, for our docking workflow.  |  **SAY 24:** The purpose is to prioritise molecules for further research, not to claim that our software has discovered a clinically effective medicine.
**SAY 25:** Experimental testing is still required to establish real biological activity.
**DO 004:** If the About page is available, briefly show the HER2 introduction or use the project introduction slide.  |  **DO 005:** Return to the workspace before the one-minute mark.

## 1:25–2:40 – Datasets and data preparation
**SAY 26:** I will now explain the main datasets used to build the prediction system.  |  **SAY 27:** The first dataset is the HER2 bioactivity dataset collected from ChEMBL.  |  **SAY 28:** We used the human HER2 target CHEMBL1824.
**OPTIONAL 29:** We focused on quantitative binding IC50 measurements with consistent units and relations.  |  **OPTIONAL 30:** This filtering helps us avoid mixing different types of biological measurements in one training target.  |  **SAY 31:** The initial strict-clean records represented 2,757 measurements across 2,349 source compounds.
**OPTIONAL 32:** We then used RDKit to standardise the molecular structures.  |  **OPTIONAL 33:** The standardisation process included handling disconnected salts and duplicate chemical representations.  |  **SAY 34:** After standardisation, the dataset contained 2,344 unique compounds.
**OPTIONAL 35:** These compounds represented 928 Bemis-Murcko scaffolds.  |  **OPTIONAL 36:** We converted the activity values into the pChEMBL scale for model training.  |  **OPTIONAL 37:** In this scale, a higher pChEMBL value corresponds to a lower IC50 value.
**SAY 38:** We used a scaffold-based split rather than a simple random split.  |  **OPTIONAL 39:** Scaffold splitting helps reduce the risk of very similar chemical frameworks appearing in both training and test data.  |  **SAY 40:** The training set contained 1,875 compounds.
**SAY 41:** The validation set contained 235 compounds.  |  **SAY 42:** The final test set contained 234 compounds.  |  **OPTIONAL 43:** No Bemis-Murcko scaffolds were shared between these three splits.
**OPTIONAL 44:** For additional molecular property and toxicity prediction, we used five MoleculeNet datasets.  |  **SAY 45:** They are BBBP, BACE, ClinTox, Tox21, and ESOL.  |  **SAY 46:** Together, these datasets provide 17 prediction endpoints.
**SAY 47:** The project also uses the experimental HER2 structure 3RCD from the RCSB Protein Data Bank.  |  **OPTIONAL 48:** USPTO-50K reaction data are available for the retrosynthesis evaluation work.  |  **OPTIONAL 49:** These datasets support different components of the application, so we do not treat all of them as one single training dataset.
**DO 006:** Show a prepared dataset summary or the model-training summary screen if it is already available.  |  **DO 007:** Do not open raw datasets and scroll through thousands of records during the timed demo.

## 2:40–4:05 – Model training and the 41-model inventory
**SAY 50:** Our project uses 41 machine-learning and deep-learning model components according to the current verified project inventory.  |  **SAY 51:** Thirty-eight are trained model instances, and three are pretrained open-source models.  |  **SAY 52:** The first group contains four HER2 potency models.
**SAY 53:** These are ExtraTrees, Random Forest, XGBoost, and Support Vector Regression.  |  **SAY 54:** We compared these models and selected ExtraTrees as the champion model based on validation performance.  |  **SAY 55:** For each molecule, the HER2 model receives a feature vector containing 2,071 features.
**SAY 56:** Of these, 2,048 are Morgan fingerprint bits with radius two.  |  **SAY 57:** The remaining 23 are RDKit molecular descriptors.  |  **OPTIONAL 58:** These descriptors describe properties such as molecular weight, lipophilicity, polar surface area, hydrogen-bond counts, and molecular flexibility.
**SAY 59:** On the held-out test set, the ExtraTrees model achieved an MAE of 0.5279 pChEMBL units.  |  **SAY 60:** Its test RMSE was 0.6907.  |  **SAY 61:** Its test R-squared was 0.6386.
**SAY 62:** Its Spearman correlation was 0.8068.  |  **OPTIONAL 63:** These values describe performance on the held-out dataset, not guaranteed accuracy for every new molecule.  |  **SAY 64:** We also trained 17 classical machine-learning models for the 17 MoleculeNet endpoints.
**SAY 65:** We trained another 17 graph neural network models for the same endpoints.  |  **SAY 66:** The GNN work includes architectures such as GCN, GAT, and AttentiveFP.  |  **OPTIONAL 67:** The inference service selects the suitable saved model for each endpoint using validation results.
**OPTIONAL 68:** Classification thresholds are calibrated using the validation data rather than selected using the final test set.  |  **SAY 69:** The three pretrained models are ChEMU BioBERT, ReactionT5v2, and ChemBERTa-77M-MLM.  |  **SAY 70:** ChEMU BioBERT supports chemical reaction entity extraction in the Reaction NLP workspace.
**SAY 71:** ReactionT5v2 is an optional backend capability for retrosynthesis prediction.  |  **SAY 72:** ChemBERTa is an optional molecular language-model service that provides SMILES token analysis, embeddings, and masked-token prediction.  |  **SAY 73:** ChemBERTa is not used as a HER2 potency predictor in the current application.
**OPTIONAL 74:** We also use RDKit, AutoDock Vina, and Z3 as computational tools.  |  **OPTIONAL 75:** These three tools are not included in the 41 ML/DL model count.
**DO 008:** Show the model inventory or the project architecture summary.  |  **DO 009:** If the model files are not directly visible in the interface, explain the inventory verbally rather than opening every file.

## 4:05–4:35 – Application pages and login
**SAY 76:** Before starting the molecule analysis, I will briefly show the application structure.  |  **SAY 77:** The public pages introduce the project, its purpose, and the research use cases.  |  **SAY 78:** Users can register and log in to access their workspace.
**OPTIONAL 79:** The application also includes a profile page for account information.  |  **OPTIONAL 80:** User runs and workflow history are stored so that a user can return to previous work.  |  **SAY 81:** The main research activity happens inside the Drug Discovery Workspace.
**DO 010:** Show the login page only if already logged out; otherwise avoid logging out during the demo.  |  **DO 011:** Show the workspace dashboard and workflow history cards.

## 4:35–5:15 – Step 1: Molecule input
**SAY 82:** We are now inside the main Drug Discovery Workspace.  |  **SAY 83:** The first step is Molecule Input.  |  **SAY 84:** A user can submit one molecule using its SMILES representation.
**SAY 85:** SMILES is a text notation that represents a molecular structure.  |  **SAY 86:** The user can also upload a CSV file for batch processing.  |  **SAY 87:** The batch input supports up to 500 rows.
**OPTIONAL 88:** Larger batches are handled asynchronously so the interface does not need to wait for the entire operation in one request.  |  **SAY 89:** RDKit checks whether the input can be parsed as a valid molecular structure.  |  **SAY 90:** The system standardises the molecule and generates canonical SMILES.
**SAY 91:** It also generates an InChIKey, which provides a standard identifier for tracking the molecule.  |  **OPTIONAL 92:** This molecular identity is carried through later analysis stages.
**DO 012:** Show the selected demonstration molecule's SMILES input.  |  **DO 013:** Point to the input mode for single-molecule entry and the CSV option.  |  **DO 014:** Use an already completed run if the evaluator does not need to see a fresh submission.

## 5:15–6:25 – Step 2: Initial molecular analysis
**SAY 93:** The second step is Initial Molecular Analysis.  |  **SAY 94:** The first result is the predicted HER2 potency.  |  **SAY 95:** Our ExtraTrees model reports the predicted pChEMBL value.
**SAY 96:** The application also converts this value into an estimated IC50 in nanomolar units.  |  **SAY 97:** This is a model prediction and must not be confused with a laboratory measurement.  |  **SAY 98:** The next important result is the Applicability Domain.
**SAY 99:** Applicability Domain tells us how similar the new molecule is to the training chemical space.  |  **OPTIONAL 100:** We calculate the maximum Morgan fingerprint Tanimoto similarity against the training compounds.  |  **OPTIONAL 101:** A similarity of at least 0.783 is classified as in-domain.
**OPTIONAL 102:** A value from 0.636 to below 0.783 is near the domain edge.  |  **SAY 103:** A value below 0.636 is flagged as outside the domain.  |  **SAY 104:** An outside-domain prediction is an extrapolation and should be interpreted cautiously.
**SAY 105:** We then calculate molecular properties such as molecular weight, LogP, and TPSA.  |  **SAY 106:** QED provides a combined drug-likeness desirability score.  |  **SAY 107:** The synthetic accessibility score estimates how difficult a structure may be to synthesise.
**SAY 108:** PAINS screening checks for substructures associated with potential assay-interference alerts.  |  **SAY 109:** The application also runs the 17 MoleculeNet property and toxicity endpoints.  |  **SAY 110:** These include blood-brain barrier penetration, BACE activity, ClinTox endpoints, Tox21 toxicity assays, and water solubility.
**SAY 111:** Finally, RDKit generates a three-dimensional free-ligand conformer.  |  **SAY 112:** The conformer can be inspected using the interactive three-dimensional viewer.  |  **OPTIONAL 113:** This stage gives the researcher a first computational profile of the submitted molecule.
**DO 015:** Show the HER2 pChEMBL and predicted IC50 values.  |  **DO 016:** Point to the Applicability Domain label and Tanimoto similarity.  |  **DO 017:** Show molecular properties and QED, SA Score, and PAINS results.
**DO 018:** Scroll to the ADMET table and point out selected endpoints.  |  **DO 019:** Rotate the free-ligand 3D conformer briefly.

## 6:25–7:10 – Step 3: Molecular analogue generation
**SAY 114:** The third step is Molecular Analogue Generation.  |  **SAY 115:** An analogue is a molecule made by changing part of an existing molecular structure.  |  **SAY 116:** We use RDKit reaction SMARTS rules to make controlled chemical transformations.
**SAY 117:** The generated structures are sanitised and checked for validity.  |  **OPTIONAL 118:** Duplicate structures are removed.  |  **SAY 119:** The remaining analogues are scored using the ExtraTrees HER2 model.
**SAY 120:** The default interface returns three analogues, with a configurable maximum of thirty.  |  **OPTIONAL 121:** The user can compare their predicted activity and similarity information.  |  **SAY 122:** It is important to explain that this is deterministic rule-based analogue generation.
**SAY 123:** It is not a neural generative model such as REINVENT.  |  **OPTIONAL 124:** This design makes the transformation steps easier to inspect and reproduce.
**DO 020:** Show the generated analogue list from the completed run.  |  **DO 021:** Point to the changed structures or SMILES and their predicted HER2 scores.  |  **DO 022:** Explain that the three displayed analogues are the default setting, not a hard limit of the backend.

## 7:10–7:50 – Step 4: Generated candidate analysis
**SAY 125:** The fourth step is Generated Candidate Analysis.  |  **SAY 126:** The user can select one or more generated analogues for detailed evaluation.  |  **OPTIONAL 127:** The application calculates their molecular quality properties again at candidate level.
**SAY 128:** It provides QED, synthetic accessibility, and PAINS results.  |  **SAY 129:** It also runs the MoleculeNet property and toxicity predictions.  |  **SAY 130:** A three-dimensional conformer is generated for each selected candidate.
**SAY 131:** The user can choose which candidates should proceed to docking.  |  **OPTIONAL 132:** This makes the analysis more selective before the more expensive docking operation.
**DO 023:** Show the selected-analogue controls.  |  **DO 024:** Show the candidate analysis results from the precomputed run.  |  **DO 025:** Point to the candidate selection control before moving to docking.

## 7:50–9:00 – Step 5: HER2 molecular docking and 3D viewer
**SAY 133:** The fifth step is HER2 Molecular Docking.  |  **SAY 134:** Docking estimates how a small molecule may fit into a binding region of a protein structure.  |  **SAY 135:** Our docking target is HER2 PDB 3RCD, Chain A.
**OPTIONAL 136:** The protein structure is prepared for docking, and the molecules are prepared as ligands.  |  **SAY 137:** We use AutoDock Vina version 1.2.7 with Meeko for the docking preparation workflow.  |  **SAY 138:** The user can choose Full Docking or Rapid Screening.
**SAY 139:** Full Docking uses exhaustiveness 8.  |  **SAY 140:** Rapid Screening uses exhaustiveness 2 and is intended as a preliminary, faster comparison.  |  **OPTIONAL 141:** These two modes should not be treated as identical protocols.
**SAY 142:** The docking result includes a predicted binding pose and a score reported in kilocalories per mole.  |  **SAY 143:** A more negative score is generally more favourable within the same docking protocol.  |  **SAY 144:** However, this score is not an experimentally measured binding affinity.
**SAY 145:** After docking, we display the actual Mode 1 ligand pose inside the HER2 protein structure.  |  **SAY 146:** The viewer uses 3Dmol.js to render the protein and the docked ligand.  |  **SAY 147:** We can rotate the structure, zoom into the ligand, and hide or show different visual layers.
**OPTIONAL 148:** The system also analyses nearby protein residues and estimates contacts from the docked coordinates.  |  **SAY 149:** These include possible hydrogen bonds, hydrophobic contacts, salt bridges, and close contacts.  |  **SAY 150:** These are computationally identified interactions, not experimentally confirmed bonds.
**OPTIONAL 151:** The viewer helps researchers inspect the predicted orientation of the ligand in the binding pocket.
**DO 026:** Show the completed docking result for the original molecule.  |  **DO 027:** Point out the docking mode and the Vina score.  |  **DO 028:** Open the 3D pose viewer.
**DO 029:** Rotate the protein-ligand complex.  |  **DO 030:** Use Zoom to Ligand or Reset View to show the binding region clearly.  |  **DO 031:** Toggle the protein, ligand, and interaction layers if the controls are visible.
**DO 032:** Point to the residue-contact summary.

## 9:00–9:30 – Final report and Reaction NLP
**SAY 152:** Directly below Step 5, the application displays the Final HER2 Molecular Analysis Report.  |  **SAY 153:** The report brings together the important results from the workflow.  |  **SAY 154:** We can review HER2 potency, Applicability Domain, molecular quality, ADMET warnings, and docking results.
**SAY 155:** The report also shows structured warning codes so that a researcher can understand why a candidate needs caution.  |  **SAY 156:** The results can be downloaded as a CSV file for further analysis.  |  **SAY 157:** Apart from this main workflow, we have a separate supporting tool called Reaction NLP.
**SAY 158:** Users can paste reaction text or upload TXT, PDF, or DOCX documents.  |  **SAY 159:** ChEMU BioBERT identifies chemical reaction entities such as starting materials, reagents, catalysts, solvents, products, temperature, time, and yield.  |  **SAY 160:** Rule-based patterns are used for literal quantities and reaction-condition details where appropriate.
**SAY 161:** PubChem is used to help verify chemical identities.  |  **SAY 162:** Information that is not present in the source is marked as NOT_FOUND rather than guessed.  |  **SAY 163:** Reaction NLP is a separate workspace and is not a sixth step in the main five-step workflow.
**DO 033:** Show the final report summary and the CSV download control.  |  **DO 034:** Open `/reaction-nlp` in a separate tab if time permits.  |  **DO 035:** Show a prepared extraction result rather than uploading a new document during the final seconds.

## 9:30–10:00 – Supporting models, limitations, and conclusion
**SAY 164:** We have also integrated ChemBERTa-77M-MLM as an optional backend molecular language-model service.  |  **SAY 165:** It provides SMILES tokenisation, 384-dimensional molecular embeddings, and masked-token prediction.  |  **SAY 166:** It is independent of the HER2 and ADMET prediction pipelines.
**SAY 167:** ReactionT5v2 and Z3 are also retained as optional backend capabilities, rather than visible steps in the primary five-step interface.  |  **SAY 168:** Our platform is designed to support early-stage computational research and candidate prioritisation.  |  **SAY 169:** The predictions do not prove that a molecule is safe, effective, or suitable for patients.
**SAY 170:** Laboratory synthesis, biological assays, and further scientific validation are required.  |  **SAY 171:** To conclude, we have developed a web-based platform that combines HER2 potency prediction, molecular property analysis, analogue exploration, docking, visualization, and reaction-text extraction.  |  **SAY 172:** Thank you. I am ready to answer your questions.
**DO 036:** Finish on the final report page or the project architecture page.
---

# Part B – Detailed screen-by-screen presenter notes

## B1. Home page
**BACKUP 001:** The home page introduces the research problem and provides navigation to the main application.  |  **BACKUP 002:** It should help a first-time user understand that the platform is designed for computational research.  |  **BACKUP 003:** The home page is not where molecular predictions are calculated.
**BACKUP 004:** The actual molecular processing begins in the Drug Discovery Workspace.  |  **BACKUP 005:** During a ten-minute presentation, spend no more than a few seconds on the landing page.  |  **BACKUP 006:** Avoid reading every heading or card from the home page.
**BACKUP 007:** Direct the evaluator to the main workflow quickly.

## B2. About page
**BACKUP 008:** The About page explains the scientific context and the scope of the project.  |  **BACKUP 009:** HER2 is the selected molecular target for the case study.  |  **BACKUP 010:** The application focuses on the HER2 kinase-domain structure used in the docking pipeline.
**BACKUP 011:** The About page can explain the difference between a predicted property and an experimental measurement.  |  **BACKUP 012:** Use this page if the evaluator asks why HER2 was selected.  |  **BACKUP 013:** Do not imply that the software models all biological processes of breast cancer.

## B3. Use Cases page
**BACKUP 014:** The Use Cases page describes the types of computational research tasks supported by the platform.  |  **BACKUP 015:** One use case is the early screening of a molecule against a HER2 potency model.  |  **BACKUP 016:** Another use case is comparing molecular analogues of a known compound.
**BACKUP 017:** A researcher can inspect predicted ADMET-related endpoints before deciding which molecules deserve additional attention.  |  **BACKUP 018:** Docking provides a predicted pose that can be inspected visually.  |  **BACKUP 019:** Reaction NLP can structure information from chemistry documents.
**BACKUP 020:** These use cases support research prioritisation, not clinical decision-making.

## B4. Registration, login, and profile
**BACKUP 021:** User accounts allow each researcher to access a personal workspace.  |  **BACKUP 022:** Authentication is handled through the Flask application.  |  **BACKUP 023:** Passwords are stored using a password-hashing mechanism, not as plain text.
**BACKUP 024:** Flask-Login manages authenticated sessions.  |  **BACKUP 025:** The application uses CSRF protection for supported form submissions.  |  **BACKUP 026:** Ownership checks help keep a user's workflow records associated with that account.
**BACKUP 027:** The profile page supports viewing or changing account details according to the implemented controls.  |  **BACKUP 028:** The profile may also show personal run counts.  |  **BACKUP 029:** During the live demo, show only the account functions that are actually available in the running build.

## B5. Dashboard and workflow history
**BACKUP 030:** The workspace presents summary information about workflow activity.  |  **BACKUP 031:** KPI cards can include workflow runs, processed molecules, generated candidates, and completed analyses.  |  **BACKUP 032:** Workflow history helps a user reopen an earlier run.
**BACKUP 033:** Resuming an existing run is useful during a demonstration because it avoids repeating expensive computations.  |  **BACKUP 034:** The application can process larger CSV batches asynchronously.  |  **BACKUP 035:** Progress polling allows the user interface to retrieve the current state of long-running work.
**BACKUP 036:** The database stores account and workflow information in SQLite.

## B6. Step 1 – technical notes
**BACKUP 037:** SMILES is a compact text notation for a chemical structure.  |  **BACKUP 038:** A SMILES string is not itself a two-dimensional or three-dimensional image.  |  **BACKUP 039:** RDKit parses the SMILES and builds a molecular graph.
**BACKUP 040:** The molecular graph contains atoms, bonds, bond orders, and related structural information.  |  **BACKUP 041:** Sanitisation checks whether the parsed structure satisfies chemical valence and aromaticity rules supported by RDKit.  |  **BACKUP 042:** Canonical SMILES provides a standardised text representation for tracking and comparison.
**BACKUP 043:** InChIKey is a compact identifier generated from the molecular identity.  |  **BACKUP 044:** Salt handling is important because the same active molecule can appear with different disconnected counterions.  |  **BACKUP 045:** Standardisation reduces duplicate representations of the same compound.
**BACKUP 046:** A CSV batch is useful when a researcher needs to screen multiple molecules.  |  **BACKUP 047:** The batch maximum in the current guide is 500 rows.  |  **BACKUP 048:** Batches above the configured asynchronous threshold are processed using background work and progress polling.
**BACKUP 049:** A valid SMILES does not automatically mean a molecule is biologically active.  |  **BACKUP 050:** It only means that the structure can be represented and processed by the chemical toolkit.

## B7. Step 2 – HER2 prediction technical notes
**BACKUP 051:** The HER2 model is a regression model trained to estimate pChEMBL activity.  |  **BACKUP 052:** pChEMBL is a transformed measure of potency.  |  **BACKUP 053:** For IC50 expressed in nanomolar units, the conversion used here is IC50 nM equals ten raised to the power of nine minus pChEMBL.
**BACKUP 054:** A higher predicted pChEMBL corresponds to a lower predicted IC50.  |  **BACKUP 055:** The prediction is based on patterns learned from the curated ChEMBL data.  |  **BACKUP 056:** The four evaluated HER2 algorithms were ExtraTrees, Random Forest, XGBoost, and SVR.
**BACKUP 057:** ExtraTrees was selected as the champion based on validation MAE.  |  **BACKUP 058:** The final test set was held out from model selection.  |  **BACKUP 059:** MAE measures the average absolute prediction error.
**BACKUP 060:** RMSE penalises larger prediction errors more strongly than MAE.  |  **BACKUP 061:** R-squared describes the proportion of target variance explained under the test evaluation.  |  **BACKUP 062:** Spearman correlation measures the consistency of ranking order.
**BACKUP 063:** A strong ranking correlation can be useful for prioritising molecules.  |  **BACKUP 064:** It does not mean every predicted numerical value is exact.  |  **BACKUP 065:** Applicability Domain is a separate reliability indicator.
**BACKUP 066:** It compares a submitted molecule with the training chemical space.  |  **BACKUP 067:** Morgan fingerprints encode local circular atom environments.  |  **BACKUP 068:** Tanimoto similarity compares the overlap between two binary fingerprints.
**BACKUP 069:** A molecule outside the domain is structurally less supported by the training examples.  |  **BACKUP 070:** The system flags that situation rather than presenting the prediction without qualification.

## B8. Step 2 – molecular properties and ADMET notes
**BACKUP 071:** Molecular weight is the approximate mass of the molecule.  |  **BACKUP 072:** LogP estimates partitioning between hydrophobic and aqueous environments.  |  **BACKUP 073:** TPSA describes the topological polar surface area.
**BACKUP 074:** Hydrogen-bond donors and acceptors describe structural features involved in hydrogen bonding.  |  **BACKUP 075:** Rotatable-bond count is one way to estimate molecular flexibility.  |  **BACKUP 076:** QED combines multiple molecular descriptors into a drug-likeness desirability score.
**BACKUP 077:** QED is a heuristic score rather than a clinical suitability result.  |  **BACKUP 078:** Synthetic accessibility is an estimate, not a guaranteed synthesis route.  |  **BACKUP 079:** PAINS alerts identify substructures associated with frequent-hitter behaviour in some assays.
**BACKUP 080:** A PAINS alert does not automatically prove that a compound is false or inactive.  |  **BACKUP 081:** ADMET stands for Absorption, Distribution, Metabolism, Excretion, and Toxicity.  |  **BACKUP 082:** The MoleculeNet models provide computational predictions for selected endpoints.
**BACKUP 083:** BBBP is related to blood-brain barrier penetration.  |  **BACKUP 084:** BACE is related to activity against beta-secretase 1 and is included as a benchmark endpoint.  |  **BACKUP 085:** ClinTox includes FDA approval and clinical toxicity labels.
**BACKUP 086:** Tox21 includes multiple nuclear-receptor and stress-response assay endpoints.  |  **BACKUP 087:** ESOL is used for aqueous-solubility prediction.  |  **BACKUP 088:** These endpoints do not collectively establish overall human safety.
**BACKUP 089:** The model outputs are probabilities or predicted values according to the endpoint type.  |  **BACKUP 090:** A predicted positive toxicity endpoint should be interpreted as a computational alert requiring further investigation.  |  **BACKUP 091:** A predicted negative toxicity endpoint is not proof of safety.
**BACKUP 092:** The final decision requires experimental evidence and expert review.

## B9. Step 3 – analogue generation technical notes
**BACKUP 093:** Molecular analogues are structurally related compounds.  |  **BACKUP 094:** They are generated by applying defined changes to a seed structure.  |  **BACKUP 095:** RDKit reaction SMARTS specifies the atom and bond patterns for a transformation.
**BACKUP 096:** Each transformation is applied to the molecular graph.  |  **BACKUP 097:** The resulting structures are checked for chemical validity.  |  **BACKUP 098:** Duplicate structures are removed before the final list is presented.
**BACKUP 099:** ExtraTrees gives a predicted HER2 activity score for each valid candidate.  |  **BACKUP 100:** Candidate scores allow a computational ranking for additional inspection.  |  **BACKUP 101:** The generation procedure is deterministic under the configured rules and inputs.
**BACKUP 102:** This is different from a neural generator that samples new SMILES from a learned distribution.  |  **BACKUP 103:** It is also different from reinforcement learning that updates a generator based on reward feedback.  |  **BACKUP 104:** The application currently uses the default of three analogues to keep the user workflow manageable.
**BACKUP 105:** The backend maximum can be higher when explicitly configured.  |  **BACKUP 106:** The most promising predicted score should not be treated as proof of experimental potency.

## B10. Step 4 – candidate-level analysis notes
**BACKUP 107:** Step 4 allows the user to choose which generated analogues deserve deeper inspection.  |  **BACKUP 108:** Candidate selection helps avoid spending docking time on every generated structure.  |  **BACKUP 109:** Selected analogues are analysed using the same molecular quality and property framework.
**BACKUP 110:** The analysis includes QED, SA Score, PAINS, and MoleculeNet predictions.  |  **BACKUP 111:** Three-dimensional conformers help the user inspect candidate geometry.  |  **BACKUP 112:** A free-ligand conformer is not the same as a protein-bound docking pose.
**BACKUP 113:** The ligand may adopt a different conformation inside a protein binding site.  |  **BACKUP 114:** Docking is performed later in Step 5.

## B11. Step 5 – docking technical notes
**BACKUP 115:** Molecular docking estimates a possible orientation of a ligand inside a protein binding site.  |  **BACKUP 116:** The protein structure used in this application is HER2 PDB 3RCD, Chain A.  |  **BACKUP 117:** The structure was selected as the target receptor for the current HER2 case study.
**BACKUP 118:** Meeko helps prepare ligand and receptor representations for AutoDock Vina.  |  **BACKUP 119:** AutoDock Vina searches for candidate poses and scores them according to its scoring function.  |  **BACKUP 120:** Full Docking uses exhaustiveness 8 in this application.
**BACKUP 121:** Rapid Screening uses exhaustiveness 2.  |  **BACKUP 122:** Rapid Screening is a preliminary mode intended to reduce compute time.  |  **BACKUP 123:** A Rapid result should not be presented as equivalent to a Full Docking result.
**BACKUP 124:** A more negative Vina score is generally more favourable under the same setup.  |  **BACKUP 125:** Scores should be compared using the same receptor preparation and docking settings.  |  **BACKUP 126:** A docking score is not a measured free energy or laboratory binding affinity.
**BACKUP 127:** Docking does not model every aspect of protein flexibility or the biological environment.  |  **BACKUP 128:** A docking pose is a computational hypothesis.  |  **BACKUP 129:** Redocking a known co-crystallised ligand can be used as a protocol sanity check.
**BACKUP 130:** Such a check does not prove that every new ligand prediction is correct.

## B12. Three-dimensional pose viewer notes
**BACKUP 131:** 3Dmol.js is used for interactive molecular visualization in the browser.  |  **BACKUP 132:** The protein can be displayed in a cartoon representation.  |  **BACKUP 133:** The ligand can be displayed using a stick representation.
**BACKUP 134:** The viewer can centre attention on the ligand.  |  **BACKUP 135:** The user can zoom, rotate, and reset the view.  |  **BACKUP 136:** The interface can hide or show the protein, ligand, and interactions.
**BACKUP 137:** Contact analysis uses the coordinates from the predicted pose.  |  **BACKUP 138:** Nearby residues are identified around the docked ligand.  |  **BACKUP 139:** Hydrogen-bond candidates are estimated using geometric and chemical checks where available.
**BACKUP 140:** Hydrophobic contacts are estimated from nearby non-polar atoms.  |  **BACKUP 141:** Salt-bridge and close-contact categories are also estimated from distances and atom types.  |  **BACKUP 142:** These interaction labels are aids for visual interpretation.
**BACKUP 143:** They are not direct experimental measurements of bond strength.

## B13. Final report notes
**BACKUP 144:** The final report is placed directly after Step 5.  |  **BACKUP 145:** It consolidates results from the earlier workflow stages.  |  **BACKUP 146:** The report helps compare the original molecule and its selected analogues.
**BACKUP 147:** The report includes predicted potency and Applicability Domain information.  |  **BACKUP 148:** It includes molecular quality metrics and available ADMET predictions.  |  **BACKUP 149:** It includes docking results when docking has been completed.
**BACKUP 150:** Warning codes provide a structured way to identify concerns.  |  **BACKUP 151:** OUTSIDE_DOMAIN indicates that the molecule is outside the defined similarity range.  |  **BACKUP 152:** ADMET_CT_TOX indicates a relevant ClinTox model alert.
**BACKUP 153:** ADMET_TOX21 indicates one or more relevant Tox21 alerts.  |  **BACKUP 154:** PAINS_ALERT indicates a PAINS substructure alert.  |  **BACKUP 155:** MISSING_DOCKING indicates docking evidence is not available for that candidate.
**BACKUP 156:** The CSV download can support later review in spreadsheet software.

## B14. Reaction NLP notes
**BACKUP 157:** Reaction NLP is a separate supporting workspace.  |  **BACKUP 158:** Its purpose is to convert unstructured chemistry text into structured reaction information.  |  **BACKUP 159:** It accepts pasted text and supported TXT, PDF, and DOCX uploads.
**BACKUP 160:** PDF extraction uses text extraction from the document.  |  **BACKUP 161:** The tool does not guarantee correct extraction from every scanned or image-only PDF.  |  **BACKUP 162:** ChEMU BioBERT is used for chemical reaction named-entity recognition.
**BACKUP 163:** It identifies starting materials, reagents or catalysts, solvents, products, and selected reaction conditions.  |  **BACKUP 164:** Pattern-based processing extracts literal values such as quantities, volumes, and ratios where supported.  |  **BACKUP 165:** PubChem helps resolve chemical names to chemical identities.
**BACKUP 166:** RDKit and formula checks can help validate resolved structures.  |  **BACKUP 167:** Ambiguous names must be treated cautiously.  |  **BACKUP 168:** The tool preserves missing information as NOT_FOUND.
**BACKUP 169:** It should not invent a temperature, reaction time, solvent, or yield that is absent from the source.  |  **BACKUP 170:** Reaction NLP is not the same as retrosynthesis.  |  **BACKUP 171:** Reaction NLP extracts information from a provided reaction description.
**BACKUP 172:** Retrosynthesis predicts possible precursor structures from a target molecule.  |  **BACKUP 173:** The two capabilities can complement one another, but automatic route-evidence linkage is not part of the main five-step user workflow.

## B15. ChemBERTa notes
**BACKUP 174:** ChemBERTa-77M-MLM is a pretrained molecular language model based on a RoBERTa-style architecture.  |  **BACKUP 175:** The 77M label refers to the scale of the pretraining corpus, not the number of model parameters.  |  **BACKUP 176:** The current integration uses the model for SMILES tokenisation and masked-language modelling.
**BACKUP 177:** The service can return 384-dimensional embeddings.  |  **BACKUP 178:** The service can predict likely tokens at a masked position.  |  **BACKUP 179:** The model is loaded lazily and cached for reuse.
**BACKUP 180:** The measured first load in the reported CPU test was approximately 12.23 seconds.  |  **BACKUP 181:** The measured embedding inference was approximately 50.77 milliseconds for the tested input.  |  **BACKUP 182:** The measured masked-token inference was approximately 32.96 milliseconds for the tested input.
**BACKUP 183:** The benchmark showed an increase in process working-set memory of approximately 333.82 MB after loading and inference.  |  **BACKUP 184:** These measurements apply to the reported test environment and input, not every computer.  |  **BACKUP 185:** ChemBERTa is independent of the current HER2 potency model.
**BACKUP 186:** It is not a validated HER2 inhibitor generator in this implementation.

## B16. Retrosynthesis and Z3 notes
**BACKUP 187:** ReactionT5v2 is retained as an optional backend retrosynthesis capability.  |  **BACKUP 188:** Retrosynthesis works in the opposite direction to forward synthesis planning.  |  **BACKUP 189:** It starts from a target molecule and predicts possible precursor molecules.
**BACKUP 190:** Multi-step planning can recursively expand predicted precursors.  |  **BACKUP 191:** A predicted route needs review because model suggestions do not guarantee experimental feasibility.  |  **BACKUP 192:** The current primary five-step workflow does not expose retrosynthesis as Step 6.
**BACKUP 193:** Z3 is a satisfiability-modulo-theories solver.  |  **BACKUP 194:** It can evaluate whether encoded rules are jointly satisfied.  |  **BACKUP 195:** The project backend contains synthesis-constraint rules that can produce SAT, UNSAT, or UNKNOWN outcomes.
**BACKUP 196:** SAT means the encoded constraints can be satisfied by the supplied values.  |  **BACKUP 197:** UNSAT means the encoded constraints conflict under the supplied formulation.  |  **BACKUP 198:** UNKNOWN means the solver could not establish either result within its reasoning conditions.
**BACKUP 199:** Z3 only verifies rules that developers explicitly encode.  |  **BACKUP 200:** Z3 cannot prove that a molecule treats cancer or is biologically safe.  |  **BACKUP 201:** Retrosynthesis and Z3 are supporting backend capabilities, not displayed stages in the main five-step UI.

## B17. Technology stack notes
**BACKUP 202:** The backend is built with Python and Flask.  |  **BACKUP 203:** Flask defines application routes and connects the user interface to backend services.  |  **BACKUP 204:** SQLAlchemy provides database interaction.
**BACKUP 205:** SQLite stores application records locally.  |  **BACKUP 206:** Flask-Login supports user-session handling.  |  **BACKUP 207:** Flask-WTF provides form and CSRF-related protection.
**BACKUP 208:** The frontend uses HTML, Tailwind CSS, custom design tokens, and JavaScript.  |  **BACKUP 209:** 3Dmol.js provides the browser-based molecular viewer.  |  **BACKUP 210:** Scikit-learn supports classical machine-learning models.
**BACKUP 211:** XGBoost is used for gradient-boosted tree modelling.  |  **BACKUP 212:** PyTorch supports the graph neural network models.  |  **BACKUP 213:** Hugging Face Transformers loads the pretrained language models.
**BACKUP 214:** RDKit handles core cheminformatics operations.  |  **BACKUP 215:** AutoDock Vina performs molecular docking.  |  **BACKUP 216:** Meeko supports structure preparation for docking.
**BACKUP 217:** Docker packages the runtime and dependencies into a consistent environment.  |  **BACKUP 218:** The project is configured for CPU-based execution in the demonstrated environment.  |  **BACKUP 219:** CPU execution improves portability but can make some operations slower than GPU execution.
**BACKUP 220:** The application uses background processing and caching where available to improve responsiveness.

## B18. Database, security, and deployment notes
**BACKUP 221:** SQLite is used as the local application database.  |  **BACKUP 222:** The database stores user and workflow-related records according to the application schema.  |  **BACKUP 223:** The model artifacts and datasets are stored separately from ordinary account records.
**BACKUP 224:** Docker bind mounts preserve selected host directories across container restarts.  |  **BACKUP 225:** These mounted directories include model, dataset, database, prediction, prepared-structure, test-data, and Hugging Face cache locations as configured.  |  **BACKUP 226:** The run script provides a convenient way to start the Docker deployment on Windows.
**BACKUP 227:** The local application is exposed at the configured localhost address and port.  |  **BACKUP 228:** In the current demonstration setup, the application is accessed at `http://127.0.0.1:5050`.  |  **BACKUP 229:** The exact address can differ if the Docker port mapping is changed.
**BACKUP 230:** API keys and passwords must remain in environment configuration and must never be shown in a presentation.

## B19. Evaluation and benchmark notes
**BACKUP 231:** The HER2 model benchmark uses a held-out scaffold split.  |  **BACKUP 232:** The reported ExtraTrees test MAE is 0.5279 pChEMBL units.  |  **BACKUP 233:** The reported ExtraTrees test RMSE is 0.6907.
**BACKUP 234:** The reported ExtraTrees test R-squared is 0.6386.  |  **BACKUP 235:** The reported ExtraTrees Spearman correlation is 0.8068.  |  **BACKUP 236:** These are model-evaluation metrics, not the confidence of one individual prediction.
**BACKUP 237:** MoleculeNet models are evaluated per endpoint.  |  **BACKUP 238:** Different endpoints may select different model families.  |  **BACKUP 239:** Classification thresholds are chosen from validation data through the configured calibration process.
**BACKUP 240:** ESOL is a regression endpoint and is evaluated using regression metrics.  |  **BACKUP 241:** The current guide reports a small labelled Reaction NLP evaluation set of five reaction cases.  |  **BACKUP 242:** That evaluation reported micro Precision, Recall, and F1 of 0.9737.
**BACKUP 243:** Because the labelled set is small, these scores should be presented as preliminary rather than broad evidence of general NLP performance.  |  **BACKUP 244:** The current guide reports a held-out retrosynthesis test of twenty USPTO-50K reactions.  |  **BACKUP 245:** The reported valid-SMILES rate is 0.95.
**BACKUP 246:** The reported Top-1 accuracy is 0.05.  |  **BACKUP 247:** The reported Top-3 accuracy is 0.15.  |  **BACKUP 248:** The reported Top-5 accuracy is 0.20.
**BACKUP 249:** These results should be described with the sample size and evaluation protocol.  |  **BACKUP 250:** A small test set does not support a broad claim that retrosynthesis is solved.  |  **BACKUP 251:** The ChemBERTa CPU test reports three passing tests.
**BACKUP 252:** Its reported performance is measured using a specific SMILES input and local CPU environment.  |  **BACKUP 253:** The project also includes a closed-loop and Z3 simulation on a named test molecule.  |  **BACKUP 254:** The reported simulation includes two cycles and nine unique candidates.
**BACKUP 255:** A simulation or backend test is not the same as a fully integrated automated loop in the primary user interface.

## B20. Scientific limitations and safe claims
**BACKUP 256:** HER2 potency predictions are computational estimates.  |  **BACKUP 257:** ADMET predictions are computational estimates.  |  **BACKUP 258:** Vina scores are docking scores, not experimental binding affinities.
**BACKUP 259:** A predicted docking pose does not prove a ligand binds in a living system.  |  **BACKUP 260:** A favourable predicted score does not prove a molecule is a successful drug.  |  **BACKUP 261:** QED is a desirability metric, not a regulatory approval metric.
**BACKUP 262:** SA Score is an estimated synthetic-accessibility metric, not a completed synthesis protocol.  |  **BACKUP 263:** PAINS screening identifies alerts and does not establish the truth or falsehood of biological activity.  |  **BACKUP 264:** An outside-domain model prediction needs extra caution.
**BACKUP 265:** NLP output can be affected by document quality, unusual chemical names, and missing context.  |  **BACKUP 266:** A missing condition should remain missing rather than being inferred without evidence.  |  **BACKUP 267:** Retrosynthesis proposals require chemical review and practical validation.
**BACKUP 268:** Z3 only checks the constraints that have been explicitly encoded.  |  **BACKUP 269:** No wet-lab synthesis or biological testing is included in the current computational demonstration.  |  **BACKUP 270:** The platform prioritises molecules for further investigation.
---

# Part C – Suggested live-demo click sequence

## Before the evaluators arrive
**DO 037:** Start Docker using the project's normal run script.  |  **DO 038:** Confirm the Flask application opens at the configured localhost address.  |  **DO 039:** Confirm the database is accessible.
**DO 040:** Confirm the login account is ready.  |  **DO 041:** Open the workflow page.  |  **DO 042:** Open a completed molecule run.
**DO 043:** Confirm the HER2 potency result is visible.  |  **DO 044:** Confirm the Applicability Domain result is visible.  |  **DO 045:** Confirm the ADMET table has loaded.
**DO 046:** Confirm the generated analogues are visible.  |  **DO 047:** Confirm candidate analysis results are available.  |  **DO 048:** Confirm the docking job has completed for the selected example.
**DO 049:** Confirm the pose viewer opens without an error.  |  **DO 050:** Confirm the final report is visible.  |  **DO 051:** Confirm CSV download is available.
**DO 052:** Keep the Reaction NLP page ready in another browser tab.  |  **DO 053:** Keep an example reaction document available locally.  |  **DO 054:** Do not expose `.env`, credentials, tokens, or private API keys.
**DO 055:** Close development consoles that are not relevant to the presentation.

## During the presentation
**DO 056:** Begin on the landing page.  |  **DO 057:** Move to the workspace after the HER2 introduction.  |  **DO 058:** Use the completed run to show the molecule input and its identity.
**DO 059:** Scroll to Step 2 and show the HER2 prediction.  |  **DO 060:** Explain the domain label before discussing the numerical score.  |  **DO 061:** Show the molecular properties and ADMET output.
**DO 062:** Move to Step 3 and show the analogue list.  |  **DO 063:** Explain that the transformation engine uses RDKit reaction SMARTS.  |  **DO 064:** Move to Step 4 and show candidate selection.
**DO 065:** Explain that candidate analysis is completed before docking.  |  **DO 066:** Move to Step 5 and show the Vina result.  |  **DO 067:** Open the pose viewer.
**DO 068:** Rotate the protein-ligand pose once or twice.  |  **DO 069:** Point to a displayed interaction example.  |  **DO 070:** Move to the Final HER2 Molecular Analysis Report.
**DO 071:** Point to the warning summary.  |  **DO 072:** Mention that the report can be downloaded as CSV.  |  **DO 073:** Open the Reaction NLP tab.
**DO 074:** Explain the extracted fields.  |  **DO 075:** Finish with the scientific limitation statement.

## If time becomes short
**DO 076:** Do not start a new docking job.  |  **DO 077:** Skip the public contact page.  |  **DO 078:** Skip the profile-editing demonstration.
**DO 079:** Do not open every saved model file.  |  **DO 080:** Show only one molecule and two or three analogues.  |  **DO 081:** Show one docking pose rather than every candidate pose.
**DO 082:** Give the model inventory verbally.  |  **DO 083:** Keep Reaction NLP to one short demonstration.  |  **DO 084:** Preserve the final scientific limitation statement even if time is short.
---

# Part D – Viva questions and suggested answers

## D1. Project purpose
**Q001: What is the main purpose of this project?**  **A001:** The purpose is to build a computational platform that helps researchers analyse and prioritise small molecules for HER2-targeted research using potency prediction, molecular property prediction, analogue generation, docking, visualization, and reaction-text extraction.
**Q002: Why did you choose HER2?**  **A002:** HER2 is a clinically important cancer-related target with known small-molecule inhibitors and publicly available structural and bioactivity data. This makes it suitable for demonstrating computational drug-discovery methods.
**Q003: Does the application cure breast cancer?**  **A003:** No. It is a computational research platform. It does not diagnose, treat, or cure cancer. Laboratory and biological validation are required.
**Q004: What is the difference between HER2 and ERBB2?**  **A004:** ERBB2 is the gene name, while HER2 is the commonly used name for the protein encoded by that gene.
**Q005: What does HER2-positive mean?**  **A005:** It describes cancer in which the HER2 gene or protein is present at abnormally high levels according to clinical testing criteria.

## D2. Dataset and model training
**Q006: Why did you use ChEMBL?**  **A006:** ChEMBL provides curated bioactivity records linking chemical compounds to biological targets and measured activity endpoints.
**Q007: Why did you use only binding IC50 records for the HER2 model?**  **A007:** We wanted a more consistent training target. Mixing IC50, Ki, Kd, and EC50 without a carefully designed modelling strategy could introduce endpoint inconsistency.
**Q008: Why did you use scaffold splitting?**  **A008:** Scaffold splitting separates chemical frameworks between training, validation, and test sets. It provides a more challenging estimate of how the model may generalise to different molecular scaffolds.
**Q009: What is a Bemis-Murcko scaffold?**  **A009:** It is a framework representation that retains the ring systems and linkers of a molecule while removing many substituent details.
**Q010: Why did you choose ExtraTrees?**  **A010:** We compared four regression algorithms and selected ExtraTrees because it achieved the lowest validation MAE in our training experiment.
**Q011: What does 2,071 features mean?**  **A011:** Each molecule is represented by 2,048 Morgan fingerprint bits and 23 RDKit descriptors, giving 2,071 input features.
**Q012: What is a Morgan fingerprint?**  **A012:** It is a numerical representation of local atom environments in a molecule and is useful for similarity calculations and machine-learning features.
**Q013: What does pChEMBL mean?**  **A013:** It is a negative logarithmic activity scale. Higher values generally indicate stronger potency for comparable measurements.
**Q014: What is MAE?**  **A014:** Mean Absolute Error is the average absolute difference between predicted and measured values.
**Q015: What is RMSE?**  **A015:** Root Mean Squared Error is the square root of the average squared prediction error and gives greater weight to larger errors.
**Q016: What is R-squared?**  **A016:** It describes how much of the variance in the target values is explained by the model under the evaluation setup.
**Q017: What is Spearman correlation?**  **A017:** It measures how well the predicted ranking agrees with the actual ranking.
**Q018: Why are there 41 models?**  **A018:** The current inventory contains four HER2 models, 17 MoleculeNet classical models, 17 MoleculeNet GNN models, and three pretrained models, giving 41 ML/DL model components.
**Q019: Are RDKit, Vina, and Z3 included in the 41 models?**  **A019:** No. They are computational tools, not ML/DL model components.
**Q020: Why are there two MoleculeNet model families?**  **A020:** Classical models use fingerprints and descriptors, while GNN models learn from atom and bond graph representations. Comparing them gives alternative modelling approaches for the endpoints.

## D3. ADMET and molecular analysis
**Q021: What does ADMET stand for?**  **A021:** Absorption, Distribution, Metabolism, Excretion, and Toxicity.
**Q022: Why is ADMET important?**  **A022:** A molecule with predicted target activity may still have property or toxicity concerns. ADMET screening helps identify possible issues for further research.
**Q023: Does a negative toxicity prediction prove safety?**  **A023:** No. It only means the model did not predict a positive result for that particular endpoint under its current threshold. It is not proof of human safety.
**Q024: What is QED?**  **A024:** Quantitative Estimate of Drug-likeness is a score combining several molecular properties into a desirability measure.
**Q025: What is SA Score?**  **A025:** It is a computational estimate of synthetic accessibility based on molecular structural features.
**Q026: What are PAINS alerts?**  **A026:** They are structural alerts for substructures that may cause misleading or nonspecific activity in some biological assays.
**Q027: What is Applicability Domain?**  **A027:** It estimates whether a new molecule is sufficiently similar to the chemical space represented in the model's training data.
**Q028: Why do you show Tanimoto similarity?**  **A028:** It provides a measurable fingerprint-similarity comparison between the input molecule and training molecules.

## D4. Molecular generation
**Q029: Is the current analogue generator a neural network?**  **A029:** No. The current main workflow uses deterministic RDKit reaction SMARTS transformations, followed by chemical validation and ExtraTrees scoring.
**Q030: Why did you use RDKit SMARTS?**  **A030:** It allows us to define controlled chemical transformations and inspect how each analogue is produced.
**Q031: Does the highest ExtraTrees score prove the best drug candidate?**  **A031:** No. It only ranks the predicted HER2 activity. Other properties, domain warnings, docking, experiments, and expert review are still required.
**Q032: Why generate only three analogues by default?**  **A032:** Three is the default display setting to keep the workflow manageable and reduce downstream computation. The backend supports a higher configured maximum.

## D5. Docking and visualization
**Q033: What is molecular docking?**  **A033:** It is a computational method for estimating possible ligand poses in a protein binding site and scoring those poses using a defined model.
**Q034: Why did you use PDB 3RCD?**  **A034:** It is the selected HER2 kinase-domain structure used as the receptor in the current application.
**Q035: Why Chain A?**  **A035:** Chain A is the receptor chain configured and prepared for this docking workflow.
**Q036: What is AutoDock Vina?**  **A036:** It is a molecular docking program that searches ligand poses and evaluates them using a scoring function.
**Q037: Why are docking scores negative?**  **A037:** Vina's scoring convention commonly reports negative scores. Within the same protocol, more negative values are generally treated as more favourable predicted scores.
**Q038: Is a score of minus eleven experimentally better than minus eight?**  **A038:** It is more favourable according to the same Vina scoring setup, but it does not prove a stronger experimental binding affinity.
**Q039: What is the difference between Rapid and Full Docking?**  **A039:** The configured exhaustiveness differs. Rapid uses exhaustiveness two for preliminary screening, while Full uses exhaustiveness eight for a more extensive search.
**Q040: What is 3Dmol.js?**  **A040:** It is a JavaScript library used to display and interact with molecular structures in a web browser.
**Q041: Are the displayed hydrogen bonds experimentally confirmed?**  **A041:** No. They are computational interaction estimates derived from the docked coordinates and contact rules.

## D6. Reaction NLP and pretrained models
**Q042: What is Reaction NLP used for?**  **A042:** It extracts structured reaction entities and conditions from chemistry text and supported documents.
**Q043: Which model does Reaction NLP use?**  **A043:** It uses the ChEMU BioBERT named-entity-recognition model, together with pattern-based extraction and chemical identity checks.
**Q044: Does BioBERT extract every quantity and condition?**  **A044:** Not necessarily. The system combines NER with text-pattern rules, and any value not found is marked as NOT_FOUND.
**Q045: Why use PubChem?**  **A045:** PubChem provides chemical information that can help resolve names and verify chemical identities.
**Q046: What is ChemBERTa?**  **A046:** It is a pretrained molecular language model that processes SMILES strings. Our integration provides tokenisation, embeddings, and masked-token prediction.
**Q047: Does ChemBERTa predict HER2 potency in this project?**  **A047:** No. The current ChemBERTa service is separate from the ExtraTrees HER2 potency model.
**Q048: What is ReactionT5v2?**  **A048:** It is a pretrained sequence-to-sequence model used as an optional backend capability for retrosynthesis prediction.

## D7. Backend and software architecture
**Q049: Why did you use Flask?**  **A049:** Flask provides a lightweight Python web framework for routes, request handling, and connecting backend services to the frontend.
**Q050: Why SQLite?**  **A050:** SQLite is a lightweight relational database suitable for a local demonstration application and its user and workflow records.
**Q051: Why Docker?**  **A051:** Docker packages the application and its dependencies into a consistent environment, reducing operating-system dependency problems.
**Q052: Why do you use background processing?**  **A052:** Docking and batch workflows can take time. Background processing allows the user interface to remain responsive and retrieve job status separately.
**Q053: Why is the application CPU-based?**  **A053:** The current deployment is configured to run in a CPU environment so it can be demonstrated without a dedicated NVIDIA GPU.
**Q054: What is the role of Z3?**  **A054:** Z3 checks whether explicitly encoded constraints can be satisfied. Its backend role is separate from the main five-step UI.
**Q055: Is the complete original closed-loop framework visible in the current UI?**  **A055:** No. The current primary interface is a five-step user-driven workflow. Some supporting backend capabilities are retained separately.

## D8. Evaluation and limitations
**Q056: Have you performed laboratory validation?**  **A056:** No. The current project is computational and does not include wet-lab synthesis or biological assays.
**Q057: Can the application approve a new cancer drug?**  **A057:** No. Drug approval requires extensive experimental, clinical, and regulatory evidence.
**Q058: What is the main limitation of the project?**  **A058:** The predictions depend on training data, model assumptions, selected protein structures, and computational methods. Experimental validation is outside the current implementation.
**Q059: Why should a researcher use this application?**  **A059:** It brings multiple computational screening and analysis functions into one workspace and helps compare candidates before deciding which ones deserve further investigation.
**Q060: What can be improved in future work?**  **A060:** Future work can include larger labelled evaluations, integration of route evidence, automated refinement, neural molecular generation, additional docking methods, and target configurability.
---

# Part E – Final rehearsal checklist
**CHECK 001:** I can say the full project title without hesitation.  |  **CHECK 002:** I can explain HER2 in two or three simple sentences.  |  **CHECK 003:** I can explain why HER2 is relevant to breast cancer research.
**CHECK 004:** I know the difference between the HER2 protein and ERBB2 gene.  |  **CHECK 005:** I can explain the ChEMBL HER2 dataset.  |  **CHECK 006:** I remember the final standardised compound count of 2,344.
**CHECK 007:** I remember the scaffold split of 1,875, 235, and 234.  |  **CHECK 008:** I can explain why scaffold splitting was used.  |  **CHECK 009:** I remember the four HER2 models.
**CHECK 010:** I know why ExtraTrees was selected.  |  **CHECK 011:** I can explain the 2,071 input features.  |  **CHECK 012:** I remember the ExtraTrees test metrics.
**CHECK 013:** I can explain Applicability Domain.  |  **CHECK 014:** I know the three Applicability Domain ranges.  |  **CHECK 015:** I can name all five MoleculeNet datasets.
**CHECK 016:** I can explain that MoleculeNet contains 17 endpoints.  |  **CHECK 017:** I can explain the difference between classical ML and GNN models.  |  **CHECK 018:** I can state the current 41-model inventory.
**CHECK 019:** I do not count RDKit, Vina, or Z3 as ML/DL models.  |  **CHECK 020:** I can explain the purpose of ChEMU BioBERT.  |  **CHECK 021:** I can explain the current ChemBERTa service accurately.
**CHECK 022:** I do not say ChemBERTa predicts HER2 activity.  |  **CHECK 023:** I can explain the role of ReactionT5v2.  |  **CHECK 024:** I know that ReactionT5v2 is an optional backend capability.
**CHECK 025:** I can explain the purpose of RDKit.  |  **CHECK 026:** I know what SMILES represents.  |  **CHECK 027:** I can explain canonical SMILES and InChIKey.
**CHECK 028:** I can explain QED, SA Score, and PAINS.  |  **CHECK 029:** I can explain the five ADMET letters.  |  **CHECK 030:** I can name the five main workflow steps in order.
**CHECK 031:** I know that the Final Report appears below Step 5.  |  **CHECK 032:** I can explain that the analogue generator uses reaction SMARTS.  |  **CHECK 033:** I do not describe the current generator as REINVENT or a neural generator.
**CHECK 034:** I can explain the difference between a free-ligand conformer and a docked pose.  |  **CHECK 035:** I know the docking target is PDB 3RCD Chain A.  |  **CHECK 036:** I can explain AutoDock Vina in simple words.
**CHECK 037:** I remember Full Docking uses exhaustiveness eight.  |  **CHECK 038:** I remember Rapid Screening uses exhaustiveness two.  |  **CHECK 039:** I can explain why docking scores are negative.
**CHECK 040:** I do not call a docking score an experimental binding affinity.  |  **CHECK 041:** I can operate the 3D viewer.  |  **CHECK 042:** I can show the final report and CSV download.
**CHECK 043:** I can open the Reaction NLP page quickly.  |  **CHECK 044:** I can explain what NOT_FOUND means.  |  **CHECK 045:** I know NLP is a separate supporting module, not Step 6.
**CHECK 046:** I know Z3 is optional backend functionality, not a visible main workflow step.  |  **CHECK 047:** I do not claim the full automated closed loop is integrated into the main UI.  |  **CHECK 048:** I can explain why laboratory validation is still necessary.
**CHECK 049:** I have a completed sample run ready.  |  **CHECK 050:** I have tested the application before the presentation.
---

# Part F – Suggested timing card
| Time | Topic | Main screen |
|---|---|---|
| 0:00–0:35 | Opening and project purpose | Home page |
| 0:35–1:25 | HER2 introduction | About / introduction |
| 1:25–2:40 | Dataset preparation | Dataset summary |
| 2:40–4:05 | Model training and 41 models | Model summary |
| 4:05–4:35 | Application pages | Workspace |
| 4:35–5:15 | Step 1 – Molecule Input | Workflow Step 1 |
| 5:15–6:25 | Step 2 – Initial Analysis | Workflow Step 2 |
| 6:25–7:10 | Step 3 – Analogue Generation | Workflow Step 3 |
| 7:10–7:50 | Step 4 – Candidate Analysis | Workflow Step 4 |
| 7:50–9:00 | Step 5 – Docking and 3D viewer | Workflow Step 5 |
| 9:00–9:30 | Final Report and Reaction NLP | Report / Reaction NLP |
| 9:30–10:00 | Other models, limitations, conclusion | Final report |
---

# Part G – Short phrases to use when moving between screens
**TRANSITION 001:** Now that we have understood the target, let us see how the molecular data are prepared.  |  **TRANSITION 002:** After preparing the dataset, we trained and compared multiple prediction models.  |  **TRANSITION 003:** I will now move from model development to the actual web application.
**TRANSITION 004:** The first step is to provide the molecule in a standard chemical representation.  |  **TRANSITION 005:** Once the input is validated, the system performs its initial analysis.  |  **TRANSITION 006:** After the original molecule is analysed, we can explore structurally related analogues.
**TRANSITION 007:** The next step lets us select only the candidates that deserve deeper analysis.  |  **TRANSITION 008:** Now we can inspect how the selected molecules may fit into the HER2 structure.  |  **TRANSITION 009:** The report brings the important results together in one place.
**TRANSITION 010:** I will finish by showing the separate Reaction NLP support tool.  |  **TRANSITION 011:** These results are useful for prioritisation, but they still need experimental confirmation.
---

# Part H – Important wording: say this, not that
| Avoid saying | Say this instead |
|---|---|
| The AI discovered a new cancer drug. | The platform computationally screens and prioritises candidate molecules. |
| The molecule definitely binds HER2. | Docking predicts a possible pose in the HER2 binding region. |
| The docking score is the binding affinity. | The docking score is a scoring-function output in kcal/mol. |
| The toxicity model proves the molecule is safe. | The model predicts selected toxicity-related endpoints. |
| Our generator is a neural network. | The current analogue generator uses RDKit reaction SMARTS and ExtraTrees scoring. |
| ChemBERTa predicts HER2 activity. | ChemBERTa provides molecular tokenisation, embeddings, and masked-token prediction. |
| Reaction NLP is Step 6. | Reaction NLP is a separate supporting workspace. |
| Retrosynthesis is part of the five-step UI. | Retrosynthesis is retained as an optional backend capability. |
| Z3 proves a molecule is suitable for patients. | Z3 checks explicitly encoded computational constraints. |
| The whole system is experimentally validated. | The platform is computational; laboratory validation remains future work. |
| All ADMET results are laboratory results. | ADMET results are model-based predictions. |
| An outside-domain score is reliable. | Outside-domain predictions need additional caution. |
---

# Final closing statement
Our project provides an integrated computational environment for early-stage HER2-targeted small-molecule research. It combines a curated HER2 potency model, multiple molecular-property prediction models, RDKit-based chemical processing, deterministic analogue generation, AutoDock Vina docking, interactive three-dimensional visualization, and a separate Reaction NLP workspace. Optional backend capabilities include ChemBERTa molecular language modelling, ReactionT5v2 retrosynthesis, and Z3-based constraint checking. The application helps researchers organise and compare computational evidence, while making clear that predictions are not substitutes for laboratory experiments or clinical validation.
**Thank you.**

## Part I – Additional technical points for follow-up questions

**EXTRA 001:** The HER2 training records are aggregated on the pChEMBL scale so repeated measurements do not create several labels for the same compound without a defined aggregation process.

**EXTRA 002:** The scaffold split is designed to test generalisation to different molecular frameworks, which is more demanding than randomly distributing very similar structures.

**EXTRA 003:** The training, validation, and test sets have separate roles: fitting model parameters, selecting the model, and estimating final held-out performance.

**EXTRA 004:** The final test set should not be used repeatedly to select model settings because doing so would weaken its role as an independent evaluation set.

**EXTRA 005:** The 23 RDKit descriptors complement Morgan fingerprints by providing explicit physicochemical information alongside structural bit patterns.

**EXTRA 006:** Applicability Domain is useful because a model can output a number even when the submitted molecule is unlike the training examples.

**EXTRA 007:** A domain warning does not mean the compound is inactive; it means the model has less direct training support for that structure.

**EXTRA 008:** Model confidence and applicability are different concepts, so the domain indicator should be discussed separately from the predicted potency.

**EXTRA 009:** The MoleculeNet models address individual benchmark endpoints, and an endpoint-specific prediction must not be confused with a complete human ADMET profile.

**EXTRA 010:** GNN models use molecular graph information, where atoms are represented as nodes and bonds are represented as edges.

**EXTRA 011:** Classical models use precomputed descriptors and fingerprints, which can be efficient and easier to inspect in a CPU-based deployment.

**EXTRA 012:** The inference router chooses the endpoint model based on validation performance rather than forcing one model family to handle every endpoint.

**EXTRA 013:** Youden's J statistic is used in the configured validation-based threshold calibration for classification endpoints.

**EXTRA 014:** The ESOL endpoint is a solubility regression task, so it uses regression evaluation rather than a binary classification threshold.

**EXTRA 015:** Chemical validity, predicted potency, drug-likeness, toxicity alerts, and docking are separate evidence types; one favourable result cannot replace the others.

**EXTRA 016:** A generated analogue is a computational proposal and should be reviewed for chemical plausibility before experimental consideration.

**EXTRA 017:** Reaction SMARTS rules determine which structural changes are allowed by the current analogue-generation implementation.

**EXTRA 018:** The ExtraTrees score is applied after analogue generation to rank candidates according to the trained HER2 model.

**EXTRA 019:** The candidate-analysis stage is separate from the initial analysis because it evaluates the generated structures selected by the user.

**EXTRA 020:** Free-ligand conformer generation estimates a low-energy molecular geometry; docking searches for a pose in the prepared protein environment.

**EXTRA 021:** AutoDock Vina uses a scoring function and search procedure; its numerical score should be interpreted only within the protocol used.

**EXTRA 022:** Protein preparation affects docking results, so receptor chain, protonation, ligand preparation, and grid configuration should be kept consistent when comparing compounds.

**EXTRA 023:** The pose viewer displays the stored docking pose; it does not independently rerun docking inside the browser.

**EXTRA 024:** The interaction analysis is coordinate-based and intended to make the predicted pose easier to inspect.

**EXTRA 025:** The final report is useful because it places positive signals and warning signals together instead of showing only the best score.

**EXTRA 026:** A warning should prompt review, not automatically be interpreted as a final experimental rejection unless the project has explicitly defined it as a hard exclusion.

**EXTRA 027:** Reaction NLP extracts details from supplied reaction text; it does not independently verify that a reported procedure was experimentally successful.

**EXTRA 028:** Chemical name resolution can be ambiguous, so PubChem matches should be checked against context and available structural information.

**EXTRA 029:** ChemBERTa's masked-token prediction is a language-modelling task; the predicted token is not automatically a chemically synthesizable replacement.

**EXTRA 030:** ChemBERTa embeddings can be used as molecular representations in future experiments, but a downstream task needs its own training and validation.

**EXTRA 031:** ReactionT5v2 predicts possible retrosynthetic precursors, but predicted routes still require chemist review and route feasibility assessment.

**EXTRA 032:** Z3 returns a result relative to the encoded constraints; it cannot reason about unencoded biological or experimental facts.

**EXTRA 033:** Keeping advanced services optional helps prevent slower model operations from blocking the five-step primary user workflow.

**EXTRA 034:** Background jobs and status polling are useful for batch processing and docking because these tasks may take longer than a normal web request.

**EXTRA 035:** Docker improves deployment consistency by packaging system dependencies and Python packages in a controlled environment.

**EXTRA 036:** The most defensible project conclusion is that the platform organises computational evidence and helps prioritise candidates for further scientific investigation.
