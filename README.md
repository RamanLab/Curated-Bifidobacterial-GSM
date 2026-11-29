# Curated-Bifidobacterial-GEM

[![Paper](https://img.shields.io/badge/Scientific_Reports-10.1038%2Fs41598--019--54696--9-2ea44f)](https://doi.org/10.1038/s41598-019-54696-9) [![Project page](https://img.shields.io/badge/Project_page-ramanlab.github.io-ee2128)](https://ramanlab.github.io/software/curated-bifidobacterial-gsm/) [![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
Expanded genome-scale metabolic models of Bifidobacteria

This Repository contians the curated genome-scale metabolic models of 36 strains of Bifidobacterium.

Details on the curation performed can be seen in the Supplementary Information in the bioRxiv (https://doi.org/10.1101/659888).

# Deciphering the metabolic capabilities of Bifidobacteria using genome-scale metabolic models

Bifidobacteria, the initial colonisers of breastfed infant guts, are considered as the key commensals that promote a healthy gastrointestinal tract. However, little is known about the key metabolic differences between different strains of these bifidobacteria, and consequently, their suitability for their varied commercial applications. In this context, the present study applies a constraint-based modelling approach to differentiate between 36 important bifidobacterial strains, enhancing their genome-scale metabolic models obtained from the AGORA (Assembly of Gut Organisms through Reconstruction and Analysis) resource. By studying various growth and metabolic capabilities in these enhanced genome-scale models across 30 different nutrient environments, we classified the bifidobacteria into three specific groups. We also studied the ability of the different strains to produce short chain fatty acids, finding that acetate production is niche- and strain-specific, unlike lactate. Further, we captured the role of critical enzymes from the bifid shunt pathway, which was found to be essential for a subset of bifidobacterial strains. Our findings underline the significance of analysing metabolic capabilities as a powerful approach to explore distinct properties of the gut microbiome. Overall, our study presents several insights into the nutritional lifestyles of bifidobacteria and could potentially be leveraged to design species/strain-specific probiotics or prebiotics.  


### Prerequisites

All simulations in this study were performed on MATLAB 2016a (Mathworks Inc., USA) using the COBRA Toolbox   version 2 and Gurobi6 (Gurobi Optimization LLC, USA) as the solver for solving the optimisation problems corresponding to FBA and FVA. 

1. Matlab
2. Cobra Toolbox version 2
3. Fast-SL

## Citation

If you use Curated Bifidobacterial GSMs in your work, please cite:

> Devika N T, Karthik Raman (2019). Deciphering the metabolic capabilities of Bifidobacteria using genome-scale metabolic models. *Scientific Reports* **9**:18222. [doi:10.1038/s41598-019-54696-9](https://doi.org/10.1038/s41598-019-54696-9)

```bibtex
@article{T2019Deciphering,
  author  = {Devika N T and Karthik Raman},
  title   = {Deciphering the metabolic capabilities of Bifidobacteria using genome-scale metabolic models},
  journal = {Scientific Reports},
  year    = {2019},
  volume  = {9},
  pages   = {18222},
  doi     = {10.1038/s41598-019-54696-9}
}
```

## Learn more

- **Project page:** [ramanlab.github.io/software/curated-bifidobacterial-gsm](https://ramanlab.github.io/software/curated-bifidobacterial-gsm/): an overview, how others have used it, and related publications
- **Lab:** [Computational Systems Biology Lab, IIT Madras](https://ramanlab.github.io/)

## License

Released under the [MIT License](LICENSE).
