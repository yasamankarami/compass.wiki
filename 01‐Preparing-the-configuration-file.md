As a command-line tool, **compass** requires only the path to a well-structured configuration file. Following, there is a detailed explanation on how to construct this file, section by section. Note that all sections and parameters are mandatory and checked before **compass** execution. In the example directory of the repository, you can find the [template](https://github.com/rglez/compass/blob/master/example/params_1kx5.cfg) of this file.


## [generals]

* **topology** < Path to the system's topology >

  _Acceptable Values:_ Valid path to the topology file. 

  _Description:_ Only one topology can be specified in the config file. The specified path can be absolute or relative to the config file. The format is inferred from the file extension. Acceptable formats are those inherited from MDTraj: `.pdb`, `pdb.gz`, `.h5`, `.lh5`, `.prmtop`, `.parm7`, `.prm7`, `.psf`, `.mol2`, `.hoomdxml`, `.gro`, `.arc`, `.hdf5` and `.gsd`. 



* **trajectory** < Paths to the system's trajectories >

  _Acceptable Values:_ Comma-separated list of valid paths to trajectory files. 

  _Description:_ One or several trajectories can be specified in the config file. The specified paths can be absolute or relative to the config file. The format is inferred from the file extensions. Acceptable formats are those inherited from MDTraj: `.inpcrd`, `.restrt`, `.rst7`, `.ncrst`, `.arc`, `.dcd`, `.dtr`, `.stk`, `.pdb.gz`, `.pdb`, `.gro`, `.hdf5`, `.h5`, `.lammpstrj`, `.lh5`, `.crd`, `.mdcrd`, `.ncdf`, `.netcdf`, `.nc`, `.cif`, `.pdbx`, `.trr`, `.xtc`, `.xyz.gz`, `.xyz`, `.gsd`, `.hoomdxml`, `.mol2`, `.xml`



output_dir = TestRun
n_cores=8
job_name = 1kx5


[non_bond]
non_bond_cut = 0.39


[salt_bridges]
NO_cut = 0.32


[hbonds]
DA_cut = 0.39
HA_cut = 0.25
DHA_cut = 90
heavy = S N O

[distance cutoffs]
Graph = 5
Cliques = 10

[paths]
find_path = False
sources = 569:  , 570:  , 571:  , 572:  , 1056:  , 1057:  , 1058:  , 1059: ,569:  , 570:  , 571:  , 572:  , 1056:  , 1057:  , 1058:  , 1059:
targets = 147:  , 147:  , 147:  , 147:  , 147:  , 147:  , 147:  , 147:  ,148:  , 148:  , 148:  , 148:  , 148:  , 148:  , 148:  , 148: