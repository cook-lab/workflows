# Analysis Workflows

## WHAT
Here we are creating a repo that will provide modular snippets of code containing best practices for single-cell and spatial genomics for our lab. 

## WHY
These snippets can serve as a resource for members of the lab or AI agents to ensure quality and consistency of our work.

## HOW
- For visualization, we follow best practices outlined in our style guide repo: https://github.com/cook-lab/style_guide
- Single cell data: Seurat and Scanpy/Anndata will serve as the primary ecosystems for working with the data and preserving interoperability is important
- For complex single-cell analyses, we aim to follow best practices / tools with optimal benchmarking (eg. the scverse ecosystem)
- For multi-sample objects, code samples with `sample_id`
- For spatial transcriptomic data, our current belief is that SpatialFeatureExperiment and Voyager in R provide the best visualization support and easiest connections to spatial statics methods.
- The goal is for these scripts to be modular and highly reproducible from either raw data or standardized intermediates (eg. RDS or h5ad of Seurat or Anndata, respectively)
- Documentation w/ explanation and justification is critical
- In general, readability of code takes priority over efficiency
- Structure code to be run interactively in an IDE (eg. RStudio or Jupyter Notebook)
- Use local R installation; for python, use `mamba activate scverse` for standard scanpy/scverse workflows or `mamba activate claude_code` if new tools must be installed.

## Existing resources
- Our Visualization Style Guide: https://github.com/cook-lab/style_guide
- Our integration pipeline: https://github.com/cook-lab/scrna-integration-pipeline
- Single-cell (10x Genomics Flex) and Spatial (Xenium) demo data is available in `data/`
