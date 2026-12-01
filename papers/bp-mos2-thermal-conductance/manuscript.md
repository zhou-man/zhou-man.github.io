# Interfacial thermal conductance of BP/MoS₂ van der Waals heterostructures: An insight from the phonon transport

Bingyang Wu^1^, Man Zhou^1^, Dajie Xu, Jiaju Liu, Rongjiang Tang^$\ast$^, and Ping Zhang^$\ast$^

School of Mechanical and Electrical Engineering, Guilin University of Electronic Technology, No. 1 Jinji Road, Guilin, Guangxi 541004, China

^$\ast$^Corresponding authors. E-mail addresses: tangrongjiang\@guet.edu.cn (R. Tang), pingzhang\@guet.edu.cn (P. Zhang).

^1^These authors contributed equally to this work.

**Version:** Submitted author manuscript. Markdown transcription from the author’s LaTeX. [Manuscript PDF](manuscript.pdf).

**Published article:** Surfaces and Interfaces, 32, 102119 (2022). [DOI 10.1016/j.surfin.2022.102119](https://doi.org/10.1016/j.surfin.2022.102119). Cite the published article using this DOI.

## Abstract

Recently, two-dimensional (2D) van der Waals (vdW) heterostructures have attracted a great deal of attention due to their outstanding properties and are considered an alternative for the next generation of microelectronic devices. The interfacial thermal transport properties of these heterostructures are of great importance for their practical applications. Herein, we investigate the effect of temperature and three different vacancy defects on the interfacial thermal conductance (ITC) of BP/MoS$_2$ vdW heterostructures by using molecular dynamics. The results show that its ITC increases by 167% when the temperature increases from 100 to 350 K. In addition, a strong dependence of the ITC on the concentration of the Mo vacancy defects is also found. In this study, phonon dispersion relations, phonon density of states, and phonon participation rates are used to analyze the physical mechanisms of interfacial thermal transport behavior. Interestingly, the Mo vacancy defects will cause the phonon density of states to shift towards lower frequencies, and the number of low-frequency phonons will increase with increasing defect concentration. In particular, the Mo vacancy defects will lead to phonon non-localization features in the low-frequency range of 4--6 THz, which is significantly different from the phonon participation rate of the system with the introduction of the S vacancy defects and the double S vacancy defects. These findings could provide theoretical support for thermal conductance manipulation of devices based on BP/ MoS$_2$ vdW heterostructures.

**Keywords:** Van der Waals heterostructures, Interfacial thermal conductance, Vacancy defects, Phonon transport, Molecular dynamics

## Introduction

Two-dimensional (2D) materials with interesting properties in terms of mechanical [1, 2, 3], electronic [4], and thermal properties [5, 6, 7, 8] promise to be the next generation of alternatives for nano-electrical devices and are currently receiving extensive research attention. Black Phosphene (BP), a monolayer of black phosphorus, is a typical p-type semiconductor with a $\sim$0.3 eV direct bandgap [9], which is a unique anisotropic hinge-like structure [10]. BP has high carrier mobility which can reach 1000cm$^2$V$^{-1}$s$^{-1}$ at room temperature [11], offering the possibility of applications in nanoelectronics and optoelectronics. Molybdenum disulfide (MoS$_2$), a sandwich structure, has an intrinsic large bandgap and tunable Seebeck coefficient, making it a rising star in the fields of electronics, optoelectronics, and thermoelectronics [8, 12, 13, 14].

Owing to the outstanding physical properties of BP and MoS$_2$ and the development of synthetic technology, the van der Waals (vdW) heterostructures formed by the synthesis of BP and MoS$_2$ exhibit very significant physical properties. Several studies have shown the excellent performance of BP/MoS$_2$ vdW heterostructures in optoelectronic devices, field-effect transistors, solar cells, and electrochemical. For example, Ye et al. [15] reported Near-Infrared photodetector based on MoS$_2$/BP vdW heterostructures shows its photo-responsivity of 153.4mAW$^{-1}$, which both a few orders of magnitude better than the reported of values of black phosphorus of phototransistor. Deng et al. [16] reported a p-n diode based on the BP/MoS$_2$ vdW heterostructures with strong gate tunable current rectification characteristics. Liang et al. [17] reported a scalable MoS$_2$/BP heterostructures with high catalytic activity is built an in-situ formation of MoS$_2$ on electrochemical exfoliated BP with high yield. With the high integration of electronic devices, heat dissipation has become a key issue in integrated circuits [18, 19]. To promote the widespread practical application of BP/MoS$_2$ vdW heterostructures in nano-electrical devices and optoelectronic devices, it is necessary to investigate the thermal conduction behavior of the heterostructure at the nanoscale. However, thermal conduction in BP/MoS$_2$ vdW heterostructures has been less studied, and models of the similar structures have mainly focused on in-plane thermal transport behavior [20, 21, 22, 23]. In addition, understanding thermal transport of the interface is becoming increasingly important in practical applications with the scaling down of electrical devices [24]. Therefore, a systematic study of the thermal conduction of the BP/MoS$_2$ vdW heterostructures is essential for its practical application.

The increase in temperature makes the lattice vibrations more intense and has a significant impact on the heat transport behavior [25]. Moreover, lattice defects will exist during the synthesis of the lattice, where point defects have a great impact on the in-plane heat transport of 2D materials [26, 27, 28]. Previous studies have shown that a 0.5% Mo vacancy defect concentration will reduce the in-plane thermal conductivity of MoS$_2$ by 60% [29], but the effect of different vacancy defects types on interfacial thermal conductance (ITC) has been less explored. In this work, the thermal transport behavior of BP/MoS$_2$ vdW heterostructures at the nanoscale will be investigated by simulating fast pump-probe through molecular dynamics methods. Firstly, the ITC of the BP/MoS$_2$ vdW heterostructures at different temperatures was studied. Then, the effect of different vacancy defect types and defect concentrations on the ITC of the BP/MoS$_2$ vdW heterostructures was investigated. Finally, the underlying physical mechanism of thermal transport between interfaces will be analyzed by phonon dispersion curves, phonon density of states, and phonon participation rates.

## Modeling and methods

Molecular dynamics (MD) simulation has been widely used to explore the thermal transport behavior in nano-materials. In this study, the large-scale atomic/molecular massively parallel simulator (LAMMPS) package is adopted in all MD simulations. The ITC of the heterostructures is calculated by the fast pump-probe method, which is simulated by using MD method. The parameters of the SW potential optimized by Jiang [30]. The 12--6 Lennard-Jones (LJ) potential is adopted to describe the interlayer vdW interaction between BP and MoS$_2$:

$$
V_r = 4\chi\varepsilon\left[\left(\frac{\sigma}{r_{ij}}\right)^{12}
        - \left(\frac{\sigma}{r_{ij}}\right)^{6}\right]\tag{1}
$$

 where $\varepsilon$ denotes the energy parameter, $\sigma$ is the distance parameter, $r$ represents the interatomic distance. The default value of $\chi$ is 1, which denotes interfacial bonding strength. The L-J parameters are calculated by the universal force field (UFF) model of Rappe et al. [31], the values of $\varepsilon$ and $\sigma$ are listed in Table 1. The value of the cutoff distance is set to 10 Å.

**Table 1.** Values of $\varepsilon$ and $\sigma$ in the 12--6 LJ potential.

| Atom 1 | Atom 2 | $\varepsilon$ (meV) | $\sigma$ (Å) |
|:-------|:-------|:-------------------:|:------------:|
| Mo     | P      |        5.677        |    3.206     |
| S      | P      |       12.536        |    3.644     |

The BP/MoS$_2$ vdW heterostructures are stacked as shown in Fig. 1. The dimensions of BP/ MoS$_2$ heterostructures in x-axis (zigzag direction) and y-axis (armchair direction) are $w = 50.34$ Å and $l = 220.01$ Å, respectively. The interlayer distance $d$ is set to 0.35 nm, and $d$ is automatically optimized to a reasonable range of values after the simulation is balanced. The model contains 6840 atoms (3000 P atoms, 1280 Mo atoms, 2560 S atoms).

**Figure 1.** The model of BP/MoS$_2$ vdW heterostructures. (a) Vertical view of the model. (b) Side view of the model. [View figure in PDF](manuscript.pdf#page=5).

The ITC of BP/MoS$_2$ vdW heterostructures was obtained by fast pump-probe method. The method is similar to the experimental principle of the transient heat reflection technique (Fig. 2) and has been successfully applied to the study of ITC in some vdW heterostructures, such as graphene/silicon [32], graphene/h-BN [33], MoS$_2$/MoSe$_2$ [8] etc. During the simulation, periodic boundary conditions are imposed in the x and y directions and the timestep is set to 0.5 fs. The specific process of simulation comprises the following steps: After energy minimization, the system is equilibrated under the NVT ensemble at a given temperature for 100 ps. Then the system is switched to the NVE ensemble for 100 ps to maintain energy conservation. Afterward, The MoS$_2$ layer is heated to a certain temperature within 50 fs, while the temperature of the BP layer remains constant, thus creating a temperature difference between the two layers. Finally, the energy of MoS$_2$ and the temperature of BP and MoS$_2$ are recorded at each timestep during the next 1 ns. Fig. 3a shows that the temperature of the MoS$_2$ continues dropping and the temperature of BP continues rising, eventually reaching the same temperature and remaining stable. The ITC of the heterostructure can be calculated according to the following equation:

$$
\frac{\partial E_G}{\partial t} = -A\cdot\Delta T\cdot G\tag{2}
$$



$$
E_G = -A\cdot G\int \Delta T dt + E_0\tag{3}
$$

 Where parameter $A$ is the area in the XY plane, $\Delta T$ is the temperature difference, Fig. 3b shows the integral relationship between the applied transient energy and the temperature of the upper and lower layers, which is linear. The ratio of the slope of the line to $A$ is the value of the ITC.

**Figure 2.** The model of the fast pump-probe method. [View figure in PDF](manuscript.pdf#page=6).

**Figure 3.** (a)The temperature variation of the MoS$_2$ layer and BP layer. (b) The energy of MoS$_2$ as a function of the temperature difference integral between BP and MoS$_2$. [View figure in PDF](manuscript.pdf#page=6).

The phonon density of states (PDOS) is an effective and simple method for characterizing phonon activity in materials, which is calculated from the Fourier transform of the velocity autocorrelation function (VACF) of all atoms in the system [34]. The formula is as follows:

$$
PDOS(\omega) = \frac{1}{\sqrt{2\pi}}\int_{0}^{\tau} e^{i\omega t}
  \sum_{j=1}^{N}\frac{v_j(t)\cdot v_j(0)}{v_j(0)\cdot v_j(0)}\,dt\tag{4}
$$

 where $\omega$ is the phonon frequency, $v_j(t)$ is the velocity vector of the atom $j$ at the moment $t$, $N$ denotes the number of atoms in the system, the angular bracket indicates the ensemble average, and $\tau$ is the correlation time used to calculate the PDOS. In our research, $\tau$ is set to 2.5 ps to ensure that VACF is independent of time. The PDOS used in the paper has been normalized.

The phonon participation rate (PR) is a valid way to show the degree of phonon localization. In this paper, we will use the PR method to investigate the interfacial thermal transport properties. The PR can be further calculated using PDOS [35, 36], which is calculated as follows:

$$
PR(\omega) = \frac{1}{N}
  \frac{\sum_{i}PDOS_i(\omega^{2})^{2}}{\sum_{i}PDOS_i(\omega)^{4}}\tag{5}
$$

 Where $N$ is the total number of atoms, $\omega$ is the frequency, and $PDOS_i(\omega)$ is the PDOS of atom $i$ at relevant frequency. The PR provides detailed information on the localization of each phonon mode. $O(1/N)$ and $O(1)$ can be used to denote localization and non-localization, respectively.

## Results and discussion

### Effect of temperature

The effect of temperature on the ITC of BP/MoS$_2$ vdW heterostructures is investigated in this paper from 100 to 350 K (When the temperature exceeds 350 K, the energy of the system becomes unstable), as shown in Fig. 4. This temperature is the temperature of the system after relaxation equilibrium applying 50 fs heat pulse. At room temperature, the ITC was calculated to be 5.572MW/m$^2$, which is in the same order of magnitude as other 2D heterostructures. Some common ITCs of 2D heterostructures calculated by MD simulations and experimentally measured are listed in Table 2. However, it can be seen from Table 2 that the ITC of Graphene/hBN vdW heterostructures calculated by the MD method differs considerably. The reason for this phenomenon is due to the different experimental measurements (transient and steady-state measurements) simulated using MD method. Fig. 4 shows that the value of ITC increases with the increasing temperature. As the temperature increases from 100 to 350 K, the value of the ITC increases by 167%, which shows a positive correlation between ITC and temperature.

**Figure 4.** The value variation of ITC with the temperature. [View figure in PDF](manuscript.pdf#page=8).

**Table 2.** Summary of the value of ITC for some common 2D vdW heterostructures at room temperature.

| Materials         | ITC (MW/m$^2$K) | Method | Ref.                       |
|:------------------|:----------------|:------:|:---------------------------|
| MoS$_2$/hBN       | 16.949          | Roman  | [37] |
| Graphene/hBN      | 7.407           | Roman  | [38] |
| MoS$_2$/WSe$_2$   | 9.090           | Roman  | [39] |
| Graphene/MoS$_2$  | 12.048          | Roman  | [39] |
| Graphene/hBN      | 4.762           |   MD   | [33] |
| Graphene/BP       | 11.904          |   MD   | [40] |
| MoS$_2$/MoSe$_2$  | 2.949           |   MD   | [8]  |
| BP/hBN            | 11.628          |   MD   | [41] |
| Graphene/Silicene | 11.768          |   MD   | [42] |
| Graphene/hBN      | 300             |   MD   | [43] |
| BP/MoS$_2$        | 5.572           |   MD   | This work                  |

To further analyze the effect of temperature differences on the interfacial thermal transport properties of BP/MoS$_2$ vdW heterostructures from the perspective of phonon thermal transport. Phonon dispersion curves (PDC) of freestanding BP and freestanding MoS$_2$ will be calculated using GULP software with lattice dynamics as the core theory, which is the theoretical basis of the following PDOS and PR analysis, as shown in Fig. 5.

**Figure 5.** Phonon dispersion curves of BP and MoS$_2$ along highly symmetric paths in the Brillouin zone, including (a) BP phonon dispersion curve, the lattice type of BP is simple cubic and the high symmetry path is $\Gamma$ $-$X $-$S $-$Y $-$ $\Gamma$, (b) MoS$_2$ phonon dispersion curve, the lattice type of MoS$_2$ is hexagonal and the high symmetry path is $\Gamma$ $-$M $-$K $-$ $\Gamma$. [View figure in PDF](manuscript.pdf#page=9).

To gain insight into the effect of temperature on phonon thermal transport, the PDOS of the BP and MoS$_2$ in heterostructures at temperatures of 100 and 350 K were calculated, as shown in Fig 6. The PDOS can be divided by PDC as follows, the right side of the energy band of the BP and MoS$_2$ is the optical branch. For MoS$_2$, the left side of the energy band is all acoustic branches. For BP, the left side of the energy band contains both acoustic and optical branches, and the acoustic and optical branches appear to overlap. From the PDC, it is known that the phonon group velocity of the acoustic branch is very large and plays a decisive role in the heat conduction behavior, while the optical branch has little influence. As the temperature increases from 100 to 350 K, the optical and acoustic branches of BP and MoS$_2$ are shifted to the left and concentrated towards the lower frequency direction by the PDOS of BP and MoS$_2$, and the low-frequency phonon mode is enhanced. Previous studies have shown that the transmittance of low-frequency phonons tends to be higher [44]. This is because low-frequency phonons have longer wavelengths and stronger phonon mode coupling at the interface compared to high-frequency phonons. Therefore, low-frequency phonons are more likely to propagate through the interface and have a greater influence on the ITC of the heterostructure, which leads to a temperature dependence of ITC.

**Figure 6.** The PDOS was calculated at 100 and 350 K (a)BP in BP/MoS$_2$ vdW heterostructures, (b)MoS$_2$ in BP/MoS$_2$ vdW heterostructures. The inset in the PDOS is an enlarged display of the frequency range 6--7 THz and 12--13 THz. [View figure in PDF](manuscript.pdf#page=10).

### Effect of defects

In this paper, the effect of three vacancy defects on the ITC at room temperature was calculated, and the defect concentration as a variable was also studied. Vacancy defects include Mo-vacancy ($V_{\mathrm{Mo}}$), S-vacancy ($V_{\mathrm{S}}$), and double S-vacancy ($V_{\mathrm{DS}}$), as shown in the Fig. 7. Defect concentration is defined as the ratio of the deleted atoms to the total number of atoms in the system. It is shown in Fig. 8 that the $V_{\mathrm{Mo}}$ defect has the greatest effect on the ITC of the BP/MoS$_2$ vdW heterostructures compared to the introduction of $V_{\mathrm{S}}$ and $V_{\mathrm{DS}}$ defects in the system. The ITC value is 6.592 MW/m$^2$K when 0.5% $V_{\mathrm{Mo}}$ defect concentration is present in the system, while the effect of 0.5% $V_{\mathrm{S}}$ and $V_{\mathrm{DS}}$ defects on the ITC of the heterostructure is minor. The defect concentration of $V_{\mathrm{Mo}}$ defects increased from 0.0 to 2.5%, and the ITC increased by 57.9%, with a significant dependence on the defect concentration. The effect of $V_{\mathrm{S}}$ and $V_{\mathrm{DS}}$ defects on the ITC of the heterostructure is slight, and the increase in defect concentration does not increase the value of ITC substantially.

**Figure 7.** Schematic representations of perfect and defective monolayer MoS$_2$ including (a)Pristine, (b)$V_{\mathrm{Mo}}$, (c)$V_{\mathrm{DS}}$, (d)$V_{\mathrm{S}}$. [View figure in PDF](manuscript.pdf#page=11).

**Figure 8.** The value variation of ITC with defect concentration for three different vacancy defects. [View figure in PDF](manuscript.pdf#page=12).

To deeply understand the effects of three vacancy defects types on the ITC of the heterostructure from the perspective of phonon thermal transport. The PDOS was calculated for MoS$_2$ containing three vacancy defects with defect concentrations ranging from 0.0 to 2.5%. It is observed from the Fig. 9 that when $V_{\mathrm{S}}$ and $V_{\mathrm{DS}}$ defects are present in the system, no differential change is found with increasing vacancy defect concentration. As shown by previous studies [44], low-frequency phonons tend to have greater transmittance and propagate more easily through the interface. Thus, the change of the associated PDOS explains the insensitivity of ITC for $V_{\mathrm{S}}$ and $V_{\mathrm{DS}}$ defects. However, when $V_{\mathrm{Mo}}$ defects are introduced into the system, it can be seen from the PDOS that the overall PDOS shifts significantly upward in the low frequency range from 1.0 to 4.0 THz as the defect concentration increases, and its low-frequency phonon mode is enhanced substantially, which leads to more low-frequency phonon propagate through the interface. This phenomenon further explains the dependence of the ITC of the heterostructure on the $V_{\mathrm{Mo}}$ defects concentration.

**Figure 9.** The PDOS was calculated for different vacancy defects with defect concentrations ranging from 0.0 to 2.5%, including(a)$V_{\mathrm{Mo}}$, (b)$V_{\mathrm{S}}$, (c)$V_{\mathrm{DS}}$. The inset in the PDOS is an enlarged display of the frequency range 1.0--3.5 THz and 12--13 THz. [View figure in PDF](manuscript.pdf#page=14).

To further investigate the effect of three vacancy defects on phonon activity in the BP/MoS$_2$ vdW heterostructures. The PR was calculated for MoS$_2$ containing three vacancy defects with defect concentrations ranging from 0.0 to 2.5%. In addition, to demonstrate more clearly the changes in phonon localization, PR images are drawn for 0.5 and 2.5% vacancy defect concentrations. As can be seen from the Fig. 10, for $V_{\mathrm{S}}$ and $V_{\mathrm{DS}}$ defects, the PR of monolayer MoS$_2$ in the heterostructures decreases overall as the defect concentration increases. When there are $V_{\mathrm{S}}$ defects in the system, it shows a strong degree of localization in the low-frequency range from 0 to 3.5 THz, and for $V_{\mathrm{DS}}$ defects, it also shows a significant degree of localization enhancement in the low-frequency range from 0 to 3 THz. Furthermore, whether in the 0--7 THz acoustic branch range or the 8--15 THz optical branch range, the overall PR caused by both vacancy defects decreases with increasing defect concentration, similar to previous studies on the change of PR in the presence of defects in-plane heterostructures, and no special interesting phenomena appear. However, when $V_{\mathrm{Mo}}$ defects exist in the system, it is surprising to find that the low-frequency range from 4 to 6 THz exhibits the characteristics of non-localization, the degree of non-localization increases significantly, the number of non-localized phonon modes increases, the number of low-frequency phonons propagating through the interface increases, and its ITC increases, leading to defect-dependent ITC. The variation of low frequency from 4 to 6 THz is responsible for the more sensitive effect of the $V_{\mathrm{Mo}}$ defects on the ITC compared to $V_{\mathrm{S}}$ and $V_{\mathrm{DS}}$ defects. Combined with the PDC of monolayer MoS$_2$, it is known that the ZA phonon branch is flatter in the low frequency range of 4--6 THz, the phonon modes are more concentrated in this frequency range, and the ZA phonon branch contributes more to the interfacial thermal transport behavior in the low-frequency range.

**Figure 10.** The PRs were calculated for different vacancy defect, including (a)$V_{\mathrm{Mo}}$ with defect concentrations ranging from 0.0 to 2.5%, (b)$V_{\mathrm{S}}$ with defect concentrations ranging from 0.0 to 2.5%, (c)$V_{\mathrm{DS}}$ with defect concentrations ranging from 0.0 to 2.5%. The inset in the PRs is an enlarged display of the frequency range 2.5--6.0 THz. [View figure in PDF](manuscript.pdf#page=16).

## Conclusions

The interfacial heat transfer properties of BP/MoS$_2$ vdW heterostructures were investigated by MD simulations. The predicted value of ITC for the original BP/MoS$_2$ vdW heterostructures is 5.572MW/m$^2$K at room temperature. Vacancy defects and system temperature can affect the ITC of BP/MoS$_2$ vdW heterostructures. The value of the ITC increases to 167% when the temperature was varied from 100 to 350 K. This is mainly due to the enhancement of the low-frequency phonon modes caused by the increase in temperature. When $V_{\mathrm{S}}$ and $V_{\mathrm{DS}}$ defects are present in the system, the value of the ITC changes only slightly with increasing defect concentration compared to the original heterostructures. However, the $V_{\mathrm{Mo}}$ defects have the greatest effect on the ITC, which increases by 54% at a $V_{\mathrm{Mo}}$ defect concentration of 2.5%. The PDOS diagram for the supporting MoS$_2$ shows that these changes are due to the enhanced low-frequency phonon modes and increased phonon transmission when $V_{\mathrm{Mo}}$ defects are present in the system, putting more phonons through the interface. In addition, the PR diagram demonstrates that the $V_{\mathrm{Mo}}$ defect will lead to phonon non-localization features in the frequency range of 4$\sim$6 THz. This work is helpful to understand the interface thermal behavior of the BP/MoS$_2$ vdW heterostructures and provides meaningful theoretical guidance for the design of microelectronic devices based on these heterostructures.

## CRediT authorship contribution statement

Bingyang Wu: Conceptualization, Methodology, Software, Validation, Writing -- original draft. Man Zhou: Investigation, Software, Data curation, Writing -- review & editing. Dajie Xu: Visualization, Investigation, Data curation. Jiaju Liu: Investigation, Data curation. Rongjiang Tang: Resources, Project administration. Ping Zhang: Project administration, Supervision, Funding acquisition.

## Declaration of Competing Interest

The authors declare the following financial interests/personal relationships which may be considered as potential competing interests Ping Zhang reports financial support was provided by National Natural Science Foundation of China. Ping Zhang reports financial support was provided by Guangxi Natural Science Foundation.

## Acknowledgments

The author(s) disclosed receipt of the following financial support for the research, authorship, and/or publication of this article: The authors acknowledge the financial support provided by National Natural Science Foundation of China (Grant No. 52076048), Guangxi Natural Science Foundation (Grant No. 2019GXNSFFA245003), the Innovation Project of GUET Graduate Education (2021YCXS010), and the Innovation Project of GUET Graduate Education (2020YCXS006).

## References

1.  C. Lee, X. Wei, W. Kysar Jeffrey, J. Hone, Measurement of the elastic properties and intrinsic strength of monolayer graphene, Science 321 (2008) 385--388, <https://doi.org/10.1126/science.1157996>.

2.  S. Bertolazzi, J. Brivio, A. Kis, Stretching and breaking of ultrathin MoS$_2$, ACS Nano 5 (2011) 9703--9709, <https://doi.org/10.1021/nn203879f>.

3.  A. Falin, Q. Cai, E.J.G. Santos, D. Scullion, D. Qian, R. Zhang, Z. Yang, S. Huang, K. Watanabe, T. Taniguchi, M.R. Barnett, Y. Chen, R.S. Ruoff, L.H. Li, Mechanical properties of atomically thin boron nitride and the role of interlayer interactions, Nat. Commun. 8 (2017) 15815, <https://doi.org/10.1038/ncomms15815>.

4.  B. Desai Sujay, R. Madhvapathy Surabhi, B. Sachid Angada, P. Llinas Juan, Q. Wang, H. Ahn Geun, G. Pitner, J. Kim Moon, J. Bokor, C. Hu, H.S.P. Wong, A. Javey, MoS$_2$ transistors with 1-nanometer gate lengths, Science 354 (2016) 99--102, <https://doi.org/10.1126/science.aah4698>.

5.  Y. Hong, D. Han, B. Hou, X. Wang, J. Zhang, High-throughput computations of cross-plane thermal conductivity in multilayer stanene, Int. J. Heat Mass Transf. 171 (2021), 121073. <https://www.sciencedirect.com/science/article/pii/S0017931021001769>.

6.  M. Zhang, G.H. Tang, Y.F. Li, B. Fu, X.Y. Wang, Phonon thermal properties of heterobilayers with a molecular dynamics study, Int. J. Thermophys. 41 (2020) 57, <https://doi.org/10.1007/s10765-020-02627-6>.

7.  J. Ma, W. Li, X. Luo, Ballistic thermal transport in monolayer transition-metal dichalcogenides: role of atomic mass, Appl. Phys. Lett. 108 (2016), 082102, <https://doi.org/10.1063/1.4942451>.

8.  J. Zhang, Y. Hong, X. Wang, Y. Yue, D. Xie, J. Jiang, Y. Xiong, P. Li, Phonon thermal properties of transition-metal dichalcogenides MoS$_2$ and MoSe$_2$ heterostructure, J. Phys. Chem. C 121 (2017) 10336--10344, <https://doi.org/10.1021/acs.jpcc.7b02547>.

9.  H. Liu, A.T. Neal, Z. Zhu, Z. Luo, X. Xu, D. Tománek, P.D. Ye, Phosphorene: an unexplored 2D semiconductor with a high hole mobility, ACS Nano 8 (2014) 4033--4041, <https://doi.org/10.1021/nn501226z>.

10. G. Qin, Q.B. Yan, Z. Qin, S.Y. Yue, H.J. Cui, Q.R. Zheng, G. Su, Hinge-like structure induced unusual properties of black phosphorus and new strategies to improve the thermoelectric performance, Sci. Rep. 4 (2014) 6946, <https://doi.org/10.1038/srep06946>.

11. L. Li, Y. Yu, G.J. Ye, Q. Ge, X. Ou, H. Wu, D. Feng, X.H. Chen, Y. Zhang, Black phosphorus field-effect transistors, Nat. Nanotechnol. 9 (2014) 372--377, <https://doi.org/10.1038/nnano.2014.35>.

12. X. Chen, A.R. McDonald, Functionalization of two-dimensional transition-metal dichalcogenides, Adv. Mater. 28 (2016) 5738--5746, <https://doi.org/10.1002/adma.201505345>.

13. A.V. Agrawal, R. Kumar, S. Venkatesan, A. Zakhidov, Z. Zhu, J. Bao, M. Kumar, M. Kumar, Fast detection and low power hydrogen sensor using edge-oriented vertically aligned 3-D network of MoS$_2$ flakes at room temperature, Appl. Phys. Lett. 111 (2017), 093102, <https://doi.org/10.1063/1.5000825>.

14. J. An, X. Zhao, Y. Zhang, M. Liu, J. Yuan, X. Sun, Z. Zhang, B. Wang, S. Li, D. Li, Perspectives of 2D materials for optoelectronic integration, Adv. Funct. Mater. (2022), 2110119, <https://doi.org/10.1002/adfm.202110119>.

15. L. Ye, H. Li, Z. Chen, J. Xu, Near-infrared photodetector based on MoS$_2$/black phosphorus heterojunction, ACS Photonics 3 (2016) 692--699, <https://doi.org/10.1021/acsphotonics.6b00079>.

16. Y. Deng, Z. Luo, N.J. Conrad, H. Liu, Y. Gong, S. Najmaei, P.M. Ajayan, J. Lou, X. Xu, P.D. Ye, Black phosphorus--monolayer MoS$_2$ van der Waals heterojunction p--n diode, ACS Nano 8 (2014) 8292--8299, <https://doi.org/10.1021/nn5027388>.

17. T. Liang, Y. Liu, Y. Cheng, F. Ma, Z. Dai, Scalable synthesis of a MoS$_2$/black phosphorus heterostructure for pH-universal hydrogen evolution catalysis, ChemCatChem 12 (2020) 2840--2848, <https://doi.org/10.1002/cctc.202000139>.

18. A.M. Marconnet, M.A. Panzer, K.E. Goodson, Thermal conduction phenomena in carbon nanotubes and related nanostructured materials, Rev. Mod. Phys. 85 (2013) 1295--1326, <https://doi.org/10.1103/RevModPhys.85.1295>.

19. N.G. Dou, R.A. Jagt, C.M. Portela, J.R. Greer, A.J. Minnich, Ultralow thermal conductivity and mechanical resilience of architected nanolatticess, Nano Lett. 18 (2018) 4755--4761, <https://doi.org/10.1021/acs.nanolett.8b01191>.

20. B. Liu, F. Meng, C.D. Reddy, J.A. Baimova, N. Srikanth, S.V. Dmitriev, K. Zhou, Thermal transport in a graphene--MoS$_2$ bilayer heterostructure: a molecular dynamics study, RSC Adv. 5 (2015) 29193--29200, <https://doi.org/10.1039/C4RA16891G>.

21. F. Liu, R. Zou, N. Hu, H. Ning, C. Yan, Y. Liu, L. Wu, F. Mo, S. Fu, Enhancement of thermal energy transport across the graphene/h-BN heterostructure interface, Nanoscale 11 (2019) 4067--4072, <https://doi.org/10.1039/C8NR10468A>.

22. X. Zheng, C.Y. Zhao, X. Gu, Thermal conductivity of MoS$_2$/MoSe$_2$ heterostructures: the role of lattice mismatch, interlayer rotation and species intermixing, Int. J. Heat Mass Transf. 143 (2019), 118583. <https://www.sciencedirect.com/science/article/pii/S0017931019323312>.

23. X. Wu, Q. Han, Semidefective graphene/h-BN in-plane heterostructures: enhancing interface thermal conductance by topological defects, J. Phys. Chem. C 125 (2021) 2748--2760, <https://doi.org/10.1021/acs.jpcc.0c10387>.

24. A. Rajabpour, Z. Fan, S.M. Vaez Allaei, Inter-layer and intra-layer heat transfer in bilayer/monolayer graphene van der Waals heterostructure: is there a Kapitza resistance analogous? Appl. Phys. Lett. 112 (2018), 233104 <https://doi.org/10.1063/1.5025604>.

25. T. Nihira, T. Iwata, Temperature dependence of lattice vibrations and analysis of the specific heat of graphite, Phys. Rev. B 68 (2003), 134305, <https://doi.org/10.1103/PhysRevB.68.134305>.

26. J.W. Jiang, H.S. Park, T. Rabczuk, Molecular dynamics simulations of single-layer molybdenum disulphide (MoS$_2$): stillinger-Weber parametrization, mechanical properties, and thermal conductivity, J. Appl. Phys. 114 (2013), 064307, <https://doi.org/10.1063/1.4818414>.

27. D. Chen, H. Chen, S. Hu, H. Guo, S.W. Sharshir, M. An, W. Ma, X. Zhang, Influence of atomic-scale defect on thermal conductivity of single-layer MoS$_2$ sheet, J. Alloys Compd. 831 (2020), 154875. <https://www.sciencedirect.com/science/article/pii/S092583882031238X>.

28. M. Zhou, T. Liang, B. Wu, J. Liu, P. Zhang, Phonon transport in antisite-substituted hexagonal boron nitride nanosheets: a molecular dynamics study, J. Appl. Phys. 128 (2020), 234304, <https://doi.org/10.1063/5.0025402>.

29. Z. Ding, Q.X. Pei, J.W. Jiang, Y.W. Zhang, Manipulating the thermal conductivity of monolayer MoS$_2$ via lattice defect and strain engineering, J. Phys. Chem. C 119 (2015) 16358--16365, <https://doi.org/10.1021/acs.jpcc.5b03607>.

30. J.W. Jiang, Parametrization of Stillinger--Weber potential based on valence force field model: application to single-layer MoS$_2$and black phosphorus, Nanotechnology 26 (2015), 315706, <https://doi.org/10.1088/0957-4484/26/31/315706>.

31. A.K. Rappe, C.J. Casewit, K.S. Colwell, W.A. Goddard, W.M. Skiff, UFF, a full periodic table force field for molecular mechanics and molecular dynamics simulations, J. Am. Chem. Soc. 114 (1992) 10024--10035, <https://doi.org/10.1021/ja00051a040>.

32. J. Zhang, Y. Wang, X. Wang, Rough contact is not always bad for interfacial energy coupling, Nanoscale 5 (2013) 11598--11603, <https://doi.org/10.1039/C3NR03913G>.

33. J. Zhang, Y. Hong, Y. Yue, Thermal transport across graphene and single layer hexagonal boron nitride, J. Appl. Phys. 117 (2015), 134307, <https://doi.org/10.1063/1.4916985>.

34. J.M. Dickey, A. Paskin, Computer simulation of the lattice dynamics of solids, Phys. Rev. 188 (1969) 1407--1418, <https://doi.org/10.1103/PhysRev.188.1407>.

35. S.E. Burkov, B.E.C. Koltenbah, L.W. Bruch, Phonon localization in one-dimensional quasiperiodic chains, Phys. Rev. B 53 (1996) 14179--14184, <https://doi.org/10.1103/PhysRevB.53.14179s>.

36. G.C. Loh, E.H.T. Teo, B.K. Tay, Phonon localization around vacancies in graphene nanoribbons, Diam. Relat. Mater. 23 (2012) 88--92. <https://www.sciencedirect.com/science/article/pii/S0925963512000167>.

37. Y. Liu, Z.Y. Ong, J. Wu, Y. Zhao, K. Watanabe, T. Taniguchi, D. Chi, G. Zhang, J.T.L. Thong, C.W. Qiu, K. Hippalgaonkar, Thermal conductance of the 2D MoS$_2$/h-BN and graphene/h-BN interfaces, Sci. Rep. 7 (2017) 43886, <https://doi.org/10.1038/srep43886>.

38. C.C. Chen, Z. Li, L. Shi, S.B. Cronin, Thermal interface conductance across a graphene/hexagonal boron nitride heterojunction, Appl. Phys. Lett. 104 (2014), 081908, <https://doi.org/10.1063/1.4866335>.

39. S. Vaziri, E. Yalon, M. Muñoz Rojo, V. Suryavanshi Saurabh, H. Zhang, J. McClellan Connor, S. Bailey Connor, K.H. Smithe Kirby, J. Gabourie Alexander, V. Chen, S. Deshmukh, L. Bendersky, V. Davydov Albert, E. Pop, Ultrahigh thermal isolation across heterogeneously layered two-dimensional materials, Sci. Adv. 5 (2022), <https://doi.org/10.1126/sciadv.aax1325>.

40. Y. Hong, J. Zhang, X.C. Zeng, Interlayer thermal conductance within a phosphorene and graphene bilayer, Nanoscale 8 (2016) 19211--19218, <https://doi.org/10.1039/C6NR07977F>.

41. T. Li, Improved thermal stability and tunable interfacial thermal resistance in a phosphorene/hBN bilayer heterostructure, Phys. E Low Dimens. Syst. Nanostruct. 131 (2021), 114761. <https://www.sciencedirect.com/science/article/pii/S1386947721001442>.

42. B. Liu, J.A. Baimova, C.D. Reddy, A.W.-K. Law, S.V. Dmitriev, H. Wu, K. Zhou, Interfacial thermal conductance of a silicene/graphene bilayer heterostructure and the effect of hydrogenation, ACS Appl. Mater. Interfaces 6 (2014) 18180--18188, <https://doi.org/10.1021/am505173s>.

43. X. Wu, Q. Han, Phonon thermal transport across multilayer graphene/hexagonal boron nitride van der Waals heterostructures, ACS Appl. Mater. Interfaces 13 (2021) 32564--32578, <https://doi.org/10.1021/acsami.1c08275>.

44. W. Ren, Y. Ouyang, P. Jiang, C. Yu, J. He, J. Chen, The impact of interlayer rotation on thermal transport across graphene/hexagonal boron nitride van der Waals heterostructure, Nano Lett. 21 (2021) 2634--2641, <https://doi.org/10.1021/acs.nanolett.1c00294>.
