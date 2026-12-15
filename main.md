# HER2 AI Drug Discovery – Easy English Presentation Guide

**Project title:** AI-Based Framework for HER2-Targeted Small-Molecule Drug Discovery and Validation  
**Presentation time:** About 10 minutes  
**Writing style:** Simple spoken English  
**Main workflow:** Five steps, followed by the Final HER2 Molecular Analysis Report  
**Separate tool:** Reaction NLP

---

## How to use this guide

- Read the sentences under **SAY** during your presentation.
- Follow the actions under **SHOW** while using the website.
- Use the **Easy meanings** section to understand technical words.
- Use the **Viva questions** section to prepare for questions.
- Do not try to memorise every technical detail.
- Speak slowly and pause after each main point.
- Use a completed example molecule during the live demo.
- Do not start a long docking job for the first time in front of the panel.
- Keep the five-step workflow as it is.
- Explain Reaction NLP as a separate tool.
- Explain ReactionT5v2, Z3, and ChemBERTa as supporting backend tools, not as extra steps in the main workflow.

# PART A – Simple 10-minute presentation

## 0:00–0:40 – Introduction

**SAY:**

Good morning everyone.

Today I am presenting our project, **AI-Based Framework for HER2-Targeted Small-Molecule Drug Discovery and Validation**.

In simple words, this is a website that helps researchers study small chemical molecules for HER2-related cancer research.

A user can enter a molecule.

Our system checks the molecule, predicts its possible HER2 activity, checks its properties, creates changed versions, and studies how they may fit into the HER2 protein.

The main workflow has five steps.

After that, the system shows a final report.

We also have a separate tool called Reaction NLP.

**SHOW:**

Open the home page, show the project name, and open the workspace.

## 0:40–1:25 – What is HER2?

**SAY:**

First, what is HER2?

HER2 is a protein found on the surface of some cells.

It helps cells receive messages about growth.

In some breast cancers, the body makes too much HER2.

This can send too many growth messages and help cancer cells grow faster.

This is called HER2-positive breast cancer.

That is why researchers study HER2.

Some existing medicines, such as Lapatinib, Neratinib, and Tucatinib, are designed to act on HER2.

Our project studies small molecules that may interact with this protein.

For docking, we use the HER2 structure 3RCD, Chain A.

Our results are computer predictions. They do not prove that a molecule can treat cancer.

Laboratory testing is still needed.

**SHOW:**

Briefly show the About page if time permits, then return to the workspace.

## 1:25–2:20 – Data used in the project

**SAY:**

We used information from public scientific databases.

Our main HER2 data came from a database called ChEMBL.

After cleaning the data, we had 2,344 unique molecules.

We divided them into three groups.

1,875 molecules were used to train the model.

235 were used to compare and select the models.

234 were kept for the final test.

We kept molecules with different main structures in different groups. This helps us test the model more fairly.

For other molecule checks, we used five MoleculeNet datasets: BBBP, BACE, ClinTox, Tox21, and ESOL.

Together, they cover 17 different prediction tasks.

We also use the HER2 protein structure 3RCD for docking.

Each dataset has its own purpose.

**SHOW:**

Show the dataset summary or training summary. Do not open large data files.

## 2:20–3:40 – Our 41 AI model components

**SAY:**

Our project has 41 machine-learning and deep-learning model components.

Thirty-eight were trained in this project.

Three were already trained models that we added to our system.

First, we trained four models to predict possible HER2 activity.

They are ExtraTrees, Random Forest, XGBoost, and Support Vector Regression.

We compared them and selected ExtraTrees because it gave the best result on our validation data.

The model studies 2,071 pieces of information about each molecule.

These include a pattern that represents the molecule and 23 values about its properties.

On the final test set, ExtraTrees got an MAE of 0.5279 and an R-squared value of 0.6386.

These numbers show how it performed on the test data. They do not guarantee the result for every new molecule.

We also trained 17 standard machine-learning models and 17 graph-based deep-learning models for the MoleculeNet tasks.

A graph-based model reads the molecule as connected atoms and bonds.

Our three added models are ChEMU BioBERT, ReactionT5v2, and ChemBERTa.

ChEMU BioBERT helps our Reaction NLP tool read chemistry text.

ReactionT5v2 is an optional tool that suggests possible starting chemicals for a target molecule.

ChemBERTa reads the text code of a molecule and creates a number-based description of it.

We also use RDKit, AutoDock Vina, and Z3. These are software tools, not part of the 41 model count.

**SHOW:**

Show the model summary if available. Explain the groups; do not open every model file.

## 3:40–4:05 – Website pages

**SAY:**

The home page introduces the project.

The About page explains the project.

The Use Cases page shows how researchers may use it.

Users can register, log in, and open their own workspace.

The Profile page shows account details.

The workspace also keeps earlier runs, so users can return to their saved work.

**SHOW:**

Show the workspace and one saved run.

## 4:05–4:40 – Step 1: Molecule Input

**SAY:**

The first step is Molecule Input.

The user can enter a molecule using a text code called SMILES.

SMILES is a way to write a chemical structure using letters and symbols.

The user can also upload a CSV file with up to 500 rows.

RDKit checks whether the structure can be read correctly.

The system then creates a standard version of the molecule and a unique ID called an InChIKey.

This ID helps us track the same molecule through the workflow.

**SHOW:**

Show the SMILES field and the CSV upload option.

## 4:40–6:05 – Step 2: Initial Molecular Analysis

**SAY:**

The second step is Initial Molecular Analysis.

Our ExtraTrees model estimates the possible activity of the molecule against HER2.

The result is shown as pChEMBL and predicted IC50.

These are model results, not laboratory measurements.

Next, we check the Applicability Domain.

This tells us how similar the new molecule is to the molecules used to train the model.

If it is similar, the model has examples like it in its training data.

If it is very different, the system gives a warning.

We also check the molecule's basic properties.

Molecular weight tells us how heavy it is.

LogP gives an idea of how it behaves in oily and watery surroundings.

QED gives a general drug-like score.

SA Score estimates how difficult it may be to make.

PAINS checks for certain patterns that may affect test results.

We also run ADMET checks.

ADMET means Absorption, Distribution, Metabolism, Excretion, and Toxicity.

In simple words, these checks estimate how a substance may enter the body, move through it, change, leave the body, and cause harmful effects.

Our system checks 17 MoleculeNet tasks.

Finally, RDKit creates a 3D view of the molecule. The user can rotate and inspect it.

**SHOW:**

Show the HER2 result, similarity warning, properties, ADMET table, and 3D molecule.

## 6:05–6:50 – Step 3: Molecular Analogue Generation

**SAY:**

The third step is Molecular Analogue Generation.

An analogue is a changed version of the original molecule.

For example, we can replace one part or add a small chemical group.

We use predefined RDKit rules to make these changes.

The system checks the new molecules and removes duplicates.

ExtraTrees then gives each molecule a predicted HER2 score.

By default, the website shows three analogues.

The user can compare them with the original molecule.

This step uses fixed chemical rules. It is not a neural network that creates molecules by itself.

**SHOW:**

Show the three analogues and their predicted scores.

## 6:50–7:30 – Step 4: Generated Candidate Analysis

**SAY:**

The fourth step is Generated Candidate Analysis.

The user selects the analogues that need more checking.

The system checks their drug-like score, how difficult they may be to make, and possible PAINS alerts.

It also runs the property and toxicity predictions.

A 3D view is created for each selected molecule.

The user can compare the results and choose which ones should go to docking.

**SHOW:**

Show the candidate selection controls and the results for the selected analogues.

## 7:30–8:50 – Step 5: HER2 Molecular Docking

**SAY:**

The fifth step is HER2 Molecular Docking.

Docking is a computer test that estimates how a small molecule may fit inside a protein.

We use the HER2 protein structure 3RCD, Chain A.

We use AutoDock Vina to run this test.

The user can choose Full Docking or Rapid Screening.

Full Docking uses more search effort and takes longer.

Rapid Screening uses less search effort and gives a quicker first result.

The system gives a score and a possible position for the molecule inside the protein.

A more negative score is usually more favourable when we compare results using the same settings.

But this score is not a laboratory measurement.

After docking, the website shows the protein and molecule together in a 3D viewer.

The user can rotate the view and zoom in.

The system also shows nearby parts of the protein and possible contacts.

These contacts are computer estimates. They are not confirmed by a laboratory test.

**SHOW:**

Show a completed docking result, its score, and the 3D viewer. Rotate and zoom the view.

## 8:50–9:35 – Final Report and Reaction NLP

**SAY:**

After Step 5, we show the Final HER2 Molecular Analysis Report.

It brings the main results together.

It shows the HER2 prediction, similarity check, molecule properties, ADMET results, warnings, and docking score when available.

The user can download the report as a CSV file.

We also built a separate tool called Reaction NLP.

A user can paste reaction text or upload a TXT, PDF, or DOCX file.

ChEMU BioBERT helps find starting chemicals, other chemicals used in the reaction, solvents, and products.

It can also find temperature, time, and yield when those details are written in the text.

Other text rules help find amounts and quantities.

PubChem helps check chemical names.

If a detail is missing, the system shows NOT_FOUND instead of guessing.

Reaction NLP is a separate tool. It is not Step 6 of the main workflow.

**SHOW:**

Show the final report and CSV option. If time permits, show a saved Reaction NLP result.

## 9:35–10:00 – Supporting tools and conclusion

**SAY:**

We have also added ChemBERTa as an optional tool. It reads molecule text and creates a number-based description.

ReactionT5v2 and Z3 are also kept as supporting backend tools. They are not extra steps on the main screen.

Our project helps researchers study and compare molecules at an early stage.

All results are computer predictions. Laboratory tests are needed before making claims about safety or treatment.

To conclude, our project brings molecule checking, HER2 prediction, property checking, analogue creation, docking, 3D viewing, and reaction text extraction into one research platform.

Thank you.

**SHOW:**

Finish on the Final HER2 Molecular Analysis Report.

---

# PART B – Easy explanation of every important page

## 1. Home page

- The home page is the first page of the website.
- It introduces the project.
- It tells visitors what the system is for.
- It gives links to the other pages.
- It is mainly for introducing the application.
- The actual molecule analysis happens in the workspace.

## 2. About page

- This page explains why we selected HER2.
- It gives a simple introduction to the project.
- It explains what the application can do.
- It also explains that the results are computer predictions.
- It does not claim that the application can treat cancer.

## 3. Use Cases page

- This page explains who may use the application.
- Researchers can use it to study molecules.
- Students can use it to learn about computer-based drug research.
- Researchers can compare related molecules.
- They can review predicted properties.
- They can inspect possible protein binding positions.
- They can extract reaction details from research documents.

## 4. Contact page

- This page allows a visitor to send a message.
- The form checks the information entered by the user.
- The application stores the submitted message using its contact form process.
- Explain only the controls that are visible in the current running version.

## 5. Register page

- A new user can create an account.
- The user enters the details requested by the form.
- The application stores the account information.
- The password is protected using password hashing.

## 6. Login page

- A registered user can sign in.
- The system checks the login details.
- After a successful login, the user can open the workspace.
- Each user can access their own saved work according to the application's access checks.

## 7. Profile page

- The profile page shows the user's account information.
- The user can update the supported details.
- The user can change the password using the available form.
- The page may also show the user's run count.

## 8. Drug Discovery Workspace

- This is the main working area of the application.
- It contains the five main steps.
- It shows the user's workflow activity.
- It provides access to earlier runs.
- A user can return to a saved run rather than starting again.

## 9. Workflow history

- This area shows earlier workflow runs.
- A user can select a previous run.
- The application can reopen the saved results when available.
- This is useful for comparing earlier work.
- It also helps during a live demonstration.

## 10. Step 1 – Molecule Input

- The user enters a molecule using SMILES.
- The user may upload a CSV file instead.
- RDKit checks the input structure.
- The system creates a standard form of the molecule.
- The system creates an InChIKey for tracking.
- A valid input only means the structure can be read.
- It does not mean the molecule is active against HER2.

## 11. Step 2 – Initial Molecular Analysis

- The ExtraTrees model predicts possible HER2 activity.
- The application shows pChEMBL and predicted IC50.
- The Applicability Domain check compares the input with the training molecules.
- The application calculates molecule properties.
- It calculates QED and synthetic accessibility.
- It checks PAINS patterns.
- It runs the 17 MoleculeNet property and toxicity tasks.
- It creates a free-molecule 3D view.
- The results help the user understand the molecule before making analogues.

## 12. Step 3 – Molecular Analogue Generation

- The user selects the original molecule.
- The system applies predefined chemical change rules.
- It creates related molecules.
- It checks whether the new structures are valid.
- It removes duplicate structures.
- ExtraTrees scores the remaining molecules.
- The default screen shows three analogues.
- This is rule-based generation, not a neural molecule generator.

## 13. Step 4 – Generated Candidate Analysis

- The user chooses which analogues to inspect.
- The system repeats the property checks for those analogues.
- It predicts the selected ADMET results.
- It calculates QED and synthetic accessibility.
- It checks PAINS patterns.
- It creates 3D views.
- The user chooses which candidates should go to docking.

## 14. Step 5 – HER2 Molecular Docking

- The system uses HER2 structure 3RCD, Chain A.
- AutoDock Vina searches for possible molecule positions in the protein.
- The result contains a predicted position and a score.
- Full Docking uses exhaustiveness 8.
- Rapid Screening uses exhaustiveness 2.
- Rapid Screening is a faster first check.
- Full and Rapid results should not be treated as the same test.
- The 3D viewer shows the protein and molecule together.
- The user can rotate and zoom the view.
- The system estimates nearby contacts from the predicted position.

## 15. Final HER2 Molecular Analysis Report

- The report appears below Step 5.
- It brings together the main results.
- It shows the original molecule and selected analogues.
- It shows HER2 predictions.
- It shows similarity warnings.
- It shows molecule quality results.
- It shows ADMET results.
- It shows docking results when docking has been completed.
- It shows warnings that need attention.
- The user can download the report as CSV.

## 16. Reaction NLP page

- Reaction NLP is a separate research tool.
- The user can paste reaction text.
- The user can upload TXT, PDF, or DOCX files.
- ChEMU BioBERT finds chemical names and reaction details.
- Text rules help find amounts and quantities.
- PubChem helps check chemical identities.
- Missing details are shown as NOT_FOUND.
- It does not invent values that are missing from the source.
- It is separate from the five-step drug discovery workflow.

---

# PART C – Important technical words in very simple English

| Technical word | Easy meaning |
|---|---|
| HER2 | A protein that can send cell-growth messages. |
| ERBB2 | The name of the gene that makes the HER2 protein. |
| HER2-positive | A cancer type where there is too much HER2. |
| Small molecule | A small chemical substance made of atoms. |
| Drug discovery | Research to find or improve possible medicines. |
| SMILES | A text code that describes a molecule. |
| ChEMBL | A public database of chemical and drug research information. |
| MoleculeNet | A collection of datasets used to test molecule prediction models. |
| RDKit | Software that reads and checks chemical structures. |
| InChIKey | A short ID used to identify a chemical structure. |
| pChEMBL | A number used to describe how strongly a substance may act on a target. |
| IC50 | A lab measure of how much substance is needed to reduce a measured activity by half. |
| Applicability Domain | A check showing how similar a new molecule is to the model's training examples. |
| Fingerprint | A list of numbers that represents parts of a molecule. |
| Descriptor | A number that describes one property of a molecule. |
| ExtraTrees | A machine-learning method that combines many decision trees. |
| Random Forest | A method that combines the results of many decision trees. |
| XGBoost | A machine-learning method that builds decision trees in sequence. |
| SVR | A method used to predict a number from input features. |
| GNN | A deep-learning model that reads atoms and bonds as a connected graph. |
| ADMET | Checks about how a substance may enter, move through, change inside, leave, and affect the body. |
| BBBP | A dataset about whether molecules may cross the blood-brain barrier. |
| BACE | A dataset about activity against the BACE-1 protein. |
| ClinTox | A dataset with drug approval and clinical toxicity information. |
| Tox21 | A set of tests about possible toxic effects. |
| ESOL | A dataset used to estimate how well a molecule dissolves in water. |
| QED | A score that gives a general idea of drug-like properties. |
| SA Score | A score that estimates how difficult a molecule may be to make. |
| PAINS | A check for chemical patterns that may cause misleading test results. |
| Analogue | A molecule made by changing part of another molecule. |
| Reaction SMARTS | A set of written rules that describes a chemical change. |
| Conformer | One possible 3D shape of a molecule. |
| Docking | A computer test that estimates how a molecule may fit into a protein. |
| AutoDock Vina | The software used in this project to run docking. |
| Meeko | A tool that helps prepare molecules for docking. |
| Docking score | A computer score for a predicted molecule position. |
| 3Dmol.js | The web tool used to display the protein and molecule in 3D. |
| Hydrogen bond | A type of attraction that can form between suitable parts of molecules. |
| Hydrophobic contact | A close contact between parts that tend to avoid water. |
| BioBERT | A language model trained for biological and chemical text. |
| ChEMU BioBERT | The model used to find chemical reaction details in Reaction NLP. |
| ChemBERTa | A model that reads molecule text and creates number-based representations. |
| Embedding | A list of numbers that represents information about an input. |
| Masked-token prediction | Guessing a missing part of a text sequence. |
| ReactionT5v2 | A model used to suggest possible starting chemicals for a target molecule. |
| Retrosynthesis | Working backwards from a target molecule to possible starting chemicals. |
| Z3 | Software that checks whether written rules can be satisfied together. |
| SAT | The supplied rules can all be satisfied. |
| UNSAT | The supplied rules conflict with each other. |
| UNKNOWN | The solver could not decide the result. |
| PDB 3RCD | The code for the HER2 protein structure used in our docking work. |
| Chain A | One selected part of the protein structure. |
| USPTO-50K | A public dataset of chemical reactions. |
| CPU | The main processor in a computer. |
| Docker | Software that runs the application in a prepared environment. |
| Flask | The Python framework used to build the web application. |
| SQLite | The database used to store application information. |
| CSV | A table-like file that can be opened in spreadsheet software. |

---

# PART D – Simple answers for common viva questions

## 1. What is the main aim of your project?

Our aim is to build a platform that helps researchers study small molecules for HER2-related cancer research.

The system predicts properties, creates related molecules, and studies possible binding with the HER2 protein.

## 2. Why did you choose HER2?

HER2 is an important target in some types of breast cancer.

Some cancer cells have too much HER2.

That makes it useful for a small-molecule research case study.

## 3. What is HER2?

HER2 is a protein that helps control cell-growth messages.

Too much HER2 can contribute to the growth of some cancer cells.

## 4. What does your application do?

It checks a molecule, predicts its possible HER2 activity, studies its properties, creates related molecules, and runs docking against the HER2 protein.

## 5. How many models are in your project?

The current project inventory contains 41 ML and DL model components.

Thirty-eight were trained in the project.

Three are pretrained models: ChEMU BioBERT, ReactionT5v2, and ChemBERTa.

## 6. What are the four HER2 models?

They are ExtraTrees, Random Forest, XGBoost, and Support Vector Regression.

We selected ExtraTrees as the main model after comparing their validation results.

## 7. Why did you choose ExtraTrees?

Among the four tested models, ExtraTrees gave the best validation result for our HER2 prediction task.

## 8. What is ChEMBL?

ChEMBL is a public database that contains information about chemicals and their measured activity in research.

We used its HER2-related data to train our HER2 models.

## 9. How many HER2 molecules did you use?

After cleaning and standardisation, we used 2,344 unique molecules.

## 10. Why did you split the data?

We used separate groups to train the model, choose the model, and test it.

This helps us check how the model performs on data it did not use for training.

## 11. What is SMILES?

SMILES is a text code used to write the structure of a chemical molecule.

## 12. What is RDKit?

RDKit is a software tool that reads and checks molecule structures.

We use it for input checking, molecule properties, 3D structures, and analogue generation.

## 13. What is ADMET?

ADMET means Absorption, Distribution, Metabolism, Excretion, and Toxicity.

It gives computer predictions about how a substance may behave in the body.

## 14. Does your ADMET result prove that a drug is safe?

No.

It is only a model prediction.

Laboratory and other safety tests are needed.

## 15. What is Applicability Domain?

It checks whether a new molecule is similar to the molecules used to train the HER2 model.

If the new molecule is very different, the system gives a warning.

## 16. What is an analogue?

An analogue is a changed version of an existing molecule.

We create analogues by applying predefined chemical rules.

## 17. Does your project use a neural molecule generator?

No.

Our current main workflow uses RDKit chemical rules to create analogues and ExtraTrees to score them.

## 18. Why do you use AutoDock Vina?

We use AutoDock Vina to estimate how a molecule may fit into the HER2 protein binding area.

It works with the CPU-based setup used for our application.

## 19. What is the difference between Rapid and Full Docking?

Rapid Screening uses less search effort and is faster.

Full Docking uses more search effort and takes longer.

Rapid results are for an early check and should not be treated as the same as Full Docking results.

## 20. Does a good docking score prove that a molecule will work?

No.

It only gives a computer estimate of a possible fit.

Testing in a laboratory is still needed.

## 21. What does the 3D viewer show?

It shows the HER2 protein and the docked molecule together.

The user can rotate the view, zoom in, and inspect possible contacts.

## 22. What is Reaction NLP?

Reaction NLP reads chemical reaction text and finds details such as starting chemicals, reagents, solvents, products, temperature, time, and yield.

## 23. What is ChEMU BioBERT used for?

It helps find chemical names and reaction details in text and documents.

## 24. What is ChemBERTa used for?

ChemBERTa reads the text code of a molecule.

Our optional service creates molecule embeddings and predicts missing text tokens.

It is not the model used for HER2 activity prediction.

## 25. What is ReactionT5v2 used for?

It is an optional backend model that suggests possible starting chemicals for a target molecule.

This is called retrosynthesis.

## 26. What is Z3 used for?

Z3 checks whether a set of written rules can be satisfied together.

It does not prove that a molecule is safe or effective.

## 27. Are ReactionT5v2 and Z3 part of the five main steps?

No.

They are supporting backend capabilities and are not shown as steps in the main five-step workspace.

## 28. Why is Reaction NLP separate?

It has a different purpose.

The main workflow studies molecules against HER2.

Reaction NLP reads reaction descriptions and extracts their details.

## 29. What does your final report contain?

It brings together the HER2 prediction, similarity check, molecule properties, ADMET results, warnings, and docking results when available.

## 30. What is the main limitation of your project?

The results are computer predictions.

The project does not include laboratory synthesis or biological testing.

## 31. Can your application find a cure for breast cancer?

No.

It is a research-support tool for studying and comparing molecules.

It cannot claim that a molecule can cure cancer.

## 32. Why did you use Docker?

Docker runs the application with its required software in a prepared environment.

It makes the setup easier to repeat on another computer.

## 33. Which database do you use?

We use SQLite to store application information such as user and workflow records.

## 34. Which backend framework do you use?

We use Python and Flask for the backend web application.

## 35. Which technology displays the 3D protein view?

We use 3Dmol.js to show the protein and molecule in the browser.

## 36. Why do you need a final report?

The report puts the main results in one place.

It helps researchers compare molecules without checking every section separately.

## 37. Can the user analyse many molecules?

Yes.

The input page supports a CSV file with up to 500 rows.

Larger jobs can use background processing and progress updates according to the configured workflow.

## 38. What is the difference between Reaction NLP and retrosynthesis?

Reaction NLP reads a reaction description and extracts information from it.

Retrosynthesis starts with a target molecule and suggests possible starting chemicals.

## 39. What is special about your platform?

It brings molecule checking, HER2 prediction, property prediction, analogue generation, docking, 3D viewing, and reaction-text extraction into one web application.

## 40. What work can be done in the future?

Future work can include more molecule-generation methods, other docking methods, automatic linking between reaction evidence and synthesis routes, and support for more protein targets.

---

# PART E – Easy pronunciation practice

| Word | Say it like this |
|---|---|
| HER2 | Her Two |
| ERBB2 | E-R-B-B Two |
| ChEMBL | Kem-B-L |
| SMILES | Smiles |
| RDKit | R-D-Kit |
| ExtraTrees | Extra Trees |
| XGBoost | Ex-Gee-Boost |
| ADMET | Add-Met |
| MoleculeNet | Molecule Net |
| Applicability Domain | Ap-pli-ca-bil-i-ty Do-main |
| QED | Q-E-D |
| PAINS | Pains |
| AutoDock Vina | Auto Dock Vee-na |
| Meeko | Mee-ko |
| ChemBERTa | Kem-Bert-a |
| BioBERT | Bio-Bert |
| ReactionT5v2 | Reaction Tee-Five Version Two |
| Retrosynthesis | Retro-synthesis |
| InChIKey | In-Chee-Key |
| Tanimoto | Tan-i-mo-to |

---

# PART F – Last-minute presentation checklist

- Open the website before the evaluators arrive.
- Log in before starting the presentation.
- Keep one completed workflow ready.
- Keep the original molecule and its analogues ready.
- Confirm the docking result is already available.
- Check that the 3D viewer opens correctly.
- Keep the final report ready.
- Keep a Reaction NLP example ready in another browser tab.
- Do not run a new long docking job unless asked.
- Do not read the long model list unless asked.
- Explain a technical word immediately using its easy meaning.
- Speak one sentence at a time.
- Pause after showing each result.
- If you forget a word, explain the idea in your own simple words.
- Do not claim that a prediction is a laboratory result.
- Do not claim that the project has proved a cancer treatment.
- Finish by explaining that laboratory testing is still needed.

## The five steps to remember

1. **Input:** Enter the molecule.
2. **Initial Analysis:** Check its HER2 prediction and properties.
3. **Generate Analogues:** Make changed versions of the molecule.
4. **Candidate Analysis:** Check the selected changed molecules.
5. **Docking:** Estimate how the molecules may fit into HER2.

After Step 5, show the Final HER2 Molecular Analysis Report.

Reaction NLP is a separate tool.

**Remember:** You do not need to sound like a textbook. Explain what the system does in clear, simple English.
