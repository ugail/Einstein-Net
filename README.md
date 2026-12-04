# Einstein-Net

Neural networks with Einstein's field equations built in.

Einstein-Net is a research programme on neural solvers for general relativity. The idea is
that a network should not be asked to learn what the equations already dictate. The output of a network can be  assembled so that it is within the  constraint manifold by construction. The training objectives are
coordinate-invariant, and every output comes with an estimate, and where possible a proof, of how
far it can be trusted. 

<img width="3389" height="2389" alt="Figure7" src="https://github.com/user-attachments/assets/80e8040a-08c4-43c9-bc3d-eb2ffaafc5b9" />



Sub-projects:

1. Single black holes with momentum and spin, error-bounded initial data

Einstein-Net: Modelling Black Holes using Error-Bounded Neural Networks

Notebook: Einstein\_Net\_Modelling\_Black\_Holes\_using\_Error-Bounded\_Neural\_Networks.ipynb


2. Error-Bounded Initial Data for Binary Black Holes

Einstein-Net: Error-Bounded Initial Data for Binary Black Holes

Notebook: einstein_net_binary_family_A.ipynb


## Reproducibility

Every paper folder contains the executed notebooks, the scripts that produced the trained weights
and the reference tables, the results they produced, the figures and the manuscript source. All
runs are deterministic from their seeds, and the commands are listed in that folder's README.

## Citing

H. Ugail, Einstein-Net: Error-Bounded Initial Data for Binary Black Holes, 2026, https://doi.org/10.48550/arXiv.2612.04383

H. Ugail, Einstein-Net: Modelling Black Holes using Error-Bounded Neural Networks, 2026, https://doi.org/10.21203/rs.3.rs-11776989/v1

H. Ugail, Einstein-Net: Error-Bounded Initial Data for Binary Black Holes, 2026, https://doi.org/10.21203/rs.3.rs-11914564/v1
   



## Licence

MIT

