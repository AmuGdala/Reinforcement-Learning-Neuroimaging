# fMRI Analysis of Reinforcement Learning Using Neurosynth

**Author:** Amruta Gaikwad  
**Course:** Programming for Psychologists 2026  
**Course code:** M_PROPSY  
**Course coordinator:** Matthias Nau  
**Concept:** Reinforcement Learning  
**Data source:** [Neurosynth – Reinforcement Learning](https://neurosynth.org/analyses/terms/reinforcement%20learning/)  
**Date completed:** 16 December 2026

## Project Description

This project explores brain regions associated with the psychological concept of Reinforcement Learning using publicly available fMRI data from Neurosynth. The functional MRI statistical map is visualised overlaid on an anatomical brain image using Python and the Nilearn library. In addition, a histogram is created to examine the distribution of positive functional MRI values.

## Repository Contents

| File / Folder | Description |
|---|---|
| `Data/` | Contains the anatomical MRI image and functional uniformity-test map downloaded from Neurosynth. |
| `Results/` | Contains the generated brain visualisation and histogram. |
| `fMRI Analysis of Reinforcement Learning Using Neurosynth.ipynb` | Jupyter Notebook containing the Python code and explanations used for the analysis. |
| `README.md` | Project description and documentation. |
| `pull_request_screenshot.png` | Screenshot showing evidence of the submitted peer review. |

## Python Packages

The following Python packages are required to run the notebook:

- Python 3
- NumPy
- NiBabel
- Matplotlib
- Nilearn

To install the required packages in the Conda environment, use:

```bash
pip install numpy nibabel matplotlib nilearn
```

## How to Run the Project

1. Download or clone this repository.
2. Open the project folder in Visual Studio Code.
3. Select the Conda environment containing the required Python packages.
4. Open the Jupyter Notebook.
5. Run the notebook cells from beginning to end.

The notebook loads the MRI files from the `Data` folder and saves the generated visualisations in the `Results` folder.