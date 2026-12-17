# TP53 R273H Mutation Analysis with Biopython

A Python-based bioinformatics pipeline that retrieves the human **TP53** tumor suppressor gene (`NM_000546.6`) from NCBI in GenBank format, extracts the true Coding Sequence (CDS), translates it into the full 393-amino-acid wild-type protein, and simulates the **R273H** cancer hotspot mutation in the DNA-binding domain.

## Why This Project?
Many introductory sequence scripts translate raw mRNA FASTA files from index `0`, accidentally translating the non-coding 5' UTR and hitting premature stop codons. This project demonstrates proper biological data handling by parsing **GenBank annotations** to isolate the exact CDS before performing translation, mutation modeling, and pairwise sequence alignment.

## Tech Stack
* **Language:** Python 3
* **Library:** Biopython (`Bio.Entrez`, `Bio.SeqIO`, `Bio.SeqUtils`, `Bio.Align`)
* **Database:** NCBI Nucleotide (RefSeq)
* **Environment:** Google Colab

## Workflow
1. **Data Retrieval:** Fetches Homo sapiens *TP53* transcript variant 1 (`NM_000546.6`) directly from NCBI Entrez in GenBank (`.gb`) format.
2. **CDS Extraction & QC:** Parses GenBank feature annotations to isolate the 1,182 bp Coding Sequence (excluding 5' and 3' UTRs) and calculates GC content (`gc_fraction`).
3. **Transcription & Translation:** Converts the CDS into mRNA and translates it into the full-length 393 aa wild-type TP53 protein.
4. **Mutation Simulation & Alignment:** Verifies Arginine (`R`) at biological position 273, introduces the **R273H** (`R → H`) substitution, and runs a global pairwise alignment (`Bio.Align.PairwiseAligner`) with a focused local view around the mutation site.

## Sample Output
```text
Accession ID : NM_000546.6
Description  : Homo sapiens tumor protein p53 (TP53), transcript variant 1, mRNA
Full mRNA Len: 2512 bp
CDS Length   : 1182 bp
CDS GC%      : 56.85%

WT Protein Length      : 393 amino acids
Applied Mutation       : R273H (DNA-binding domain)
Global Alignment Score : 392.0 / 393

--- Local View Around Mutation Site (Residues 258-288) ---
WT    : EDSSGNLLGRNSFEVRVCACPGRDRRTEEEN
Match : |||||||||||||||*|||||||||||||||
R273H : EDSSGNLLGRNSFEVHVCACPGRDRRTEEEN
