# Electrical Transmission Line Audit: Engineering & ESG Viability Model

This repository contains the computational model developed for the undergraduate capstone project (TCC). The Jupyter Notebook (`TCC.ipynb`) provides a comprehensive analysis of 200 km electrical transmission lines, contrasting the Nominal Pi and Exact Pi models to quantify technical deviations, financial exposure, and environmental impacts.

## Core Objectives

* **Electrodynamic Modeling:** Calculates distributed line parameters, propagation constant ($\gamma$), Surge Impedance Loading (SIL), and signal velocity.
* **Algorithmic Deviation Analysis:** Evaluates the annual energy dissipation between the Exact and Nominal Pi models through backward sweep mathematical logic, quantifying the calculation error.
* **ESG & Regulatory Diagnostics:** Translates transmission thermal losses into Scope 2 carbon liabilities according to the GHG Protocol and GRI 305 standards.
* **Financial Sensitivity (OPEX):** Evaluates the financial exposure tied to energy deficit pricing (PLD Base) and short-term market (CCEE) compensation scenarios.

## Outputs & Visualizations

The script automatically generates technical reports and dispatch panels, including:

* Voltage profile curves ($V_{LL}$) under peak load conditions.
* Voltage modeling bias between analytical methods ($\Delta V$).
* Current profile curves across the line extension.
* Spatial technical validation for Ferranti Effect and Short-Circuit events.

## Technology Stack

* **Language:** Python 3.12
* **Environment:** Jupyter Notebook
* **Scientific Libraries:** 
  * `Pandas`: Data structuring and ONS/CCEE dataset normalization.
  * `NumPy`: Complex vector mathematics and exact hyperbolic matrices.
  * `Matplotlib`: Data visualization and technical panel generation.
