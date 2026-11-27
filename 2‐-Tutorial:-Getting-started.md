# Overview

This tutorial offers a step-by-step guide for running the **compass** package and understanding the generated files' content. Please consult the related [publication](https://doi.org/10.1021/acs.jctc.5c00445) for a methodological introduction. The accompanying code can be accessed freely on [GitHub](https://github.com/yasamankarami/compass/tree/master). 

# Running compass

Once installed (please see the installation details), running compass is as simple as running the following command in a terminal:

```compass path-to-config-file```

Instructions on creating the configuration file are available [here](https://github.com/yasamankarami/compass/wiki/1%E2%80%90Preparing-the-configuration-file). Outputs that are not needed can be skipped with `--no-images` (PNG plots), `--no-pymol` (PyMOL scripts) and `--no-shortest-paths` (shortest paths between all residue pairs, and so the top paths), which saves time and disk space.

The current output of the program goes to the console and includes the main steps of the workflow. The **Normal Termination** message will always indicate a successful run.

 📋  System details: number of trajectories are 1

 📋  System details: number of residues are 1262

 ⏱️  Until datastructures prepared: 4.43 s

 ⏱️  Until compilation of descriptors-related functions: 12.47 s

 📋  System details: number of frames are 4525

 ⏱️  Until descriptors computed: 605.38 s

 ⏱️  Until saving & plotting matrices: 623.72 s

 ⏱️  Until PCA & Adjacency matrix computing: 631.63 s

 🔍  Processing matrices for graph construction

 📦  Processed 972 amino acid residues.

 🧬  Processed 290 nucleic acid residues.

 ⚙️  Total residues processed: 1262.

 🕸️  Graph network construction is complete.

 📥  Graph and atom mapping saved to results/ncp601/network/graph_cutoff_5.json

 📈  Histogram of edge weights saved to results/ncp601/network/graph_cutoff_5_histogram.png

 🖥️  Processed graph for cutoff 5 in 0.61 seconds

 📥  Graph and atom mapping saved to results/ncp601/network/graph_cutoff_10.json

 📈  Histogram of edge weights saved to results/ncp601/network/graph_cutoff_10_histogram.png

 🖥️  Processed graph for cutoff 10 in 0.73 seconds

 ⏳  Until graphs construction: 634.15 s

 📐  Shortest paths computation completed in 9.67 seconds

 📥  Top 50 shortest paths with node and residue mapping written to results/ncp601/network/graph_cutoff_5_top_10_shortest_paths.txt

 📥  Top 5% nodes identified and saved as allosteric hotspots to results/ncp601/network/graph_cutoff_5_top_5_percent_nodes.txt 

 ⏳  Until network parameters computed: 680.28 s

 🧩  Leiden detected 15 communities with modularity 0.8054.

 🧩  Communities saved to results/ncp601/network/graph_cutoff_5_communities_leiden.txt

 🧩  Communities detected using Leiden algorithm saved to results/ncp601/network/graph_cutoff_5_communities_leiden.txt

 🧩  Cliques saved to results/ncp601/network/graph_cutoff_10_cliques.txt

 ⏳  Until communities and cliques detection: 680.71 s

 🧊  PyMOL script for communities saved to results/ncp601/network/graph_cutoff_5_communities.pml

 🧊  PyMOL script for graph attributes saved with prefix results/ncp601/network/graph_cutoff_5_graph

 🧊 PyMOL script to highlight top nodes saved to results/ncp601/network/graph_cutoff_5_top_5_percent.pml

 🧊 PyMOL script for top shortest paths saved to results/ncp601/network/graph_cutoff_5_top_paths.pml

 🧊  PyMOL script for cliques saved to results/ncp601/network/graph_cutoff_10_cliques.pml

 🖥️  PyMOL scripts generated.

 ⏳  User Time: 3705.90 seconds

 ⏳  System Time: 25.99 seconds

 ⏳  Wall Clock Time: 695.87 seconds

**** -------Normal Termination -------****
 
# **compass** outputs

The output directory specified by the user in the configuration file will store the results of all computations. They are organized as a mapping file with two sub-folders: matrices and network.

## Mapping file

The mapping file (mapping_file.txt) outlines the correspondence between the enumerations in the user-provided PDB file and the graph construction process. This ensures that the data used to build the communication network is traceable. Each line in the file corresponds to an atom from the provided PDB and contains the following information: atom index, atom name, residue name, residue index, a continuously assigned residue number, and the chain ID. The format is as follows:

```
Atom Index: 4, Atom Name: CA, Residue Name: ALA, Residue Index: 0, Residue Number: ALA1, Chain ID:
```

## Matrices directory

The matrices directory contains all the matrices used by **compass**, each provided in two formats: (i) a space-separated text file of floats (N x N dimension, where N represents the number of residues) and (ii) the corresponding heat map in .png format for visualization.

The stored matrices include the following:

- Non-bonded interactions matrix (**NONBOND**): This matrix contains the frequency (normalized to 1) of inter-residue non-bonded contacts along the specified trajectory(ies). A non-bonded contact between two residues is detected for a given frame if any pair of atoms from each residue is within the specified cutoff (non_bond_cut) in the configuration file.

- Salt bridges matrix (**SALTBRIDGES**): Same format as in NONBOND. A salt bridge between two residues is detected for a given frame if any pair of N and O atoms from each residue is within the specified cutoff (NO_cut) in the configuration file.

- Hydrogen bonds matrix (**HBONDS**): Same format as in NONBOND. For a given frame, a hydrogen bond between two residues is identified if there exists any pair of donor and acceptor atoms (considered heavy atoms: N, S, O by default) from each residue that meets the specified geometric criteria. Specifically, this means being within the defined donor-acceptor (DA_cut) and hydrogen-acceptor (HA_cut) distances, as well as satisfying the donor-hydrogen-acceptor angle (DHA_cut).

- Interaction frequency matrix (**INTERACTIONS**): This matrix represents the overall frequency (normalized to 1) of any interaction between residue pairs along the trajectory(ies).  

- Minimum distance between residue pairs (**MINDIST**): This matrix contains the minimum distance observed between any pair of atoms from each residue pair throughout the trajectory(ies). Hydrogen atoms were not taken into account.

- Communication propensity matrix (**COMMPROP**): This matrix is derived from the variance of the distances between the pairs of residues on the MD trajectory. We compute the communication propensity for each pair of residues as detailed in [this reference](). Then, the matrix is inversed and normalized to 1 (more communicating pairs have values close to 1).

- Generalized correlation matrix (**GC**): This matrix is calculated from MD trajectory data to capture non-linear dependencies between residues. We start by extracting the positions of the CA and C5' atoms across all trajectory frames. We compute the covariance matrix for each pair of residues and extract the mutual information matrix (**MI**), which is then transformed into a generalized correlation coefficient to better capture the complex interactions inherent in macromolecular complexes. This transformation involves using mutual information as an intermediary, ensuring that the resulting matrix reflects linear and non-linear correlations. The equations are provided in the [associated publication](https://doi.org/10.1021/acs.jctc.5c00445).

- Adjacency matrix (**ADJACENCY**): This matrix is constructed by integrating the generalized correlation matrix (GC), the interaction frequency matrix (INTERACTIONS), and the communication propensity matrix (COMMPROP). These were first flattened into a combined matrix of dimensions $N * 3N$, where $N$ represents the number of residues. Principal Component Analysis (PCA) was then applied to reduce the dimensionality of the combined matrix, retaining the top two principal components. Its transformation resulted in a reduced matrix of dimensions $N * 2$. Subsequently, the pairwise distances between the rows of this PCA-transformed matrix were calculated to generate a pairwise distance matrix of dimensions $N * N$. From this, a covariance matrix was computed, which captures the relationships between residue pairs. The decomposition of the eigenvalues was performed on the covariance matrix, and the two principal components (eigenvectors) corresponding to the largest eigenvalues were selected. These steps culminated in three $N * N$ matrices encapsulating key residue-residue relationships, forming the basis for the final adjacency matrix used in network analysis.

## Network directory

The network sub-folder contains several files designed to assist with the visualization and interpretation of the constructed communication network, helping to understand the network structure, identify key residues, and explore communication pathways. These files include various graph representations in the form of PyMOL sessions (`.pml` files), enabling 3D visualization of the network structure. The folder also includes several text files describing the graph properties, such as centrality measures, community assignments, and edge betweenness data. We illustrate each file with a nucleosome example described in the [associated publication](https://doi.org/10.1021/acs.jctc.5c00445). The `.pml` files load the system's structure themselves (a copy of the topology is inside the network directory), so they can be opened directly in PyMOL.

 - Network Overview
	- **`graph_cutoff_5.json`:** This JSON file provides the fundamental data representing the communication network at a cutoff of  $5\overset{\circ}{A}$. It contains nodes and edges defining the network's structure. This file serves as the base data for all subsequent analyses and visualizations.

-  Paths 
	-  **`graph_cutoff_5_graph_all.pml`:** This PyMOL session visualizes all the paths computed in the communication network. Open this file in PyMOL to obtain a 3D representation of the paths in the network, allowing you to explore the connections between residues (Figure 1A) interactively.
	
	- **`graph_cutoff_5_shortest_paths.txt`:** This file lists the shortest paths between all residue pairs. Each line represents a pair of residues and the shortest path connecting them.
	
	- **`graph_cutoff_5_alt_paths_<source>_<target>.txt` and `.pml`:** These files provide alternative paths between each source and target pair given in the configuration file (e.g. `graph_cutoff_5_alt_paths_29A_427A.txt`). The `.txt` file contains the raw data, while the `.pml` file offers a PyMOL visualization of these alternative routes, one coloured group per path (Figure 1C).
	
	- **`graph_cutoff_5_top_10_shortest_paths.txt`:** This file contains the top 10% shortest paths.
	
	- **`graph_cutoff_5_top_paths.pml`:** This PyMOL script visualizes the top-ranked communication pathways, clearly representing the most efficient communication routes within the network (Figure 1B). Each path is its own group (`path_1`, `path_2`, ...); type `hide_paths` in PyMOL and click on a path to see it alone, or `show_paths` to see them all again.

- Centrality Measures
	- **`graph_cutoff_5_centralities.txt`:** This file provides centrality measures for each residue (node). These measures (betweenness, closeness, and degree) quantify the importance of each residue within the network. High centrality values indicate that residues play crucial roles in communication.
	
	- **`graph_cutoff_5_edge_betweenness.txt`:** This file lists the edge betweenness for each edge in the network. High edge betweenness indicates an edge crucial for many shortest paths, highlighting important communication pathways.

- Community Detection 
	- **`graph_cutoff_5_communities_leiden.txt` and `graph_cutoff_5_communities.pml`:** These files describe the community structure of the network. The `.txt` file lists the community assignments for each residue, determined using the Leiden algorithm. The `.pml` file visualizes these communities in PyMOL, allowing for the identification of clusters of closely interacting residues (Figure 1D).

- Key Residues

	- **`graph_cutoff_5_top_5_percent_nodes.txt` and `graph_cutoff_5_top_5_percent.pml`:** These files identify and visualize the top 5% most important nodes (residues) in the network, and are also referred as allosteric hotspots. The `.txt` file lists these residues, while the `.pml` file provides a PyMOL visualization (Figure 1F).
	    
	- **`graph_cutoff_5_histogram.png`:** This histogram likely displays the distribution of a network property (e.g., degree centrality, path lengths). This visualization helps understand the overall characteristics of the network.

- Cliques 
- **`graph_cutoff_10.json`:** This JSON file contains the fundamental network data for the cutoff of $10 \overset{\circ}{A}$ . Similar to `graph_cutoff_5.json`, it defines the nodes (residues) and edges (interactions) forming cliques in this distance threshold. A clique is a fully connected subgraph representing a group of residues where each residue interacts directly with every other residue.
    
- **`graph_cutoff_10_cliques.pml`:** This PyMOL script visualizes the cliques detected within the network at the provided cutoff. Opening this file in PyMOL will allow for interactive exploration of these densely connected sub-networks.
    

**2. Clique Data and Network Properties (`graph_cutoff_10_cliques.txt`, `graph_cutoff_10_histogram.png`)**

- **`graph_cutoff_10_cliques.txt`:** This text file contains detailed information about the identified cliques. This might include the size of each clique (number of residues), the identities of the residues within each clique, and possibly other properties (Figure 1E).
    
- **`graph_cutoff_10_histogram.png`:** This histogram shows the distribution of cliques weights. This visualization helps understand the overall characteristics of the clique structure within the network.




![g66991](https://github.com/user-attachments/assets/cc78a0ba-cd5d-4d29-9da7-125f8bc3021e)
**Figure 1:**  *Visualizations provided by compass as PyMol session files (.pml). **(A)** All the paths computed in the communication network, **(B)** top-ranked communication pathways, **(C)** alternative to shortest paths between residue pairs, **(D)** community structure of the network, **(E)** identified cliques,  **(F)** top 5% most important nodes (residues) in the network, also referred as allosteric hotspots *

We can comprehensively understand the communication network by analyzing these files, identifying key regulatory residues, and interpreting the protein-DNA communication.
