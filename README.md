# ORF Identification and Six-Frame Translation Using NCBI ORF Finder and ExPASy Translate

## 1. Overview

This repository documents a practical bioinformatics learning exercise focused on Open Reading Frame (ORF) identification and six-frame translation using two online bioinformatics tools: **NCBI ORF Finder** and **ExPASy Translate**.

The exercise was undertaken following an introductory webinar on ORF prediction. While I was already familiar with NCBI ORF Finder, the webinar introduced me to ExPASy Translate, which I subsequently explored using a nucleotide sequence to understand its six-frame translation capabilities.

## 2. Objective

- To understand the concept and biological significance of Open Reading Frames.
- To perform ORF identification using NCBI ORF Finder.
- To explore six-frame translation using ExPASy Translate.
- To compare the outputs and functionalities of both tools.
- To understand how reading frames, genetic codes and translation settings influence sequence analysis.

## 3. Dataset Information

| Parameter | Details |
|---|---|
| Organism | *Escherichia coli* |
| Sequence description | Plasmid containing the *lacZ* gene |
| NCBI Accession | E00696.1 |
| GI Number | 2168973 |
| Sequence length | 3,471 bp |
| Data source | NCBI Nucleotide Database |

The nucleotide sequence was retrieved from the NCBI Nucleotide Database using accession number E00696.1 and saved in FASTA format for further analysis.

## 4. Tools Used

### NCBI ORF Finder
NCBI ORF Finder was used to identify potential open reading frames in the nucleotide sequence. The analysis included both strands, with genetic code 11 and a minimum ORF length of 600 nucleotides.

### ExPASy Translate
ExPASy Translate was explored to perform six-frame translation of the nucleotide sequence. Both forward and reverse strands were selected to visualize the possible amino-acid translations across all six reading frames.

## 5. Results and Screenshots

### 5.1 NCBI ORF Finder

The nucleotide sequence was analysed using NCBI ORF Finder to identify potential open reading frames.

**ORF Finder Results:**

![NCBI ORF Finder Results](Results/NCBI_ORF_Finder/03_NCBI_ORF_Results.png)

**ORF Details:**

![NCBI ORF Details](Results/NCBI_ORF_Finder/04_NCBI_ORF_Details.png)

### 5.2 ExPASy Translate

The same nucleotide sequence was submitted to ExPASy Translate to explore amino-acid translations across six reading frames.

**Six-Frame Translation:**

![ExPASy Six-Frame Translation](Results/ExPASy_Translate/02_Six_Frame_Translation.png)

**Selected Translation:**

![ExPASy Selected Translation](Results/ExPASy_Translate/03_Selected_Translation.png)

For the complete workflow screenshots and detailed observations, refer to the respective folders in the Results directory.

## 6. Repository Contents

- `Data/` – Contains the input nucleotide sequence in FASTA format.
- `Results/NCBI_ORF_Finder/` – Contains screenshots documenting the NCBI ORF Finder workflow and results.
- `Results/ExPASy_Translate/` – Contains screenshots documenting the ExPASy Translate workflow and results.
- `Results/comparison_table.md` – Provides a comparison of the two bioinformatics tools.
- `Results/observation.md` – Documents the dataset, analysis settings, observations, learning outcomes and conclusion.

## 7. Key Learning Outcomes

Through this practical exercise, I gained experience in:

- Retrieving nucleotide sequences using NCBI accession numbers.
- Identifying potential ORFs using NCBI ORF Finder.
- Exploring six-frame translation using ExPASy Translate.
- Understanding forward and reverse strands and reading frames.
- Recognizing the importance of genetic-code selection and analysis parameters.
- Interpreting and comparing outputs from different bioinformatics tools.

**Key takeaway:** Although I was already familiar with NCBI ORF Finder, exploring ExPASy Translate was a new learning experience that helped me understand how nucleotide sequences can be visualized and translated across six reading frames.

## 8. References and Resources

1. NCBI ORF Finder: https://www.ncbi.nlm.nih.gov/orffinder/
2. NCBI Nucleotide Database: https://www.ncbi.nlm.nih.gov/nuccore/E00696.1
3. ExPASy Translate: https://web.expasy.org/translate/

## 9. Acknowledgement

This practical exercise was inspired by the concepts introduced during an introductory webinar on ORF prediction. The exercise was independently explored and documented for learning purposes.

## 10. Author

**R. Harishmaa**

M.Sc. Bioinformatics Student

- LinkedIn: https://www.linkedin.com/in/harishmaa-r
- GitHub: https://github.com/Harishmaa16

---

*This repository represents a practical learning exercise and documentation of bioinformatics tools. It is not intended to present a novel research finding.*
