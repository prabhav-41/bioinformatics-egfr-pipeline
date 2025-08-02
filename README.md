# Identifying Somatic Variants in Targeted EGFR Sequencing Data

This project is a complete bioinformatics analysis pipeline for identifying somatic mutations from a targeted sequencing run of the EGFR gene in a cancer sample. The analysis was performed from raw sequencing data all the way to a final, interpretable result.

---

### Scientific Objective
The goal of this project was to process raw paired-end sequencing data from a public cancer sample (`SRR5199264`) to determine if any known, clinically-actionable somatic mutations were present in the EGFR gene.

---

### Key Skills & Tools Demonstrated

This project showcases a full range of core bioinformatics skills and state-of-the-art tools:

*   **Environment Management:** Conda
*   **Data Acquisition:** SRA-Toolkit (`prefetch`, `fastq-dump`)
*   **Quality Control:** FastQC, MultiQC
*   **Read Trimming & Filtering:** Trimmomatic
*   **Reference Genome Alignment:** BWA-MEM
*   **Post-processing (SAM/BAM):** SAMtools (`sort`, `index`)
*   **Duplicate Marking:** GATK `MarkDuplicates`
*   **Somatic Variant Calling:** GATK `Mutect2`
*   **Variant Filtering:** GATK `FilterMutectCalls`

---

### Analysis Workflow

The analysis followed these major steps:

1.  **Data Acquisition:** Raw FASTQ files were downloaded from the NCBI SRA database.
2.  **Quality Control (Pre-trimming):** FastQC and MultiQC were run to assess initial data quality and identify adapter contamination.
3.  **Trimming:** Trimmomatic was used to remove adapter sequences and low-quality bases.
4.  **Quality Control (Post-trimming):** QC was repeated to verify the success of the trimming step.
5.  **Alignment:** The clean reads were aligned to a targeted reference sequence for the EGFR gene using BWA-MEM.
6.  **Post-processing:** The resulting BAM file was sorted, indexed, and PCR duplicates were marked using SAMtools and GATK.
7.  **Variant Calling & Filtering:** Somatic variants were called using GATK Mutect2, followed by a filtering step to produce a high-confidence call set.

---

### Results & Conclusion

The final analysis revealed **zero high-confidence somatic variants** within the targeted region of the EGFR gene for this sample. This negative result is a valid and important scientific outcome, demonstrating a successful and rigorous analysis pipeline from start to finish.
