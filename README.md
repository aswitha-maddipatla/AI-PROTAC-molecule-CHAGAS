# AI-PROTAC-molecule-CHAGAS
Generative AI pipeline using an RDKit Elitist Grid Search to design novel heterobifunctional PROTAC linkers (-CCCC=CCCC-) for Chagas disease (Cruzain PDB: 1F29), validated via ADMET, 3D Molecular Docking (-10.78 kcal/mol), and Molecular Dynamics (1.598 Å RMSD).
# In Silico Design of Targeted Protein Degraders (PROTACs) for Chagas Disease

## Overview
An automated computational drug discovery pipeline combining **Generative AI (RDKit Elitist Grid Search)** and **Triple-Layer Biophysical Validation** to engineer a heterobifunctional PROTAC targeting *Trypanosoma cruzi* **Cruzain (PDB: 1F29)**.

## Key Scientific Findings
* **Active-Site Target Gap:** `14.20 Å` (bridging K777 warhead and Thalidomide Cereblon handle)
* **AI-Engineered Linker:** `-CCCC=CCCC-` (mono-unsaturated alkene spine)
* **Molecular Weight:** `776.91 g/mol` (safely below the 950 g/mol bRo5 threshold)
* **ADMET Profile:** `168.05 Å² TPSA` | `5.66 LogP` (optimized for clinical IV infusion)
* **3D Molecular Docking (AutoDock Vina):** `-10.78 kcal/mol` Gibbs Free Energy (ΔG) with `0.00` steric clashes
* **Molecular Dynamics (100 Frames @ 310.15 K):** `1.598 Å` steady-state RMSD plateau

## Repository Contents
* `PROTAC_Discovery_Pipeline.ipynb` — Complete Python/RDKit workflow for linker search, ADMET profiling, docking, and MD trajectory analysis.
* `full_protac.pdb` — 3D atomic coordinates of the 100-atom lead PROTAC candidate.
