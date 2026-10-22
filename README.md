# bacterial-genome-automation-matrix
# High-Throughput Automated Parsing and Genomic Feature Count Matrix Synthesis Pipeline

An automated computational biology pipeline designed to clean, parse, and profile multi-genome features from complex GenBank records, consolidating fragmented sequencing data into a standardized, publication-ready feature count matrix table.

## 🧬 Scientific Abstract
In modern high-throughput genomics, raw annotated datasets are frequently isolated across diverse database structures with mismatched file extensions. This project presents an automated dry-lab pipeline that programmatically ingests multi-organism records, maps absolute feature sets, tracks functional attributes across varied strains, and mitigates missing feature anomalies via statistical zero-filling normalization. The workflow translates multi-file microbial datasets into a unified tabular expression layout optimized for immediate downstream exploratory data analysis, data science modeling, and cross-species comparative visualization frameworks.

## 🔬 Dataset Profile
The structural foundation of this iteration relies on automated genomic feature calculations across five distinct reference pathogen genomes:
*   **Target Strains Analyzed:** Strains `R50`, `P10`, `M48`, `AR465`, and `V521`.
*   **Mapped Feature Keys:** Coding Sequences (`CDS`), Transfer RNA (`tRNA`), Ribosomal RNA (`rRNA`), Non-Coding RNA (`ncRNA`), Transfer-Messenger RNA (`tmRNA`), structural `gene` boundaries, `regulatory` segments, and `misc_binding` loci.

The resulting analytical spreadsheet containing the absolute quantified parameters is saved locally in this repository as: `Master_Genomic_Feature_Matrix.csv`.

## 🛠️ Technical Stack & Resource-Constrained Hardware Setup
Unlike typical desktop computer workflows, this infrastructure was engineered explicitly to handle full automated data processing scripts within a mobile Linux environment. This structure demonstrates high-efficiency code optimization under rigid local memory layouts:
*   **Language Environment:** Python 3.x
*   **Local Terminal Framework:** Local mobile Linux terminal terminal layer (Termux API integration).
*   **Cloud Cloud Compute:** Google Colab Cloud Data Science Workspace (Remote RAM runtime allocation).
*   **Core Libraries utilized:** `Biopython` (for object-oriented GenBank record feature coordinate extractions) and `Pandas` (for dataframe manipulations and deduplicated matrix generation).

## 🚀 Pipeline Core Architecture & Logic Walkthrough

### 1. Robust File Extension Normalization
Web-browser downloads on mobile layouts frequently append corrupted dual-extensions (such as `.gb.txt`) to sequence files. The script utilizes a robust directory-wide layout scanning engine via Python’s `glob` library to safely target and ingest records without manual renaming bottlenecks:
```python
file_path = "Sequences.gb"
gfiles = glob.glob(f"{file_path}/*.gb.txt")
```

### 2. Comprehensive Multi-Genome Feature Identification
To prevent missing column shapes during array conversion, the pipeline executes a multi-file parsing preprocessing sweep. It compiles a global master list of every unique feature key present across all input files combined, eliminating redundant dimensions via list-to-set compression:
```python
def scan_all_features(files):
    all_feature_list = []
    for gfile in gfiles:
        feature_types = read_file(gfile)
        all_feature_list.extend(feature_types)
    allfeatures = list(set(all_feature_list))
    return allfeatures
```

### 3. Iterative Expression Profiling and Zero-Filling Statistics
The script loops through each individual genome sample, counting feature occurrences via collections-based tracking objects. If a specific structural feature (e.g., a rare `tmRNA` sequence) exists in one pathogen but is completely absent in another, the alignment engine programmatically prevents null value shape mismatch compilation errors by mapping the vacancy to a mathematical `0`:
```python
for feature in allfeatures:
    if feature in feature_count.keys():
        temp_count.append(feature_count[feature])
    else:
        temp_count.append(0)
```

### 4. Tabular Synthesis and Deduplication Cleaning
The parsed vector streams are assembled into a master `Pandas` DataFrame. An explicit deduplication cleaning mask is executed across the layout headers before final processing to ensure clean data layouts. It outputs a true, non-duplicated matrix exported directly to CSV format:
```python
dataframe = pd.DataFrame(allfeature_count, columns=['sample_Id'] + allfeatures)
matrix_dataframe = dataframe.loc[:, ~dataframe.columns.duplicated()]
matrix_dataframe.to_csv("Master_Genomic_Feature_Matrix.csv", index=False)
```

## 📊 Synthesized Master Count Matrix Preview
The following structure shows the final normalized data output obtained directly by the execution of this script:

| sample_Id | CDS | tRNA | rRNA | misc_binding | source | regulatory | ncRNA | tmRNA | gene |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **R50.gb.txt** | 2935 | 59 | 10 | 0 | 1 | 10 | 3 | 1 | 3008 |
| **P10.gb.txt** | 3179 | 59 | 8 | 0 | 1 | 10 | 3 | 1 | 3250 |
| **M48.gb.txt** | 3171 | 60 | 16 | 0 | 1 | 10 | 3 | 1 | 3251 |
| **AR465.gb.txt** | 2740 | 60 | 19 | 0 | 1 | 0 | 0 | 0 | 2819 |
| **V521.gb.txt** | 3114 | 60 | 16 | 10 | 1 | 0 | 3 | 1 | 3194 |

***
**Project Custodian:** Aisha Razzaq  
**Academic Focus:** Computational Biology, Genomic Automation Pipelines, and Applied High-Throughput Transcriptomics Analysis.
