# A small database for basis sets for solids

This repo contains my ongoing database for basis sets for solids. By "for-solids", I mean Gaussian basis sets that are deliberately contracted to avoid large condition numbers in crystal solids. 

Currently, this database contains three basis set families, plus scalar-relativistic versions of our Ni sets, each with DZ, TZ, and QZ correlation-consistent basis sets in NWChem format (`*.dat`) along with their fitting basis sets (`*-fit.dat`). There is also a scalar-relativistic TZ family, x2call-s, for nine heavier elements. 

Here is a table that outlines the basis set types. 

| Folder | Basis sets | Core | Pseudopotential | Elements |
|---|---|---|---|---|
| `gthcc/` | GTH-cc-pVXZ | GTH-HF-Rev | GTH-HF, PySCF `gth-hf-rev`, not in the files | H–Ar, As |
| `ccpv-s/` | cc-pVnZ-s | all-e up to Ni, ECP from Cu | Stuttgart–Köln ECP10MDF for Cu–Se and ECP28MDF for Cd–Te, in the files | H, Li, B–F, Na–Cl, Ni, Cu–Te |
| `ccecp-s/` | ccECP cc-pVnZ-s | all-e up to Ar, ECP from Ni | ccECP-10 for Ni, Zn; ccECP-28 for Ga–Se, Cd; ccECP-46 for In–Te; in the files | H, Li, B–F, Na–Cl, Ni, Zn–Te (no Sn QZ) |
| `ccpvdk-s/` | cc-pVnZ-DK-s | all-e | none | Ni |
| `x2call-s/` | x2call-s, TZ only | all-e | none | Zn–Se, Cd, In, Sb, Te |

Using PySCF you can load a basis with `pyscf.gto.basis.parse_nwchem.load(file, element)` and an ECP with `pyscf.gto.basis.parse_nwchem_ecp.load(file, element)`.

## Sources

**gthcc** — H.-Z. Ye and T. C. Berkelbach, J. Chem. Theory Comput. (2022), doi:10.1021/acs.jctc.1c01099. Files from https://github.com/hongzhouye/ccgto: `basis/gth-hf-rev/cc-pv{d,t,q}z-sc.dat` and `auxbasis/gth-hf-rev/normal/cc-pv{d,t,q}z-sc-fit.dat`, renamed. Use with PySCF's `gth-hf-rev`, which gives the small-core Li (q3), Be (q4), Na (q9) and Mg (q10) these sets are made for. Li, Na and As have no fitting set.

**ccpv-s** — H, B–F, Al–Cl: the cc-pVXZ-s of Yu and Ye, arXiv:2611.14768. The orbital sets are from its supporting information, and the fitting sets from https://github.com/hongzhouye/supporting_data. Li, Na, Mg, Ni and Cu–Te are our own sets and fits. The ECPs of Cu–Te are the Stuttgart–Köln small-core pseudopotentials of the cc-pVnZ-PP sets [1,2,3] 

**ccecp-s** — H–Ar are the all-electron sets of `ccpv-s/`. Ni and Zn–Te are our own sets and fits for the ccECP pseudopotentials (https://pseudopotentiallibrary.org), whose ECPs are included in the files.

**ccpvdk-s** — Our Ni sets re-optimized from cc-pVnZ-DK with the spin-free X2C Hamiltonian, with their fits. Use them only with X2C.

**x2call-s** — Our Zn–Se, Cd, In, Sb and Te sets re-optimized with the spin-free X2C Hamiltonian from the all-electron x2c-TZVPall of P. Pollak and F. Weigend, J. Chem. Theory Comput. 13, 3696 (2017), as given by the Basis Set Exchange (version 0). With their fits: `x2c-tzvpall-s.dat` and `x2c-tzvpall-s-fit.dat`. TZ only. Use them only with X2C.

[1]= D. Figgen et al., Chem. Phys. 311, 227 (2005)
[2] = H. Stoll and M. Dolg, J. Chem. Phys. 113, 2563 (2000)
[3] = K. A. Peterson et al., J. Chem. Phys. 119, 11113 (2003) 
