This page details the configuration file used by **compass** to compute geometrical descriptors perform network analyses.


## <a name="general-parameters"></a>General Parameters

The `[generals]` section specifies the necessary paths to running the program.  

| Parameter    | Description                                                 | Data Type | Units     | Example                                                                    |
| ------------ | ----------------------------------------------------------- | --------- | --------- | -------------------------------------------------------------------------- |
| `topology`   | Path to the molecular topology file (e.g., PDB).            | String    | File Path | `/home/rglez/RoyHub/compass/data/MDs/nucleosome_full_2c/1kx5_dry.pdb`      |
| `trajectory` | Path to the molecular dynamics trajectory file (e.g., DCD). | String    | File Path | `/home/rglez/RoyHub/compass/data/MDs/nucleosome_full_2c/nuc-prot-trim.dcd` |
| `output_dir` | Directory for saving output files.                          | String    | Directory | `/home/rglez/RoyHub/compass/data/outputs/nucleosome_full_2c`               |
| `job_name`   | Name for the simulation job.                                | String    | -         | `nucleosome-full-2c`                                                       |

## <a name="non-bonded-interactions"></a>Non-Bonded Interactions

The `[non_bond]` section defines parameters for non-bonded interactions.

| Parameter         | Description                                                 | Data Type | Units      | Example |
|-------------------|-------------------------------------------------------------|------------|-------------|---------|
| `non_bond_cut`    | Distance cutoff (in nanometers) for declaring non-bonded contacts. | Float      | nm         | `0.39`   |

## <a name="salt-bridges-interactions"></a>Salt Bridges Interactions

The `[salt_bridges]` section specifies parameters for salt bridge detection.

| Parameter     | Description                                                | Data Type | Units      | Example |
|---------------|------------------------------------------------------------|------------|-------------|---------|
| `NO_cut`      | Distance cutoff (in nanometers) between Nitrogen and Oxygen atoms. | Float      | nm         | `0.32`   |

## <a name="hydrogen-bonds-interactions"></a>Hydrogen Bonds Interactions

The `[hbonds]` section defines parameters for hydrogen bond detection.

| Parameter     | Description                                                | Data Type | Units      | Example |
|---------------|------------------------------------------------------------|------------|-------------|---------|
| `DA_cut`      | Distance cutoff (in nanometers) between Donor and Acceptor atoms. | Float      | nm         | `0.39`   |
| `HA_cut`      | Distance cutoff (in nanometers) between Hydrogen and Acceptor atoms. | Float      | nm         | `0.25`   |
| `DHA_cut`     | Angle cutoff (in degrees) between Donor, Hydrogen, and Acceptor atoms. | Integer    | degrees    | `90`     |
| `heavy`       | List of heavy atoms considered as potential donors or acceptors. | String     | -          | `S N O`   |

## <a name="network-analysis"></a>Network Analysis

The `[network]` section specifies parameters related to the network analysis. (TO BE COMPLETED)