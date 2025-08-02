# Differential Gene Expression (DEG) Analysis Pipeline: Control vs. Treated Samples

## Project Overview

This repository showcases a comprehensive pipeline for Differential Gene Expression (DEG) analysis. The primary goal of this project was to identify genes that are significantly upregulated or downregulated when comparing **Vemurafenib treated samples** against **control samples**. The analysis workflow encompasses essential steps from data processing and statistical testing to advanced visualization and the extraction of a refined list of differentially expressed genes.
This project demonstrates core skills in bioinformatics and genomic data analysis. 

## Analysis Highlights:
* **Comparative Analysis:** Performed a robust statistical comparison of gene expression profiles between two distinct conditions: control and treated.
* **Differential Expression Testing:** Employed statistical methods to identify genes exhibiting significant expression changes.
* **Volcano Plot Visualization:** Generated a detailed volcano plot to visually represent the relationship between gene significance (p-value) and magnitude of expression change (log2 fold change). This plot effectively highlights key differentially expressed genes.
* **Significant Gene Extraction:** Applied specific statistical thresholds (e.g., adjusted p-value < 0.05, |log2FoldChange| > 1) to filter and extract a concise list of candidate genes for further investigation.

## Repository Contents:
* `DEG pipeline 2.ipynb`: The main Jupyter Notebook containing the complete, step-by-step analysis pipeline, from data loading and initial processing through DEG calculation, visualization, and the final extraction of significant genes.
* `volcano_plot.png`: Example output image of the generated volcano plot.
* `significant_genes.csv`: Filtered list of significant genes.
* `README.md`: This file, providing a comprehensive overview of the project.

## How to View the Analysis
You can directly explore the full analysis on GitHub without needing to download any software, as GitHub natively renders Jupyter Notebooks:

[**Click here to view the Jupyter Notebook: `DEG pipeline 2.ipynb`**](DEG%20pipeline%202.ipynb)

## Key Visualization
Below is the generated volcano plot, a central output of this analysis, which clearly illustrates the differentially expressed genes:

![Volcano Plot highlighting significant genes](volcano_plot.png)
*This volcano plot effectively visualizes gene significance (Y-axis: -log10(adjusted p-value)) against the magnitude of change (X-axis: log2 fold change). Genes highlighted in green/grey represent significantly upregulated/downregulated genes based on predefined thresholds, respectively.*

## Technologies Used:
* **Python**
* **Jupyter Notebook**
* **`pandas`**: For data manipulation and handling.
* **`numpy`**: For numerical operations.
* **`matplotlib` / `seaborn`**: For creating informative static plots.
* **`scipy`**: For performing statistical tests like independent t-test

## Dataset:
- **Source**: [NCBI GEO](https://www.ncbi.nlm.nih.gov/gds)
- **Samples**: 3 Vemurafenib-treated vs 3 control samples
- **Platform**: Microarray

## Future Improvements:
- Add gene annotation (e.g., with platform file or MyGene.info)
- Perform functional enrichment using g:Profiler
- Create heatmap of top DEGs
  
## Getting Started (Local Setup - For reproducibility)
To run this analysis locally or reproduce the results, you will need:
1. A compatible Python 3.x environment.
2. Clone this repository:

    ```bash
    # Clone the repository
    git clone [https://github.com/your-username/DEG-Pipeline-Volcano-Plot.git](https://github.com/your-username/DEG-Pipeline-Volcano-Plot.git)
    cd DEG-Pipeline-Volcano-Plot

    # (Optional) Install dependencies if you have a requirements.txt
    # pip install -r requirements.txt

    # Open the Jupyter Notebook
    # jupyter notebook your_notebook_name.ipynb
    ```

## Contact

Feel free to connect or ask questions about this project:
* **Devika Parasa**
* **LinkedIn:** [@devikaparasa](https://www.linkedin.com/in/devikaparasa/) 
* **GitHub:** [Devika-2611](https://github.com/Devika-2611)

---
