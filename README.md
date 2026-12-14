# Pairwise protein structure alignment in Colab

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/lasseReifenrath/structure-align-colab/blob/main/Protein_structure_alignment.ipynb)

A Google Colab notebook that aligns protein structures with up to 11 methods, rescores every alignment with the same code, and lets you compare the results in interactive 3D views, alignment views and plots. Give it a query and a target, or search a single query against PDB, AlphaFold DB, CATH or MGnify with the Foldseek web server and re-align the hits you pick.

## Quick start

1. Click **Open in Colab** above.
2. *Runtime → Run all*.
3. In cell 1, enter two PDB IDs (e.g. `1MBN` and `2HHB`, chain `A`), AlphaFold DB accessions (e.g. `P69905`), or upload your own PDB/mmCIF files.
4. In cell 2, pick the methods you want to compare.

### Search mode: one query, pick the targets from Foldseek hits

1. In cell 1, set `mode` to *search* and give only the query.
2. Cell 1b sends the query to the [Foldseek web server](https://search.foldseek.com) and searches the databases you tick: PDB100, AlphaFold DB (Swiss-Prot, UniProt50, proteomes), CATH50 and MGnify-ESM30. It shows a sortable hit table and a plot of E-value against sequence identity, where remote homologs stand out. `max_identity` hides close relatives from the table.
3. In cell 1c, enter the hit numbers to re-align, e.g. `1,4,7` or `2-6` (up to 20). The structures are downloaded from RCSB PDB, AlphaFold DB or the ESM Atlas. CATH domains and partial-chain hits are trimmed to the matched region.
4. Cell 2 aligns the query with every picked hit, using each selected method. Cell 2b shows a targets × methods score heatmap and lets you choose the target that cells 3–8 display.

The query structure is uploaded to the public Foldseek server, so don't use search mode for structures you need to keep private.

Each external tool is downloaded or compiled the first time it is used in a session.

## Methods

| Method | Approach | First-use setup |
|---|---|---|
| **Foldseek (3Di+AA)** | local; 3Di structural alphabet + amino acids | ~10 s download |
| **LoL-align** | local; probabilistic local-distance log-odds score (via Foldseek) | (Foldseek) |
| **TM-align** | global; TM-score optimisation ([`tmtools`](https://github.com/jvkersch/tmtools)) | none |
| **US-align** | global; universal TM-score alignment | ~1 min compile |
| **Dali** | contact-map similarity, Z-score (DaliLite v5) | ~1–3 min compile |
| **CE** | combinatorial extension (Biopython) | none |
| **FATCAT** | flexible alignment with twists (FATCAT 2.0) | ~30 s compile |
| **Reseek** | local; "mega-alphabet" alignment (v3) | ~5 s download, or ~3–5 min compile if the binary doesn't run on the CPU |
| **0p (zerop)** | local; zero-parameter biophysical descriptors + Smith-Waterman | ~20 s compile |
| **Foldseek-TMalign** | global; Foldseek's TM-align implementation | (Foldseek) |
| **Sequence (NW)** | sequence-only baseline (BLOSUM62) | none |

If a method fails, the notebook reports why and continues with the others.

## Scoring

Each method only contributes its residue pairs. The notebook then computes the same scores for every alignment:

- **TM-score** of the fixed alignment, normalised by query and by target length
- **LDDT** (Cα, query as reference), both over the whole query and over aligned residues only
- GDT-TS, RMSD, coverage and sequence identity
- per-residue Cα distance and LDDT

Each tool's own scores (E-value, LoLscore, Dali Z, CE Z, FATCAT P-value, Reseek P-value, 0p score, …) are shown alongside.

Before scoring, structures are reduced to one chain and residues without a complete backbone (N, CA, C, O) are removed, so every method sees exactly the same residues. Every parsed alignment is checked against the input sequences.

## Visualisation

- summary card per method and a score table
- interactive score dot plot
- linked grid of 3D superpositions (rotate one, all follow), coloured by chain, Cα distance or LDDT; hover a residue to see its aligned partner
- alignment view coloured by Cα distance, with identities, similarities and secondary structure
- alignment paths of all methods on the inter-structure distance map
- per-residue distance lanes (one row per method) and LDDT profiles
- method agreement matrix

The plots are Plotly charts, so you can hover, zoom, hide methods via the legend and export SVGs. The download cell zips superposed PDBs, FASTA and HTML alignments, residue-pair tables, scores and the interactive plots. In search mode it also includes the full hit list and the scores of every re-aligned target.

## Platform notes

The notebook is built for Colab (Linux x86-64). It also runs in local Jupyter, with these limits:

- **Dali** runs on Linux only. Its programs use about 2 GB of fixed-size arrays that macOS cannot load.
- **Reseek** and **0p** need an x86-64 CPU with AVX2 (0p also needs FMA and F16C).
- **Dali, FATCAT and US-align** need `gcc`/`g++` (plus `gfortran` for Dali). On Colab, missing compilers are installed with `apt-get`.

## Fixes applied to third-party tools

- **DaliLite v5**: patched before compiling. Its bundled DSSP writes the date into a buffer one byte too short, which can make it report 0 residues. Its `import.pl` passes no folder name to `mkdir`, so no data files are written. Alignments are read from Dali's structural-equivalence ranges, because its text output has no residue-level alignment.
- **FATCAT**: one assignment operator is patched so the code compiles with current C++ compilers.
- **Reseek**: the release binaries are built for the author's CPU and can crash with "illegal instruction" (exit code 132) elsewhere. The notebook then compiles Reseek from source for the current machine.

## Citations

If you use these tools, please cite them:

- **Foldseek**: van Kempen M, *et al.* Fast and accurate protein structure search with Foldseek. *Nat Biotechnol* (2024)
- **Foldseek web server**: Kim W, Mirdita M, Levy Karin E, Gilchrist CLM, Schweke H, Söding J, Levy ED, Steinegger M. Rapid and sensitive protein complex alignment with Foldseek-Multimer. *Nat Methods* (2025)
- **LoL-align**: Reifenrath L, van Kempen M, Kim G, Kim SH, Radnezhad M, Gilchrist CLM, Mirdita M, Steinegger M, Söding J. LoL-align: sensitive and fast probabilistic protein structure alignment. *Nat Methods* (2026), doi:10.1038/s41592-026-03249-w
- **TM-align**: Zhang Y, Skolnick J. TM-align: a protein structure alignment algorithm based on the TM-score. *Nucleic Acids Res* (2005)
- **US-align**: Zhang C, Shine M, Pyle AM, Zhang Y. US-align: universal structure alignments of proteins, nucleic acids, and macromolecular complexes. *Nat Methods* (2022)
- **Dali**: Holm L. Dali server: structural unification of protein families. *Nucleic Acids Res* (2022)
- **CE**: Shindyalov IN, Bourne PE. Protein structure alignment by incremental combinatorial extension (CE) of the optimal path. *Protein Eng* (1998)
- **FATCAT**: Li Z, Jaroszewski L, Iyer M, Sedova M, Godzik A. FATCAT 2.0: towards a better understanding of the structural diversity of proteins. *Nucleic Acids Res* (2020)
- **Reseek**: Edgar RC. Protein structure alignment by Reseek improves sensitivity to remote homologs. *Bioinformatics* (2024)
- **0p (zerop)**: Boger RS, Doudna JA. A zero-parameter biophysical model outperforms learned protein structural alignments. *bioRxiv* (2026), doi:10.64898/2026.12.03.771265
- **LDDT**: Mariani V, *et al.* lDDT: a local superposition-free score for comparing protein structures and models. *Bioinformatics* (2013)
