# Molecular dynamics study of phonon thermal transport in borophene with random vacancy defects

Dajie Xu^1,2,3^, Man Zhou^1,2,3^, Bingyang Wu^1,2^, Jiaju Liu^1,2^, and Ping Zhang^1,2,$\ast$^

^1^Engineering Research Center of Electronic Information Materials and Devices, Ministry of Education, Guilin University of Electronic Technology, Guilin 541004, People's Republic of China

^2^School of Mechanical and Electrical Engineering, Guilin University of Electronic Technology, Guilin 541004, People's Republic of China

Corresponding author. E-mail: pingzhang\@guet.edu.cn

^$\ast$^Author to whom any correspondence should be addressed.

^3^These two authors are equally contributed.

**Version:** Submitted author manuscript. Markdown transcription from the author’s LaTeX. [Manuscript PDF](manuscript.pdf).

**Published article:** Modelling and Simulation in Materials Science and Engineering, 30 (6), 065008 (2022). [DOI 10.1088/1361-651X/ac8173](https://doi.org/10.1088/1361-651X/ac8173). Cite the published article using this DOI.

## Abstract

This study uses non-equilibrium molecular dynamics simulation to investigate the effect of random vacancy defects on the in-plane thermal conductivity of borophene phonon dispersion curves and phonon group velocities are used to explain the anisotropy of the thermal conductivity of borophene nanosheets and the transmission characteristics of the acoustic and optical branches. Further calculations for the in-plane thermal conductivity of borophene with random vacancy defects are carried out, and the calculations show that the thermal conductivity gradually decreases to a steady state with increasing defect concentration. The phonon density of states and phonon participation rate are used to explain describe the activity of phonons in borophene for further explaining the change of thermal conductivity. Finally, the effect of defects on thermal conductivity is further verified by the spatial distribution of localized intensity of borophene nanosheets.

**Keywords:** borophene, in-plane thermal conductivity, random vacancy defect, molecular dynamics, phonon transport

## Introduction

In recent years, the electronics industry has developed rapidly. With the development of technology, the electronic devices in smart phones, computers, new energy vehicles, etc have become more integrated, miniaturized and complex. However, at the same time, the development of integrated circuits on electronic devices generated Joule heat on the safety performance of electronic devices has brought a hard test. Thermal management issues have become a major limiting factor in slowing down the trend of miniaturization of electronic devices [1], meeting Moore's law in the near future will require exploring new device architectures, nanostructures and materials [2, 3].

Various new two-dimensional materials, such as graphene [4, 5, 6], phosphorene [7, 8]and MoS~2~ [9, 10, 11] have been explored by many scholars due to their unique physical properties and potential applications. Among them, graphene has been much studied due to its extremely high thermal conductivity, but it also has some disadvantages. The electroconductibility of graphene hinders its direct application. Therefore, a kind of graphene-like 2D nanomaterial called borophene, has attracted the research interest of researchers.

Borophene has many excellent properties, such as being considered the lightest metal in weight [12] and having good storage capacity for magnesium, sodium and lithium ions [13]. These excellent properties of borophene make it a potential competitor to graphene in many fields. However, to the best of our knowledge, not much research has been done on the thermal conductivity of borophene, although borophene may have important potential applications. Moreover, materials will inevitably have many types of defects in the process of fabrication, so an in-depth study of random vacancy defects in borophene will be an important guide for it in the future.

Therefore, an in-depth study for the in-plane thermal conductivity of borophene is necessary. We have used the NEMD calculation method with Stillinger--Weber (SW) potential [14], which is developed for borophene. In this study, we qualitatively explain the reason for the anisotropy of the thermal conductivity of borophene by PDC and phonon group velocity investigation, and also make an analysis of the transport of the optical branch of the acoustic branch. The effect of random vacancy defects on the thermal conductivity of borophene is further studied in more detail, and the intrinsic mechanism is analyzed by the PDOS and the phonon PR finally the defects are further confirmed as the cause of phonon localization by spatial distribution of localized intensity of borophene nanosheets with pristine and different concentrations of random vacancy defects.

## Modeling and methods

Molecular dynamics (MD) simulations is used to study the in-plane thermal transport of pristine and defective borophene. All MD simulations are performed using the large-scale atomic/molecular massively parallel simulator software package [15]. We use the NEMD method with SW potential [14] to calculate.

As we know from other researches, borophene possesses a variety kind of models [14, 16, 17]. The model studied in this research is the hexagonal lattice borophene. The hexagonal lattice parameters of the borophene structure in this study are: $h = 0.911$ Å, $a = 2.866$ Å and $b = 1.614$ Å, respectively, as shown in figure 1 which are obtained from the ab initio calculations [18].

**Figure 1.** Schematic diagram of the borophene model structure, blue boxes indicate unit cells. The inset shows the Brillouin zone. [View figure in PDF](manuscript.pdf#page=4).

In our simulation, the $y$-axis is defined as the zigzag direction, while the $x$-axis is defined as the armchair direction. Zhou *et al* [14] parameterized the SW potential of borophene can obtain mechanical quantities calculated well with the first-principles [18, 19]. The nonlinear properties contained in the SW potential through two-body and three-body nonlinear forms are important for MD simulations of nonlinear phenomena such as thermal conductivity [20]. The SW potential is expressed as:

$$
E = \sum_{i}\sum_{j>i} V_{2} + \sum_{i}\sum_{j\neq i}\sum_{k>j} V_{3},\tag{1}
$$



$$
V_{2}\left(r_{ij}\right) = \epsilon A\left(\bm{B}_{L}\sigma^{p}
    r_{ij}^{-p} - \sigma^{q} r_{ij}^{-q}\right)
    \mathrm{e}^{\left[\sigma(r_{ij}-a\sigma)^{-1}\right]},\tag{2}
$$



$$
V_{3}\left(\theta_{jik}\right) = \epsilon\lambda
    \mathrm{e}^{\left[\gamma\sigma(r_{ij}-a\sigma)^{-1}
    + \gamma\sigma(r_{jk}-a\sigma)^{-1}\right]} \times
    \left(\cos\theta_{jik} - \cos\theta_{0}\right)^{2}.\tag{3}
$$



The cutoff distance $r_{\max} = a\sigma$ is geometrically determined by the material's structure, while the exact thermal conductivity values depend sensitively on the cutoff distance in the anharmonic lattice dynamics calculations [21].

The velocity-Verlet integration algorithm is used to integrate the equations of motion for all simulations. The equations of motion are integrated in time steps of 0.25 fs. The whole process of numerical simulation consists of the following steps. First, energy minimization is performed using the conjugate gradient algorithm. All boundary conditions at the beginning of the simulation are periodic boundary conditions, which can effectively eliminate the flip of angular momentum of borophene due to the existence of its own angular momentum during the relaxation process when set relative to the fixed boundary. Next, the relaxation system is equilibrated at 300 K for 0.25 ns ($1 \times 10^{6}$ steps) under the NVT ensemble. The system was then equilibrated in the NPT ensemble at 300 K and zero pressure for 0.25 ns ($1 \times 10^{6}$ steps). Freezing of the atoms in blocks 1 and 40 corresponds to fixing the ends of the sample. The borophene sample is then divided into 40 blocks, and the atoms in blocks first and 40th are frozen by setting their velocities and the forces as zero. The atoms in the first three and last three blocks of the remaining systems are considered as heat sinks and heat sources, respectively. Then, the periodic boundary is still used in the direction perpendicular to the heat flow ($y$-direction), so that the scattering effect of the boundary on phonons can be reduced compared to a fixed boundary, as shown in figure 2.

**Figure 2.** (a) Schematic diagram of NEMD simulation method in borophene. (b) Steady state of borophene. [View figure in PDF](manuscript.pdf#page=5).

Meanwhile, the Langevin thermostats with a damping factor of 2 is used, and the temperatures of the heat source and sink are set to 320 K and 280 K, respectively.

To ensure that the system reaches a nonequilibrium steady state, the heating process is set to last about 1 ns ($4 \times 10^{6}$ steps), where the heat flow is independent of the elapsed time. Finally, the non-equilibrium steady-state run of 1.5 ns ($6 \times 10^{6}$ steps) was continued to measure the heat flux and temperature profiles for statistical analysis. As shown in figure 3. The reason for choosing Langevin thermostat here is, compare Langevin with Nosé--Hoover thermostat, Langevin thermostat is more than adequate to produce linear temperature profiles due to its stochastic nature, where the boundary temperature differences become smaller and more compounded by the stochastic nature of the molecular thermal motion. In addition, the Langevin thermostat can produce reliable physical results in thermal rectification transfer, which is consistent with experimental results for a wide range of heat bath parameters [22].

**Figure 3.** The typical NEMD simulation temperature profile for borophene obtained along the heat flux direction in the steady-state conditions. [View figure in PDF](manuscript.pdf#page=6).

The system reaches a steady state when the adding energy equals removing energy of thermostat. At steady state, the heat flux along the transport direction can be expressed as:

$$
J_{x} = \frac{\mathrm{d}E/\mathrm{d}t}{A},\tag{4}
$$

 where $A$ is the cross-sectional area perpendicular to the direction of heat transfer in the simulated system. Here, the thickness of the sample is 0.29 nm. The thermal conductivity ($\kappa$) can be calculated as follows:

$$
\kappa = -\frac{J_{x}}{\mathrm{d}T/\mathrm{d}x},\tag{5}
$$

 where $J_{x}$ and $\mathrm{d}T/\mathrm{d}x$ are the heat flow and temperature gradient along the transport direction, respectively.

Solids materials are considered to be composed of atoms as well as free electrons. Heat transport in solids can materials be considered as accomplished by two actions: (i) migration of free electrons and (ii) vibrational waves of the lattice. When using quantum mechanics, lattice waves can be considered as quasi-particles, called phonons [23]. For non-metallic solids, the migration of free electrons during heat transport is largely negligible, so for such materials temperature and heat flow can be considered as contributions from phonon [24]. Therefore, the thermal conductivity of borophene can be calculated using the following equation:

$$
\kappa = \sum_{i} C_{i} v_{i} l_{i},\tag{6}
$$

 where $C$, $v$, and $l$ are the specific heat, group velocity, and mean free path of phonon mode $i$, respectively. The specific heat can be described as:

$$
C = \frac{k_{\mathrm{B}}\left(\dfrac{\hbar\omega}{k_{\mathrm{B}}T}\right)^{2}
      \exp\left(\dfrac{\hbar\omega}{k_{\mathrm{B}}T}\right)}
      {\left[\exp\left(\dfrac{\hbar\omega}{k_{\mathrm{B}}T}\right)
      - 1\right]^{2}}.\tag{7}
$$

 The group velocity as:

$$
v = \frac{\mathrm{d}\omega}{\mathrm{d}k}.\tag{8}
$$



## Results and discussion

### In-plane thermal conducive and anisotropy

We performed NEMD simulations of pristine borophene and investigated their thermal conductivity. In terms of thermal conductivity, there is a significant difference between the direction of zigzag and armchair. Therefore, we plot the thermal conductivity in the armchair and zigzag directions. The thermal conductivity of the pristine borophene with different lengths is shown in figure 4. In our simulation, both ends of the sample are suppressed, so we assume that the lengths in the transport direction represent the sample lengths in the real experiment.

**Figure 4.** (a) Thermal conductivity of borophene with different sizes. (b) Total energy of borophene in the equilibrium state. [View figure in PDF](manuscript.pdf#page=8).

We note that the results calculated by Mortazavi *et al* [25] and Noroozi *et al* [26] using the NEMD method differ from ours. As it is known from the prediction of thermal conductivity of other 2D materials, such as graphene [27, 28], phosphorene [7, 8] and MoS~2~ [29, 30, 31]. The results obtained using different potential functions for the calculation of thermal conductivity yields significant differences. It is worth noting that different potential parameters yield different values of thermal conductivity due to different parameterizations based on phonon structure data. In general, we believe that the DFT based first-principles calculations are accurate, and there are some differences in this study compared with the results of Sun *et al* [32].

These discrepancies suggest that the SW potential may not reliably describe the interactions in borophene due to the short range (cutoff distance $r_{\max}$) SW potential in describing phonon anharmonicity, which is thought to account for the large difference in thermal conductivity between the two different calculations using NEMD and the first-principles [20].

Nevertheless, our ultra-high thermal conductivity results for borophene still provide a theoretical basis based on NEMD, as this does not prevent us from qualitatively understanding the thermal conductivity of borophene.

It is also observed that there is a strong anisotropy in the in-plane thermal conductivity of borophene. To explain this anisotropy, we plot the phonon dispersion of borophene as shown in figure 5 and the phonon group velocity diagram, as shown in figure 6. The cell of the borophene material contains two atoms, so six dispersion branches are generated. They are divided into two types, one for the acoustic branch and one for the optical branch. ZA, TA and LA denote the three acoustic branches, which resemble three elastic waves at long wavelengths, vibrating along out-of-plane, in-plane and longitudinal in-plane, respectively. ZO, TO and LO denote the three optical branches, which describe the heterophasic vibrations of the atoms along out-of-plane, in-plane and longitudinal in-plane at long wavelengths, respectively. Here, in order to better study the whole optical branches, we do not differentiate optical branches. The slope of PDC is the group velocity of the corresponding phonon mode. So, the phonon group velocity is calculated.

**Figure 5.** Phonon-dispersion curves of borophene calculated directly from the MD simulation. [View figure in PDF](manuscript.pdf#page=9).

**Figure 6.** The group velocity derived from the phonon-dispersion curves. The red bar chart shows the average phonon group velocity of the corresponding high-symmetry path. [View figure in PDF](manuscript.pdf#page=10).

In the high symmetry paths, $\Gamma$--Y and S--X direction represent the zigzag direction. $\Gamma$--X and S--Y direction represent the armchair direction. Therefore, we calculate the phonon group velocity of borophene of each branch and the average group velocity of each path, as shown in figure 6, which is used to qualitatively analyze the anisotropy of borophene. The average group velocity was $1095.0\ \mathrm{m\,s^{-1}}$ for $\Gamma$--X and $870.5\ \mathrm{m\,s^{-1}}$ for S--Y, and the total group velocity was $1965.5\ \mathrm{m\,s^{-1}}$ in the armchair direction, the average group velocity was $1321.3\ \mathrm{m\,s^{-1}}$ for $\Gamma$--Y and $87.2\ \mathrm{m\,s^{-1}}$ for S--X. S--X was $87.2\ \mathrm{m\,s^{-1}}$, and the sum of group velocities in the zigzag direction was $1408.5\ \mathrm{m\,s^{-1}}$.

There is no doubt that $1965.5\ \mathrm{m\,s^{-1}} >
1408.5\ \mathrm{m\,s^{-1}}$. Therefore, the existence of strong anisotropy with regard to in-plane thermal conductivity can be well characterized by equation (3) with the average phonon group velocity. Also, the borophene phonon heat transfer mechanism is shown. For the acoustic branch, the phonon transport within borophene is two-dimensional, and the transport of optical branch is one-dimensional meaning that it is only in one direction. This is consistent with the findings of Zhou *et al* [33].

### The impact of random vacancy defects of phonon transport

To the best of our knowledge, studies on the thermal conductivity of defective borophene are currently available only Noroozi *et al* [26]. They use the ReaxFF potential for the calculation of thermal conductivity values for defective borophene, and it is only the calculation of data. There is no in-depth mechanism analysis related the defective borophene thermal conductivity change. So, no researcher has conducted a more in-depth study with the in-plane thermal conductivity of random vacancy defective borophene to date. The SW potential also is chosen to study the thermal transport of random vacancy defect borophene. In this part of the study, we uniformly set the ambient temperature to 300 K. Based on the pristine established model, the defective borophene. The vacancy defect concentration is defined as the percentage of random vacancy atoms to the total number of atoms in the pristine structure (figure 7).

**Figure 7.** Schematic diagram of the pristine borophene compared with the defective borophene. (a) The pristine borophene. (b) Borophene with random vacancy defect (c) schematic diagram of defective borophene after equilibration. [View figure in PDF](manuscript.pdf#page=11).

As shown in figure 8, the changes of thermal conductivity in the armchair and zigzag direction for different random vacancy defect concentrations in borophene. It can be clearly observed that the random vacancy defects in borophene affect its in-plane thermal conductivity to a great extent. In the zigzag direction: when the concentration of random vacancy defects is only 1%, the thermal conductivity of borophene is $36.2 \pm 4.0\ \mathrm{W\,mK^{-1}}$, which is 55.4% lower than that of the pristine borophene. When the concentration of defects increases, the thermal conductivity shows an obvious downward trend. When the defect concentration at 5%, the borophene thermal conductivity was only $12.4 \pm 2.1\ \mathrm{W\,mK^{-1}}$. Which is 15.6% of the pristine borophene thermal conductivity. In the armchair direction: when the concentration of random vacancy defect is only 1%, the thermal conductivity of borophene is $101.1 \pm 11.6\ \mathrm{W\,mK^{-1}}$, which is 44.0% lower than that of the pristine borophene. When the concentration of defects increases, the thermal conductivity shows an obvious decreasing trend. At the time of defect concentration reaches 5%, the thermal conductivity of borophene is only $23.5 \pm 1.8\ \mathrm{W\,mK^{-1}}$, which is 15.6% of the thermal conductivity of the pristine borophene. When the defect concentration is low, this difference increases with the increase of the defect concentration. The difference gradually stabilizes with increasing concentration, which shows the same trend as the results of other researchers [26].

**Figure 8.** Thermal conductivity of pristine borophene with different random vacancy defect concentration. [View figure in PDF](manuscript.pdf#page=12).

#### Phonon density of states analysis

Phonon activity in borophene largely determines the thermal conductivity of borophene. The phonon density of states, as a powerful tool for characterizing phonon activity, can provide a detailed and accurate explanation of how random vacancy defect affect the thermal conductivity of borophene in a simple and effective way.

For example, the intensity of PDOS is suppressed used to explain the decrease of thermal conductivity frequently. Such as in hydrogenated graphene sheets [34], graphene hydride materials [9]. In addition, the phonon density of states is sensitive to many disturbances, such as temperature-dependent phonon scattering, strain, and defects. In this study, it is calculated from MD simulation runs by the Fourier transform of the velocity autocorrelation function [35]:

$$
\mathrm{PDOS}(\omega) = \frac{1}{\sqrt{2\pi}}\int_{0}^{\tau}
    \mathrm{e}^{i\omega t}\sum_{j=1}^{N}
    \frac{\left\langle v_{j}(t)\cdot v_{j}(0)\right\rangle}
         {\left\langle v_{j}(0)\cdot v_{j}(0)\right\rangle}\,\mathrm{d}t,\tag{9}
$$

 where $\omega$ is the phonon frequency, $v_{j}(t)$ is the velocity vector of atom $j$ at time $t$, $j$ is summed over the atomic number ($N$), the pointed brackets indicate the mean value of the coefficient, and $\tau$ is the correlation time we use to calculate the PDOS. In our study, $\tau$ is set to 5 ps to ensure that the velocity autocorrelation function is independent of time. In addition, the phonon density of states is normalized to $\int \mathrm{PDOS}(\omega)\,\mathrm{d}\omega$ so that it can be considered as a distribution function of the phonon modes [23].

**Figure 9.** PDOS curves of random vacancy defects borophene. [View figure in PDF](manuscript.pdf#page=14).

To investigate the reason for how random vacancy defects affect borophene thermal conductivity, we calculated the PDOS of these samples. Then we analyze and compare the PDOS of the pristine borophene with the vacancy defect borophene at 1% and also 5% concentration, as shown in figure 9. The different concentrations of defects soften the PDOS to different degrees as follows: for the phonon mode at the full frequency of 0--50 THz, the peak part decreases and the non-peak part increases. However, the frequencies corresponding to the characteristic peaks hardly changed and did not produce red-shift or blue-shift.

In addition, since the shape and position of the characteristic peak in the PDOS curves remain unchanged, so the phonon dispersion curve is almost unchanged by the analysis of the relationship between the phonon dispersion curve and its correspondence. In the phonon dispersion curve, the slope of the curve represents the group velocity of the phonon, so it means that the group velocity of the phonon is constant. Also in this study, the temperature of the simulation is uniformly set to a constant value, so the specific heat does not change. From equation (3), the phonon group velocity and specific heat are constant, but the thermal conductivity changes significantly, so it can be analyzed that the decrease of the phonon mean free path is the main reason for the decrease of the thermal conductivity of defective borophene. The phonon density of states shows the distribution of phonon modes. In the next section, in order to understand the mechanism of reducing the phonon mean free path, we further investigate the phonon participation rate.

#### Phonon participation rate

Not all phonon modes play the same role in heat conduction. Phonon participation rate is an effective method to study phonon activity [36]. This method is particularly suitable for studying the phenomenon of phonon localization. Phonons can hardly move after localization, so those localized phonons are not considered as carriers of energy during thermal transport. So, it also leads to the reduction of the effective phonon mean free path. Phonon localization can be caused by numerous reasons, such as atomic defects, the interface, and caused by structural changes at the interface/edge. It is a very normal phenomenon in the heat transport process. So, it is highly convincing to explain the variation of thermal conductivity of borophene and its defective samples by studying phonon localization. The phonon participation rate is calculated as follows and can be calculated using the phonon density of states [37, 38]

$$
\mathrm{PR}(\omega) = \frac{1}{N}
    \frac{\left(\sum_{i}\mathrm{PDOS}_{i}(\omega)^{2}\right)^{2}}
         {\sum_{i}\mathrm{PDOS}_{i}(\omega)^{4}},\tag{10}
$$

 where PR is the participation ratio, $\omega$ is the frequency, $N$ is the number of atoms, and $\mathrm{PDOS}(\omega)$ is the PDOS of atom $i$ at the frequency of $\omega$.

Theoretically, when materials exhibit thermal transport properties, the phonons in them are either free or localized. The localized phonons are not considered as energy carriers, and the free state phonons are the main energy carriers. However, the phonon state is actually the state between the localized and free states, so we define localization, and in this study, it is set that phonons are localized when PR $< 0.3$.

Figure 10 compare the random vacancy defects participation rates for different concentrations of defects. It is clearly observed from the figures that the presence of random vacancy defects in borophene largely affects the phonon participation rate. Firstly, for the low frequency phonon part of the PR analysis, the PR in the range of 0--10 THz shows a significant decrease with the increase of vacancy defect concentration, and also the most obvious frequency part of the localization 15--23 THz shows a smaller decrease in the PR. Then the high frequency (26--50 THz) phonon part was analyzed, and the PR of the whole high frequency part shows a significant decreasing trend with the increase of vacancy defect concentration. Localization produces near 28.5 THz, 33.5 THZ and 42 THz.

**Figure 10.** Participation ratio of borophene with different defect concentrations. The part below the dotted line is localized. [View figure in PDF](manuscript.pdf#page=16).

Phonons in borophene can hardly move after localization. The localized phonons are less able to transfer energy, so localized phonons are unable to perform effective phonon energy transport. The thermal transport in the sample is still mainly contributed by the non-localized phonons. Furthermore, localized phonons lead to the reduction of the effective phonon mean free path. According to equation (3), the decrease of phonon free path length will directly lead to the decrease of thermal conductivity. Therefore, the above analysis shows that the degree of phonon localization in this sample increases as the vacancy defect concentration increases. An increase in the degree of phonon localization in a two-dimensional material leads to a decrease in phonon thermal transport, so the thermal conductivity of borophene decreases with an increase in the concentration of vacancy concentrations in the sample.

We calculate the average participation ratio to show an overall effect of localization weakened phonon modes by

$$
\mathrm{APR} = \int \mathrm{PR}(\omega)\mathrm{PDOS}(\omega)\,\mathrm{d}\omega.\tag{11}
$$



**Figure 11.** (a) Average participation ratio of borophene nanosheets with different concentration random vacancy defect. (b) The fitting curve for thermal conductivity as a function of average participation ratio. [View figure in PDF](manuscript.pdf#page=17).

The result is presented in figure 11(a). The thermal conductivity is positively correlated with average participation ratio. A linear fitting of $\kappa$ and average participation ratio is listed in figure 11(b). Give the thermal conductivity of defective borophene

$$
\kappa = 0.073\exp 8.5259(\mathrm{APR}),\tag{12}
$$

 where APR is the average participation ratio. Through the numerical analysis of thermal conductivity and APR, we can further judge that it is the phonon PR that affects the thermal conductivity. When the APR is equal to zero, the thermal conductivity is equal to $0.073\ \mathrm{W\,mK^{-1}}$, which is special convergence to zero. In other words, when the APR is equal to 0, the thermal conductivity is also 0. Hence, it is obvious that localization account for the decrease in thermal conductivity.

#### Phonon localization intensity

In the previous subsection we investigated the phonon PR, but PR only quantifies the localization phenomenon in a macroscopic way, which contains statistical information for all atoms. However, the cause of localization is uncertain. To determine whether the localization comes from defects, we further evaluated the localization intensity of each atom. By this way, we provide a better visualized physical picture of the localization intensity. Through the analysis of this visualized physical picture, we further reveal how defects affect localization. This method is further used as a complementary proof of the phonon participation rate. Here, we make a quantitative definition of the localization intensity (LI)

$$
\mathrm{LI} = 1 - \mathrm{PR}.\tag{13}
$$



**Figure 12.** Spatial distribution of localized intensity of borophene nanosheets with original and different concentrations of random vacancy defects. The concentrations are (a) 0%; (b) 1%; (c) 2%; (d) 3%; (e) 4%; and (f) 5%, respectively. The areas which are lighter than the surrounding color are where defects exist. [View figure in PDF](manuscript.pdf#page=19).

Figure 12 show the spatial distribution of the localized intensity of random vacancy defects borophene at 300 K temperature. The overall results show that the localization intensity shows a significant increasing trend with the increase of defect concentration.

From (a) and (b) of figure 12, it can be observed that there is a clear distinction between the localization intensity of the pristine samples and the samples with 1% concentration of defects, and their corresponding thermal conductivity is also a large numerical difference; the distribution of the localization intensity of the samples with 4% and 5% concentration of defects is difficult to distinguish, and the difference between their corresponding thermal conductivity values is not large at this time, respectively. Therefore, the difference between localization intensity and thermal conductivity is basically the same. At the same time, the localization intensity of randomly vacant defective atoms in a sample is much higher than that of other atoms. In other words, the localization is mainly concentrated near the defects. Therefore, by the contour of the localization intensity distribution of borophene, we can conclude that it is the localization caused by the defects that leads to the decrease of the thermal conductivity.

## Conclusion

In summary, we use the SW potential based on the NEMD calculation method for the analysis of the in-plane thermal conductivity of the pristine both with the defective borophene. We calculate the borophene PDC and the phonon group velocity from NEMD simulations. By analyzing the PDC, it can be demonstrated that the entire acoustic branch (LZ, ZA, TA) has a significant effect on the thermal conductivity. Then, using the data of phonon group velocity, we are well able to qualitatively explain the anisotropy of in-plane thermal conductivity about the borophene.

Then, we focus on the in-plane thermal conductivity of borophene with different concentrations of random vacancy defects. The results show that the in-plane thermal conductivity of borophene decreases significantly with increasing defect concentration. 0%, 1%, and 5% concentrations of defect PDOS are used for comparison. The result shows that the shape and position of the characteristic peak of the PDOS of borophene remain unchanged. So, it is inferred that the phonon dispersion curve of borophene also remains unchanged, further proving that it is the change in phonon free range length that leads to the decrease in the thermal conductivity of borophene. Next, we investigated the phonon PR to understand the mechanism of phonon free range length reduction. The PR in the 0--10 THz range of the acoustic branch and the entire optical branch varies considerably, which is realized as a sharp decrease in PR with increasing defect concentration. It is also shown that the acoustic branch part is also important for the heat transfer of borophene.

Finally, we define the localized intensity, then plot the contour of spatial distribution of localized intensity of borophene nanosheets with pristine and different concentrations of random vacancy defects. The results show that phonon localization appears at the location of the defects and further demonstrates that it is the defect induces localization that causes the decrease in thermal conductivity.

## Acknowledgments

The author(s) disclosed receipt of the following financial support for the research, authorship, and/or publication of this article: the authors acknowledge the financial support provided by National Natural Science Foundation of China (Grant Nos. U20A20299 and 52076048), Guangxi Natural Science Foundation (Grant No. 2019GXNSFFA245003), the project of Ministry of Education Engineering Research Center of ElectronicInformation Materials and Devices (EIMD-AA202006), the Innovation Project of GUET Graduate Education (2021YCXS010), and the Innovation Project of GUET Graduate Education (2020YCXS006).

## Data availability statement

The data that support the findings of this study are available upon reasonable request from the authors.

## ORCID iDs

Ping Zhang <https://orcid.org/0000-0001-8639-6605>

## References

1.  Nika D L and Balandin A A 2012 Two-dimensional phonon transport in graphene *J. Phys.: Condens. Matter* **24** 233203

2.  Stevenson R 2013 Changing the channel *IEEE Spectr.* **50** 34--9

3.  Liang T, Zhou M, Zhang P, Yuan P and Yang D 2020 Multilayer in-plane graphene/hexagonal boron nitride heterostructures: insights into the interfacial thermal transport properties *Int. J. Heat Mass Transfer* **151** 119395

4.  Malekpour H, Ramnani P, Srinivasan S, Balasubramanian G, Nika D L, Mulchandani A, Lake R K and Balandin A A 2016 Thermal conductivity of graphene with defects induced by electron beam irradiation *Nanoscale* **8** 14608--16

5.  Lee J-U, Yoon D, Kim H, Lee S W and Cheong H 2011 Thermal conductivity of suspended pristine graphene measured by Raman spectroscopy *Phys. Rev. B* **83** 081419

6.  Cai W, Moore A L, Zhu Y, Li X, Chen S, Shi L and Ruoff R S 2010 Thermal transport in suspended and supported monolayer graphene grown by chemical vapor deposition *Nano Lett.* **10** 1645--51

7.  Liu T-H and Chang C-C 2015 Anisotropic thermal transport in phosphorene: effects of crystal orientation *Nanoscale* **7** 10648--54

8.  Fei R, Faghaninia A, Soklaski R, Yan J-A, Lo C and Yang L 2014 Enhanced thermoelectric efficiency via orthogonal electrical and thermal conductances in phosphorene *Nano Lett.* **14** 6393--9

9.  Zhang Z, Xie Y, Peng Q and Chen Y 2015 Thermal transport in MoS~2~/graphene hybrid nanosheets *Nanotechnology* **26** 375402

10. Ma J-J, Zheng J-J, Li W-D, Wang D-H and Wang B-T 2020 Thermal transport properties of monolayer MoSe~2~ with defects *Phys. Chem. Chem. Phys.* **22** 5832--8

11. Wu J *et al* 2020 Large enhancement of thermoelectric performance in MoS~2~/h-BN heterostructure due to vacancy-induced band hybridization *Proc. Natl Acad. Sci. USA* **117** 13929--36

12. Mannix A J, Zhang Z, Guisinger N P, Yakobson B I and Hersam M C 2018 Borophene as a prototype for synthetic 2D materials development *Nat. Nanotechnol.* **13** 444--50

13. Mortazavi B, Rahaman O, Ahzi S and Rabczuk T 2017 Flat borophene films as anode materials for Mg, Na or Li-ion batteries with ultrahigh capacities: a first-principles study *Appl. Mater. Today* **8** 60--7

14. Zhou Y-P and Jiang J-W 2017 Molecular dynamics simulations for mechanical properties of borophene: parameterization of valence force field model and Stillinger--Weber potential *Sci. Rep.* **7** 45516

15. Plimpton S 1995 Fast parallel algorithms for short-range molecular dynamics *J. Comput. Phys.* **117** 1--19

16. Yin Y *et al* 2021 Abnormal thermal conductivity enhancement in covalently bonded bilayer borophene allotrope *Nano Res.* **15** 3818--24

17. Wu X, Dai J, Zhao Y, Zhuo Z, Yang J and Zeng X C 2012 Two-dimensional boron monolayer sheets *ACS Nano* **6** 7443--53

18. Wang H, Li Q, Gao Y, Miao F, Zhou X-F and Wan X G 2016 Strain effects on borophene: ideal strength, negative Poisson's ratio and phonon instability *New J. Phys.* **18** 073016

19. Zhang Z, Yang Y, Penev E S and Yakobson B I 2017 Elasticity, flexibility, and ideal strength of borophenes *Adv. Funct. Mater.* **27** 1605059

20. Liang T, Zhang P, Yuan P, Zhai S and Yang D 2019 A molecular dynamics study on the thermal conductivities of single- and multi-layer two-dimensional borophene *Nano Futures* **3** 015001

21. Qin G and Hu M 2018 Thermal transport in phosphorene *Small* **14** e1702465

22. Li Z *et al* 2019 Influence of thermostatting on nonequilibrium molecular dynamics simulations of heat conduction in solids *J. Chem. Phys.* **151** 234105

23. Zhou M, Liang T, Wu B, Liu J and Zhang P 2020 Phonon transport in antisite-substituted hexagonal boron nitride nanosheets: a molecular dynamics study *J. Appl. Phys.* **128** 234304

24. Bao H, Chen J, Gu X and Cao B 2018 A review of simulation methods in micro/nanoscale heat conduction *ES Energy Environ.* **1** 16--55

25. Mortazavi B, Silani M, Podryabinkin E V, Rabczuk T, Zhuang X and Shapeev A V 2021 First-principles multiscale modeling of mechanical properties in graphene/borophene heterostructures empowered by machine-learning interatomic potentials *Adv. Mater.* **33** e2102807

26. Noroozi A, Malih N and Davoodi J 2021 The thermal transport characterization of borophene: a molecular dynamics study *Comput. Mater. Sci.* **190** 110302

27. Brenner D W, Shenderova O A, Harrison J A, Stuart S J, Ni B and Sinnott S B 2002 A second-generation reactive empirical bond order (REBO) potential energy expression for hydrocarbons *J. Phys.: Condens. Matter* **14** 783

28. Pei Q-X, Sha Z-D and Zhang Y-W 2011 A theoretical analysis of the thermal conductivity of hydrogenated graphene *Carbon* **49** 4752--9

29. Wang X and Tabarraei A 2016 Phonon thermal conductivity of monolayer MoS~2~ *Appl. Phys. Lett.* **108** 191905

30. Liu X, Zhang G, Pei Q-X and Zhang Y-W 2013 Phonon thermal conductivity of monolayer MoS~2~ sheet and nanoribbons *Appl. Phys. Lett.* **103** 133113

31. Jiang J-W, Park H S and Rabczuk T 2013 Molecular dynamics simulations of single-layer molybdenum disulphide (MoS~2~): Stillinger--Weber parametrization, mechanical properties, and thermal conductivity *J. Appl. Phys.* **114** 064307

32. Sun H, Li Q and Wan X G 2016 First-principles study of thermal properties of borophene *Phys. Chem. Chem. Phys.* **18** 14927--32

33. Zhou H, Cai Y, Zhang G and Zhang Y-W 2017 Superior lattice thermal conductance of single-layer borophene *npj 2D Mater. Appl.* **1** 1--7

34. Zhang Z, Xie Y, Peng Q and Chen Y 2015 Geometry, stability and thermal transport of hydrogenated graphene nanoquilts *Solid State Commun.* **213--214** 31--6

35. Dickey J M and Paskin A 1969 Computer simulation of the lattice dynamics of solids *Phys. Rev.* **188** 1407

36. Xu K, Liang T, Zhang Z, Cao X, Han M, Wei N and Wu J 2022 Grain boundary and misorientation angle-dependent thermal transport in single-layer MoS~2~ *Nanoscale* **14** 1241--9

37. Loh G C, Teo E H T and Tay B K 2012 Phonon localization around vacancies in graphene nanoribbons *Diam. Relat. Mater.* **23** 88--92

38. Burkov S E, Koltenbah B E C and Bruch L W 1996 Phonon localization in one-dimensional quasiperiodic chains *Phys. Rev. B* **53** 14179
