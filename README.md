# Monkeypox: Differential Gene Expression and Antiviral Docking

Individual M.Sc. Bioinformatics dissertation, Stella Maris College (April 2023), guided by Ms. Aishwarya S.

## Aim

To identify potential therapeutic targets and antiviral compounds for monkeypox.

## Workflow

1. Analysed GEO datasets `GSE36854` and `GSE11234` (infected HeLa cells) with GEO2R.
2. Found genes common to both datasets with Venny.
3. Built protein-protein interaction networks with STRING and Cytoscape.
4. Modelled the COP-B7R protein with SWISS-MODEL.
5. Docked 16 antiviral compounds with AutoDock.

## Main results

- Common upregulated gene: **IFNG**
- Common downregulated genes: **GABRD, TBX2, PDK3, CORO2B**
- COP-B7R model: 97.73% Ramachandran favoured
- Best predicted binding affinities (kcal/mol): Raltegravir (-6.7), Tecovirimat (-6.2), Trifluridine (-5.5)

These are computational predictions and have not been tested in the laboratory.
