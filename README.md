PWR Transient Depletion and Waste Analysis
This repository contains an exploratory OpenMC workflow for modeling fuel depletion in a pressurized-water-reactor (PWR) assembly during a simplified power transient, then examining changes in selected nuclides associated with reactor operation and radioactive waste.
Repository contents
- transient_and_waste.ipynb — Builds OpenMC's example PWR assembly, assigns a fuel volume for a 1 cm axial slice, and runs a depletion calculation with a staged power history. The notebook then reads the depletion results and examines multiplication factor (k_eff) and selected nuclide inventories.
- transient_waste_output.ipynb — Post-processes an existing depletion_results.h5 file. It reports k_eff with its uncertainty, compares initial and final inventories for selected nuclides, and plots Xe-135 and Cs-135 concentrations.
- chain_casl_pwr.xml — OpenMC depletion-chain data containing 228 nuclides, their decay data, and neutron-reaction pathways.
- sim.ipynb — A separate introductory Monte Carlo example that estimates π by randomly sampling points in a square and counting how many fall inside an inscribed circle. It is not part of the reactor depletion workflow.
Transient model
The depletion notebook uses openmc.examples.pwr_assembly() and applies a five-stage power schedule to a 1 cm fuel slice:
Stage	Duration	Thermal power
Normal operation	30 days	47.8 kW
Power reduction	12 hours	23.9 kW
Reduced-power hold	24 hours	23.9 kW
Power recovery	12 hours	47.8 kW
Normal operation	30 days	47.8 kW


The fuel volume is calculated using 264 fuel pins with a fuel radius of 0.39218 cm and a 1 cm slice height. The model uses 5,000 particles per batch, 50 batches, and 10 inactive batches. Depletion is performed with OpenMC's CoupledOperator and PredictorIntegrator.
Requirements
- Python 3
- OpenMC, including its depletion functionality
- The nuclear data library required by the OpenMC PWR assembly example
- h5py and matplotlib for the analysis and plotting cells
- Jupyter Notebook or JupyterLab to run the notebooks
OpenMC must be installed and configured with access to suitable neutron-transport nuclear data. The XML file in this repository is the depletion chain, not the neutron cross-section library.
Running the workflow
1. Install and configure OpenMC and its nuclear data library.
2. Keep chain_casl_pwr.xml in the working directory, or update the chain_file path in transient_and_waste.ipynb.
3. Open and run transient_and_waste.ipynb. The depletion calculation writes depletion_results.h5.
4. Run transient_waste_output.ipynb from the directory containing that HDF5 results file to generate the summary and plots.
sim.ipynb can be run independently; it only requires NumPy and Matplotlib.
Scope and limitations
This is an exploratory, simplified model rather than a validated plant simulation. The imposed power history is an illustrative load-change scenario. Results depend on the model, nuclear data, depletion-chain data, and Monte Carlo settings; they should not be interpreted as a direct estimate of total low-level waste volume or as a demonstration that shortening a transient reduces waste. The notebooks also contain separate analysis/output cells, so rerun the post-processing notebook against the HDF5 file produced by the run you intend to analyze.
