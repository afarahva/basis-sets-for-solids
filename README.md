# A small database for basis sets for solids

This repo contains my ongoing database for basis sets for solids. By "for-solids", I mean Gaussian basis sets that are deliberately contracted to avoid large condition numbers in crystal solids. 

Currently, this database contains three basis set families, each with DZ, TZ, and QZ correlation-consistent basis sets in NWChem format (`*.dat`) along with their fitting sets and their fitting basis sets (`*-fit.dat`). 

Here is a table that outlines the basis set types. 

| Folder | Basis sets | Core | ECP | Elements |
|---|---|---|---|---|
| `gth-cc/` | GTH-cc-pVXZ | GTH-HF-Rev pp for every element | GTH-HF, PySCF `gth-hf-rev`, not in the files | H–Ar, As |
| `ccpv-s/` | cc-pVnZ-s | all-electron up to Ni, ECP from Cu | Stuttgart–Köln ECP10MDF for Cu–Se and ECP28MDF for Cd–Te, in the files | H, Li, B–F, Na–Cl, Ni, Cu–Te |
| `ccecp-s/` | ccECP cc-pVnZ-s | all-electron up to Ar, ECP from Ni | ccECP with 10 core electrons for Ni, Zn; 28 for Ga–Se, Cd; 46 for In–Te; in the files | H, Li, B–F, Na–Cl, Ni, Zn–Te (no Sn QZ) |

Using PySCF you can load a basis with `pyscf.gto.basis.parse_nwchem.load(file, element)` and an ECP with `pyscf.gto.basis.parse_nwchem_ecp.load(file, element)`.

## Sources

**gth-cc** — H.-Z. Ye and T. C. Berkelbach, J. Chem. Theory Comput. (2022), doi:10.1021/acs.jctc.1c01099. Files from https://github.com/hongzhouye/ccgto: `basis/gth-hf-rev/cc-pv{d,t,q}z-sc.dat` and `auxbasis/gth-hf-rev/normal/cc-pv{d,t,q}z-sc-fit.dat`, renamed. Use with PySCF's `gth-hf-rev`, which gives the small-core Li (q3), Be (q4), Na (q9) and Mg (q10) these sets are made for. Li, Na and As have no fitting set.

**ccpv-s** — H, B–F, Al–Cl: the cc-pVXZ-s of Yu and Ye, arXiv:2611.14768. The orbital sets are from its supporting information, and the fitting sets from https://github.com/hongzhouye/supporting_data, `2026/ccpvxz_solids/basis/auxbasis/all-e/` (commit 36e8b824, 2026-12-01). Li, Na, Mg, Ni and Cu–Te are our own sets and fits. The ECPs of Cu–Te are the Stuttgart–Köln small-core pseudopotentials of the cc-pVnZ-PP sets: D. Figgen et al., Chem. Phys. 311, 227 (2005) for Cu, Zn, Cd; B. Metz, H. Stoll and M. Dolg, J. Chem. Phys. 113, 2563 (2000) for Ga–As, In–Sb; K. A. Peterson et al., J. Chem. Phys. 119, 11113 (2003) for Se, Te.

**ccecp-s** — H–Ar are the all-electron sets of `ccpv-s/`. Ni and Zn–Te are our own sets and fits for the ccECP pseudopotentials (https://pseudopotentiallibrary.org), whose ECPs are included in the files.
