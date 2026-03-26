# Delft3D tool assistant 

## **HydroFlow-Automated-Delft3D** 🌊
> **An AI-Driven Agent Framework for Automated Coastal Modeling**

This repository provides a modular "Skills-based" workflow to automate the end-to-end process of **Delft3D** numerical modeling. By treating data extraction, file conversion, and analysis as individual "Skills," an AI agent can orchestrate complex hydrodynamic simulations with minimal manual intervention.

### **🚀 Project Goals**
The main objective is to bridge the gap between global oceanic/atmospheric datasets and local-scale Delft3D simulations. The system is designed to handle:

* **Skill: Data Fetching** – Automated retrieval from global models like **HYCOM** and **Copernicus Marine**.
* **Skill: Data standardization** - Transforming of raw data into standard structure for analysis at ease 
* **Skill: Input Synthesis** – Transforming raw data into Delft3D-native formats (e.g., `.bct`, `.bcc`, `.dis`, `.wnd`).
* **Skill: Evaluation** – Statistical analysis for model calibration and validation (RMSE, Bias, Skill Score).
* **Skill: Conversion** – General utility scripts for handling binary/ASCII file transformations.
