This page outlines the process used to identify and catalog endogenous viral elements (EVEs) in the DIGS-for-EVEs project. It describes the main steps involved in the analysis, from the initial screening of genomes to the creation of the EVE catalog. Additionally, it highlights the utility scripts available in the DIGS-for-EVEs repository that can help researchers work with the data.

### 1\. Genome Screening with DIGS

* * * * *

-   **Objective**: The primary step involves using the Database Integrated Genome Screening (DIGS) tool to systematically screen metazoan genomes for potential EVE sequences.
-   **Process**:
    -   Input genomic sequences from Whole Genome Shotgun assemblies are scanned using the DIGS tool.
    -   Probe and reference sets of polypeptide sequences, obtained from NCBI's Viral Genomes resource, are used to identify viral sequences embedded in the host genomes.
    -   Sequences that show similarity to known viral genomes are flagged as candidate EVEs.
-   **Output**: A database table listing potential EVE sequences, along with their genomic coordinates and basic annotation.

### 2\. Phylogenetic Analysis of EVE Sequences

* * * * *

-   **Objective**: To accurately assign EVEs to their respective virus taxonomic groups and investigate their evolutionary relationships.
-   **Process**:
    -   Candidate EVE sequences identified by DIGS are subjected to phylogenetic analysis.
    -   The sequences are aligned and analyzed to determine their closest viral relatives, providing insight into their origins.
    -   Uncertain assignments are made at the lowest confidently assigned taxonomic rank (e.g., family level) when specific subgroups cannot be determined.

### 3\. Genomic Comparisons to Identify Orthologs

* * * * *

-   **Objective**: To identify orthologous EVE loci across different species and ensure that the same insertion event is consistently annotated.
-   **Process**:
    -   Genomic comparisons are performed to detect orthologous EVE copies in closely related species.
    -   Shared numeric IDs are assigned to orthologous copies to indicate their common origin.
    -   The results are stored in a way that allows researchers to trace the evolutionary history of specific EVE loci across multiple host species.

### 4\. Post-Processing and Catalog Creation

* * * * *

-   **Objective**: To transform the initial DIGS-generated database into a comprehensive, curated EVE catalog.
-   **Process**:
    -   The 'digs-results' database table is filtered using a bit-score cut-off.
    -   Additional metadata, such as phylogenetic analysis results and ortholog group information, is incorporated into the table.
    -   Each is being named according to the standardized nomenclature.

The resulting catalog serves as a reference resource, providing detailed information about each EVE's genomic context, taxonomic classification, and evolutionary history.

### 5\. Utility Scripts for EVE Data Management

* * * * *

-   **Objective**: To provide tools that facilitate interaction with the EVE catalog and help researchers analyze and manage the data.
-   **Available Tools**:
    -   **Namespace Management**: Scripts to view and manage the used and available namespace for EVEs, helping researchers understand the naming conventions and identify gaps.
    -   **Data Querying**: Functions to extract specific information from the EVE catalog, such as listing all EVEs within a certain taxonomic group or host species.
    -   **Phylogenetic Analysis Tools**: Utilities to streamline the process of aligning and analyzing EVE sequences within the catalog.
-   **Purpose**: These scripts are intended to support both the project lead and other researchers by providing standardized tools for working with the EVE data.

### Future Enhancements

* * * * *

-   As new genomic data becomes available and novel viruses are discovered, the workflow will be updated to reflect these advancements.
-   Ongoing improvements will focus on automating parts of the analysis process, integrating new computational tools, and expanding the scope of the project to include additional virus groups and host species.

* * * * *