# TCR affinity maturation NGS processing

Calculate single-substitution enrichment for the ONG238 alpha and beta chains.
The analysis compares SAD16973_3c with LAD31409 for alpha and SAD16974_3c with
LAD31410 for beta.

## Run the analysis

Use Python 3.13.12 and run these commands from the repository root:

```sh
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
jupyter lab dms_analysis.ipynb
```

Run all notebook cells in order. In an existing Jupyter environment with the
listed dependencies, open the notebook and run it from this directory.

## Inputs and calculations

- `data/alpha_counts.csv` and `data/beta_counts.csv` contain sequences and the
  retained reference and comparison counts.
- `data/positions.csv` maps sequence positions to WT residues and IMGT labels.
- `requirements.txt` pins the analysis and notebook dependencies.

Enrichment is the comparison frequency divided by the reference frequency.
Each frequency uses the total count over all input rows in its sample. Only
single substitutions receive enrichment results. `MIN_REFERENCE_COUNT = 2`
requires at least two LAD reference counts; raw counts and sample totals are
unchanged. A zero SAD count with a qualifying reference gives zero enrichment
and negative-infinite log2 enrichment.

## Generated tables

The notebook creates `outputs/` and writes four CSV files:

- `alpha_enrichment.csv` and `beta_enrichment.csv`: detailed counts, frequencies,
  enrichment, and log2 enrichment for each position and residue.
- `alpha_enrichment_matrix.csv` and `beta_enrichment_matrix.csv`: amino acids as
  rows and IMGT positions plus WT residues as columns. Cells contain finite log2
  enrichment; missing or nonfinite values are blank.

Generated outputs, notebook checkpoints, and local Python environment files are
excluded from Git. Input data is versioned so the tables can be regenerated.
