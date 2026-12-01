# Phonon transport in antisite-substituted hexagonal boron nitride nanosheets: A molecular dynamics study

Man Zhou, Ting Liang, Bingyang Wu, Jiaju Liu, and Ping Zhang

**Published article:** Journal of Applied Physics, 128 (23), 234304 (2020). [DOI 10.1063/5.0025402](https://doi.org/10.1063/5.0025402).

**Version:** Reading notes for the [revised author manuscript (PDF)](manuscript.pdf). The PDF has the complete text, equations, figures, and references. Use the published article for formal citation.

## Research question

How do neighboring and random boron–nitrogen antisite substitutions change in-plane thermal conductivity and phonon transport in a hexagonal boron nitride nanosheet (hBNNS)?

## Simulation and phonon analysis

- The study uses nonequilibrium molecular dynamics (NEMD) in LAMMPS with the extep potential to describe interatomic interactions. A heat source and sink establish a temperature gradient. Equations (1) and (2) give the heat flux and the resulting thermal conductivity. [NEMD setup, pp. 2–4](manuscript.pdf#page=2)
- Neighboring substitution (NS) exchanges sites between adjacent boron and nitrogen atoms. Random substitution (RS) exchanges the sites of a randomly selected boron and nitrogen pair. [Defect geometries, Fig. 2, p. 5](manuscript.pdf#page=5)
- The phonon analysis uses dispersion curves, phonon density of states (PDOS), participation ratios (PR), normal-mode analysis (NMA), relaxation times, and mean free paths. The definitions and equations are in Sections 2.2–2.6 and at the start of p. 19. [Phonon analysis, pp. 5–8](manuscript.pdf#page=5) · [Mean free path, Eq. (15)](manuscript.pdf#page=19)

## Main findings

- Both antisite arrangements reduce the nanosheet's thermal conductivity. At the same defect concentration, random substitution generally produces a larger reduction. The revised manuscript reports that an areal defect concentration of about 0.2 nm⁻² can halve thermal conductivity. [Thermal conductivity versus concentration, Fig. 5, p. 11](manuscript.pdf#page=11)
- The authors associate the reduction at low defect concentrations with phonon localization. At higher concentrations, relaxation times continue to fall even as the participation ratios change little, which the authors attribute to phonon–defect scattering across modes. [Participation ratios, Fig. 7, p. 13](manuscript.pdf#page=13) · [Conclusion, pp. 19–20](manuscript.pdf#page=19)
- Random substitution preferentially reduces the contribution of phonons with long mean free paths. Neighboring substitution affects modes across a broader range of mean free paths. [Mean-free-path distributions, Fig. 10, p. 18](manuscript.pdf#page=18)

## Note on the revised manuscript

The pristine thermal conductivity is given as 471.58 ± 30 W/(m·K) in Section 3.2 and 487.90 ± 25 W/(m·K) in the conclusion of this manuscript. Consult the published article before quoting a value. [Section 3.2, p. 10](manuscript.pdf#page=10) · [Conclusion, p. 19](manuscript.pdf#page=19)
