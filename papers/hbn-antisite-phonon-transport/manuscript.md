# Phonon transport in antisite-substituted hexagonal boron nitride nanosheets: A molecular dynamics study

Man Zhou^1^, Ting Liang^2^, Bingyang Wu^1^, Jiaju Liu^1^, and Ping Zhang^1,$\ast$^

^1^School of Mechanical and Electrical Engineering, Guilin University of Electronic Technology, No. 1 Jinji Road, Guilin, Guangxi 541004, China

^2^Institute of Advanced Materials Science and Engineering, Shenzhen Institutes of Advanced Technology, Chinese Academy of Sciences, 1068 Xueyuan Ave., Nanshan, Shenzhen, Guangdong 518055, China

Author to whom correspondence should be addressed: pingzhang\@guet.edu.cn

**Version:** Markdown transcription of the author-formatted copy after proof corrections. [Post-proof PDF](manuscript.pdf).

**Published article:** Journal of Applied Physics, 128 (23), 234304 (2020). [DOI 10.1063/5.0025402](https://doi.org/10.1063/5.0025402). Cite the published article using this DOI.

This article may be downloaded for personal use only. Any other use requires prior permission of the author and AIP Publishing.

## Abstract

This study uses non-equilibrium molecular dynamics simulations to investigate the impact of antisite substitution on thermal conductivity. The phonon-dispersion curve and predicted thermal conductivity of pristine hexagonal boron nitride nanosheets (hBNNSs) show good agreement with the experiment results, indicating the reliability of the extep potential. It is clear that both neighboring substitution (NS) and random substitution (RS) drastically reduce the thermal conductivity of hBNNSs, of which RS has a larger effect. Calculations for the participation ratio and relaxation time show that the localization is the primary cause for the reduction in thermal conductivity when the defect concentration is low. When the defect concentration is higher, the primary cause is phonon-defect scattering in all phonon modes. RS has a larger effect on the phonon modes with long mean free paths, while NS has a larger effect on phonon modes with various lengths of mean free paths.

## Introduction

Recent decades have witnessed rapid developments in the electronics industry.[1] Electronic components and equipment for smartphones, computers, and energy vehicles now require more features, smaller sizes and faster speeds, making thermal management a bottleneck to their performance, reliability, longevity, and safety.

Graphene is well-known for its heat-dispersion abilities, with a thermal conductivity of the order of $10^{3}$ W/(m K).[2, 3, 4, 5] However, its electroconductibility hinders its direct application. Therefore, a hexagonal boron nitride nanosheet (hBNNS), which is a graphene-analogous 2D nanomaterial, has garnered significant attention for its use as insulation, in contrast to graphene. High-quality hBNNSs have been reported to have a thermal conductivity of 751 W/(m K) at room temperature---the second-largest thermal conductivity per unit weight among all semiconductors and insulators.[6] Furthermore, they have a wide bandgap,[7] high thermal and chemical stability,[8] excellent mechanical strength,[9] and are highly flexible.[10] The aforementioned characteristics make them an ideal choice for the thermal management of electronic devices.

Nevertheless, experimentally grown hBN usually contains defects.[11, 12] These defects have pronounced impacts on their properties, including thermal conductivity. Previous studies have investigated the effects of vacancies,[13, 14, 15] stone-wall defects,[14] carbon substitution,[16] functionalization,[15] interlayers,[17] and polycrystallines[18, 19] on thermal conductivity using molecular dynamics (MD) simulations. However, to the best of our knowledge, there have been no investigations into antisite defects to date. Furthermore, commonly used Tersoff-like potentials fail to specifically identify B--B and N--N interactions, which have an influence on defective hBN. Certain types of Tersoff-like potentials[20, 21] use the same parameters as B--N bonds, while others[9, 22, 23] use parameters designed for cubic boron nitride. Moreover, since hBN is an insulator where the phonon is the uppermost energy carrier, it is crucial to understand the impact of defects on phonon transport.

Therefore, in this paper, we use NEMD modeling to investigate the effects of antisite substitutions on the thermal transport properties of hBNNSs by employing the extep potential.[24] First, we examine the phonon-distribution relationship and the thermal conductivity of pristine hBNNS to demonstrate the reliability of this potential. Then, the thermal conductivity of antisite-substituted hBNNSs is investigated. Finally, phonon characteristics, such as the phonon density of states, participation ratio (PR), relaxation time, and phonon mean free path, are studied to explain these variations.

## Methods

### NEMD simulation

We used MD simulations to study thermal transport in both pristine and defective hBNNSs. All of the MD simulations were conducted using the large-scale atomic/molecular massively parallel simulator (LAMMPS) package.[25] We use the extep potential, which refits the Tersoff potential parameters for boron--nitrogen systems and adds a correction term to describe every atom's chemical environment, to describe interatomic interactions in hBNNSs. We utilize the NEMD approach to calculate the thermal conductivity of both pristine and defective samples. The NEMD method is an inhomogeneous method, where a heat source and a sink are generated to build the temperature gradient along the transport direction. A wide range of optional techniques is offered, and the thermostats are selected to establish the temperature gradient. As is schematically shown in Fig. 1(a), the samples are divided into 40 slabs, and the periodic boundary condition is applied in the planar direction. The atoms in the 39th and 40th slabs are frozen, which is equivalent to fixing the two ends of the samples. The atoms in the first three and last three slabs of the remaining system are regarded as the heat sink and the heat source, respectively. This type of sample can more efficiently investigate the size effect than symmetrical systems.[18]

**Figure 1.** (a) Schematic illustration of the NEMD simulation method in hBNNSs. (b) Temperature profile across hBN in the steady-state conditions of the NEMD simulation. [View figure in PDF](manuscript.pdf#page=4).

A velocity-Verlet scheme is employed for all simulations to integrate the equations of motion with a time step of 0.25 fs. The entire procedure of numerical simulation comprises the following steps. First, energy minimization is performed using the conjugate gradient algorithm. Next, the relaxed system is equilibrated under the NVT ensemble at 300 K for 0.25 ns ($1 \times
10^{6}$steps). Then, the system is equilibrated in the NPT ensemble at 300 K and zero pressure for 0.25 ns ($1 \times 10^{6}$ steps). Subsequently, atoms in the 39th and 40th slabs are frozen by setting their velocities and the forces acting on them to zero. Meanwhile, the Nose--Hoover chain thermostats, with a relaxation time of 0.025 ps, are turning on at the heat sink and the source, setting the local temperature to 280 K and 320 K, respectively. This heating process lasts for about 1 ns ($4 \times 10^{6}$ steps) to ensure that the system reaches a non-equilibrium steady state where the heat current is independent of the elapsed time. Finally, another 1.5 ns ($6 \times 10^{6}$ steps) is required to measure the heat flux and the temperature profile for statistical analyses. When the steady state is established, a linear temperature profile can be observed, as is shown in Fig. 1(b). The temperature gradient along the transport direction can be found from the fitting line \[red line in Fig. 1(b)\]. In the steady state, the rate of energy added to or removed from the heat bath, $dE/dt$, is time independent and the sum of the two values is equal to zero, which indicates that the total energy is conserved. Then, the heat flux along the transport direction can be expressed as

$$
J_{x} = \frac{dE/dt}{A},\tag{1}
$$

 where $A$ is the cross-sectional area of the system perpendicular to the transport direction. Here, the thickness of the samples is assumed to be 0.335 nm, which is equal to the interlayer distance of bulk hBNNSs. The thermal conductivity ($\kappa$) can be calculated using Fourier's law,

$$
\kappa = -\frac{J_{x}}{dT/dx},\tag{2}
$$

 where $J_{x}$ and $dT/dx$ are the heat flux and the temperature gradient along the transport direction, respectively.

For pristine hBNNSs, we conduct five independent runs for each sample, with different sizes. For antisite-substituted hBN, ten randomly generated samples, with sizes of $50\times100\ \mathrm{nm}^{2}$---sufficient to demonstrate reduction in thermal conductivity---are independently simulated for each defect concentration, taking the randomness in the initial state of the samples into account. The average and the error estimates are obtained for the necessary physical quantities. The investigated antisite substitutions are schematically shown in Fig. 2. For neighboring substitution (NS), a pair of adjacent atoms exchange their sites. In contrast, a random pair of boron and nitrogen atoms swap their positions in random substitution (RS).

**Figure 2.** Schematics for antisite defects: (a) Neighboring substitution; (b) random substitution. [View figure in PDF](manuscript.pdf#page=6).

### Thermal transport in hBNNSs

Solid materials, for which most nano-scale heat transfer research is conducted, consist of free electrons and atoms bound in the lattice. Accordingly, thermal energy transport could occur owing to two effects: the migration of free electrons and lattice vibrational waves.[26] When using quantum mechanics, the lattice wave can be regarded as a quasiparticle, referred to as the phonon. Since hBN is an insulator, phonons are the only energy carriers. Therefore, heat transfer in hBNNSs can be understood using the simple kinetic theory for gases, which yields the following expression for thermal conductivity:

$$
\kappa = \sum_{i} C_{i} v_{i} l_{i},\tag{3}
$$

 where $C$, $v$, and $l$ are the specific heat, group velocity, and mean free path of phonon mode $i$, respectively. The specific heat can be described as

$$
C = \frac{k_{B}(\hbar\omega/k_{B}T)^{2}\exp(\hbar\omega/k_{B}T)}
           {\left[\exp(\hbar\omega/k_{B}T)-1\right]^{2}},\tag{4}
$$

 and the group velocity as

$$
v = \frac{d\omega}{dk}.\tag{5}
$$



### Phonon-dispersion curve

The phonon-dispersion curve can be derived directly from the MD simulation.[27] For each permissible wavevector $\bm{k}$, the velocity distribution in the reciprocal space is obtained using the following spatial Fourier transform:

$$
v_{\bm{k}}^{p}(t) = \sum_{j} v_{j}^{p}(t) e^{-i\bm{k}\cdot\bm{R}_{j}(t)},\tag{6}
$$

 where $j$ is the index of the unit cell, $\bm{R}_{j}$ is the position vector of a particular atom in unit cell $j$ at time $t$, and $p$ represents the velocity component---$x$, $y$, or $z$. For hBN, a unit cell consists of two particular atoms, so six components of reciprocal velocity can be obtained, indicating six branches in the phonon-dispersion relationship.

Then, the power spectral density (PSD) is given by the temporal Fourier transform of the reciprocal space velocity autocorrelation function (kVACF),[28]

$$
Z_{\bm{k}}^{p}(t) =
  \frac{\left\langle v_{\bm{k}}^{p}(0)v_{\bm{k}}^{p*}(t)\right\rangle}
       {\sum_{p}\left\langle v_{\bm{k}}^{p}(0)v_{\bm{k}}^{p*}(0)\right\rangle}.\tag{7}
$$

 The average implies the time average.

Once the PSD is calculated, the phonon frequencies corresponding to the given wavevector $\bm{k}$ are obtained through the positions of the peaks in the PSD.

### Phonon density of states

The phonon density of states (PDOS) is a powerful yet simple method of characterizing the phonon activities in materials. It can be calculated using the Fourier transform of the velocity autocorrelation function (VACF)[29] as

$$
\mathrm{PDOS}(\omega) = \frac{1}{\sqrt{2\pi}}\int_{0}^{\tau} e^{i\omega t}
  \sum_{j=1}^{N}
  \frac{\left\langle \bm{v}_{j}(t)\cdot\bm{v}_{j}(0)\right\rangle}
       {\left\langle \bm{v}_{j}(0)\cdot\bm{v}_{j}(0)\right\rangle}\,dt,\tag{8}
$$

 where $\omega$ is the phonon frequency, $\bm{v}_{j}(t)$ is the velocity vector of atom $j$ at time $t$, $j$ sums over the number of atoms ($N$), the angular bracket indicates the ensemble average, and $\tau$ is the correlation time we use to calculate the PDOS. In our research, $\tau$ is set to 5 ps to ensure that the VACF is independent of time. Furthermore, the PDOS is normalized, i.e., $\int \mathrm{PDOS}(\omega)\,d\omega = 1$, so that it can be regarded as the distribution function of the phonon modes.

### Participation ratio

The participation ratio is an effective way to demonstrate the extent of localization and can be calculated using the PDOS,[30, 31]

$$
\mathrm{PR}(\omega) = \frac{1}{N}
  \frac{\left(\sum_{i}\mathrm{PDOS}_{i}(\omega)^{2}\right)^{2}}
       {\sum_{i}\mathrm{PDOS}_{i}(\omega)^{4}},\tag{9}
$$

 where PR refers to the participation ratio, $\omega$ is the frequency, $N$ is the number of atoms, and PDOS($\omega$) is the PDOS of atom $i$ at relevant frequency. A phonon mode is localized when PR is $O(1/N)$; it is extended when PR is $O(1)$.

### Normal mode analysis

The phonon spectral energy density (SED), calculated directly from the MD simulation, involves the full anharmonicity of the interatomic interactions and other phonon scatterings simultaneously. Thus, the ability of normal mode analysis (NMA) to calculate the phonon-defect scattering rate is demonstrated to be superior to that of other methods.[32]

The time derivative of normal-mode coordinates at wavevector $\bm{k}$ and phonon branch $\nu$ can be calculated by

$$
\dot{q}(\bm{k},\nu,t) = \sum_{l,b,\alpha}^{3,n,N}
  \sqrt{\frac{m_{b}}{N}}\,\dot{u}_{\alpha}(l,b,t)e^{*}(\bm{k},\nu,b,\alpha)
  \times \exp\left[i\bm{k}\cdot\bm{r}_{o}(l,b)\right],\tag{10}
$$

 where $n$ is the number of atoms in the unit cell, $N$ is the number of unit cells, $m_{b}$ is the atomic mass of atom b, $\dot{u}_{\alpha}(l,b,t)$ is the $\alpha$th component of the velocity of atom b at unit cell $l$ and time instant $t$, and $e^{*}(\bm{k},\nu,b,\alpha)$ is the complex conjugate of the eigenvector associated with atom b and direction $\alpha$. $\bm{r}_{0}$ is the equilibrium position.

The SED is obtained by performing a Fourier transform on the time derivative of the normal-mode coordinates,

$$
\Phi(\bm{k},\nu,\omega) = \left|\mathcal{F}\left[\dot{q}(\bm{k},\nu,t)\right]\right|^{2}.\tag{11}
$$

 In addition, the phonon relaxation time $\tau$ can be obtained by fitting the SED curve using the Lorentzian function,

$$
\Phi(\bm{k},\nu,\omega) = \frac{I}{1+\left[\dfrac{\omega-\omega_{0}}{\gamma}\right]^{2}},\tag{12}
$$

 where $I$ is the peak intensity, $\omega_{0}$ is the frequency of the peak center, and $\gamma$ is the half-width at the half-maximum. Finally, $\tau$ at each wavevector $\bm{k}$, phonon branch $\nu$ and frequency $\omega$ is defined as follows:

$$
\tau(\bm{k},\nu,\omega) = \frac{1}{2\gamma}.\tag{13}
$$



## Results and discussion

### The extep potential

Here, we use the extep potential in our simulation since it is designed to detect defective hBNNSs. The correlation term involving the nearest neighbors and their chemical identities significantly improves the accuracy of bonding. The calculated lattice constant and bonding energy exactly match the experimental value.[24] However, this measure is never used in the calculation of thermal conductivity. Therefore, we first investigate the phonon-dispersion relationship along the high-symmetry path ($\Gamma-\mathrm{M}-\mathrm{K}-\Gamma$), which is shown in Fig. 3(a). Furthermore, Fig. 3(b) displays the group velocity derived from the phonon-dispersion curve according to Eq. (5).

**Figure 3.** (a) Phonon-dispersion curves of hBNNSs calculated directly from the MD simulation using the extep potential. The triangles and dots represent the MD simulation and experimental results, respectively. The upward-pointing triangles refer to the acoustic branches, while the downward-pointing ones refer to the optical branches. (b) The group velocity derived from the phonon-dispersion curves. The triangles denote the calculated results; the lines are the fitting curves. The data between MK are excluded owing to its sharp changes. [View figure in PDF](manuscript.pdf#page=10).

It is clear that the acoustic branches (LA, TA, ZA), particularly the LA branch, are in excellent agreement with the experimental results.[33] The out-of-plane optical (ZO) branch matches the experimental results around $\Gamma$. However, it slightly deviates around M and K. The extep potential overestimates the longitudinal and transverse optical (LO and TO) branches, especially around $\Gamma$. This type of problem is also found in some other Tersoff-like potentials.[20, 21] However, this does not affect the thermal-conductivity calculation owing to the comparatively low phonon group velocities. The phonon group velocities are 12.04 km/s and 19.12 km/s for TA and LA modes at the $\Gamma$ point, respectively, which is also consistent with the experiment results.[21]

### The thermal conductivity of pristine hBNNS

We perform NEMD simulations for pristine hBNNSs with the extep potential to investigate their thermal conductivity. No statistically significant difference between zigzag and armchair samples is found in terms of thermal conductivity, since periodic boundaries are applied in all directions. Therefore, we only post the results of zigzag-type samples, which are the same in our research.

The thermal conductivities of pristine hBNNSs of different lengths are shown in Fig. 4(a). The plots indicate that the thermal conductivity of nanosheets is very sensitive to their length. In our simulations, two ends of samples are suppressed, so the length in the transport direction is supposed to indicate the sample length in real experiments. Note that the LA and TA modes could be potential modes of heat transfer in hBNNSs owing to their high group velocity. A more considerable length would excite more long-wavelength (low-frequency) phonons to increase the thermal conductivity. Moreover, the physical boundary can scatter phonons, which decreases the average net distance travelled by them, i.e., the effective phonon mean free path. This could decrease the thermal conductivity.

**Figure 4.** (a) Thermal conductivity of pristine hBNNSs with different sizes. (b) The inverse of thermal conductivity as a function of the inverse of length. The red dashed line is the linear fitting curve. [View figure in PDF](manuscript.pdf#page=11).

We can obtain the bulk thermal conductivity of pristine hBN by extrapolating finite systems' conductivity values to an infinite limit through certain empirical expressions. An analysis by Schelling *et al*.[34] proposed the following extrapolation equation for it:

$$
\frac{1}{\kappa_{L}} = \frac{1}{\kappa_{\infty}}
  \left(\frac{\lambda}{L}+1\right),\tag{14}
$$

 where $\kappa_{\infty}$ is the bulk thermal conductivity, $\kappa_{L}$ is the thermal conductivity of an $L$-length sample, and $\lambda$ is the effective phonon mean free path. This extrapolation is valid to predict the bulk thermal conductivity of about 500 W/(mK) when the minimum sample length used in the linear extrapolation is more extensive than 260 nm.[35] Figure 4(b) shows a linear fitting to the NEMD data, giving a result of $\kappa_{\infty} = 471.58
\pm 30$ W/(mK) for the pristine hBNNS. Our result is close to $484^{+141}_{-24}$ W/(mK), the thermal conductivity of bi-layer hBN reported by Wang *et al*.,[36] and within the range of $751 \pm 340$ W/(mK) for monolayer hBNNS deduced by Cai *et al*.[6]

The phonon-dispersion relationship and the predicted bulk thermal conductivity indicate that the extep potential is reliable. In Sec. III C, we choose to use the extep potential to study heat transport in pristine and antisite-substituted hBNNSs.

### The impact of antisite substitutions on phonon transport

Next, we consider the impact of antisite substitutions on phonon transport. Figure 5 shows the thermal conductivity of hBNNSs as a function of defect concentration. The presence of antisite substitutions leads to a drastic reduction in the thermal conductivity of nanosheets. A concentration of only $0.2\ \mathrm{nm}^{-2}$ could halve the thermal conductivity. A similar tendency is also observed in other kinds of point defects.[13, 14, 15] At the same defect concentration, neighboring substitution imposes a less dramatic reduction of $\kappa$ than random substitution. This differential increases with defect concentration when the defect concentration is lower. As the defect concentration increases, the difference gradually stabilizes.

**Figure 5.** Thermal conductivity of antisite-substituted hBNNSs. The blue solid line with upward trilateral markers indicates neighboring substitution (NS). The red dashed line with downward trilateral markers denotes random substitution (RS). [View figure in PDF](manuscript.pdf#page=12).

As mentioned before, phonon activities determine the thermal transport properties of hBNNSs. To explore the cause of the decrease in thermal conductivity, we examine the PDOS of these samples. As shown in Fig. 6, increases in defect concentration soften the PDOS distribution. The characteristic peaks occur at almost the same frequency, yet the intensity decreases with increasing defect concentration.

**Figure 6.** PDOS curves of hBNNSs with different defect concentrations for (a) neighboring substitution (NS) and (b) random substitution (RS). [View figure in PDF](manuscript.pdf#page=13).

Furthermore, we can calculate the average specific heat through the PDOS from Eq. (4). The result shows that changes are less than 5% between the pristine hBN and the antisite-substituted hBN, with $1\mbox{-}\mathrm{nm}^{-2}$ defect concentration. In addition, the almost-unchanged shape and locations of characteristic peaks indicate few changes in the phonon-dispersion curves and, thus, the group velocities of every phonon mode. Therefore, based on Eq. (3), the diminution of thermal conductivity in the presence of defects is primarily ascribed to the reduction in the phonon mean free path.

We further investigated the phonon participation ratio to understand the mechanism for the reduced phonon mean free path. The PDOS shows the distribution of the phonon modes. However, not all phonon modes play the same role in heat conduction. Phonon propagation could be localized by impurities or defects.[30] Localized phonons can hardly move, so they are not energy carriers. As a result, the effective phonon mean free path is reduced.

In theory, phonons are either extended or localized. Practically, however, they are an intermediate between the two. In such instances, the participation ratio could qualify the intensity of localization. Figure 7 compares the participation ratio of antisite-substituted hBNNS at different defect concentrations. It is clear that the presence of defects sharply decreases the participation ratio at a frequency of around 380 cm$^{-1}$, making these phonon modes transform from extended to localized. Furthermore, for random substitution, phonons around 1200 cm$^{-1}$ are localized. However, in contrast, phonon modes at frequencies lower than 1200 cm$^{-1}$ are slightly weakened in neighboring substitution, while phonon modes at frequencies higher than 1200 cm$^{-1}$ are localized. Interestingly, localized phonon modes are around the critical frequency of ZA/ZO and LA/TO, which are $(\mathrm{ZA}_{K}+\mathrm{ZO}_{K})/2$ and $(\mathrm{LA}_{M}+\mathrm{TO}_{K})/2$ in Fig. 3(a), along with some phonon modes in the LA and TA branches. Furthermore, these phonon modes make up the trough of the PDOS curve as well. As shown in Fig. 2, a pair of random substitutions will produce a B$_{4}$ group and a N$_{4}$ group, while a pair of neighboring substitutions will produce a B$_{3}$N group and a N$_{3}$B group. In comparison, the phonon modes of the ZA, ZO, and TO branches around the K point, and some phonon modes of the LA and TA branches are localized by the B$_{3}$X and N$_{3}$B groups; X can be B or N. The phonon modes of the LA branch around the M point are localized by the B$_{4}$ and N$_{4}$ groups. Note that the $\mathrm{ZA}_{K}$, $\mathrm{ZO}_{K}$, $\mathrm{LA}_{M}$, and $\mathrm{TO}_{K}$ modes have low group velocities, as shown in Fig. 3(b), and low distributions, as shown in Fig. 6. Consequently, the localization of these phonon modes does not play a significant role in the decrease of $\kappa$.

**Figure 7.** Participation ratio of hBNNSs with different defect concentrations for (a) neighboring substitution (NS) and (b) random substitution (RS). The black dotted line is the PDOS curve of a pristine hBNNS. [View figure in PDF](manuscript.pdf#page=15).

To further investigate the exact phonon modes that are affected, normal-mode analysis is conducted on pristine and defective samples. Figure 8 shows the relaxation time ($\tau$) of pristine and defective hBNNSs at a $0.18\ \mathrm{cm}^{-2}$ defect concentration for each branch. The ZA branch seems to be affected much more than any other branch. Furthermore, the introduction of antisite defects reduces the relaxation time from 8--30 ps to 4--30 ps for RS and 5--16 ps for NS. Furthermore, the RS samples' relaxation time is larger than that of the NS samples and even more extensive than that of pristine samples at low frequencies (lower than 100 cm$^{-1}$). For higher frequencies (100--300 cm$^{-1}$), the RS samples' relaxation time is slightly lower than that of the NS samples, and they are all smaller to those of the pristine hBNNS. The relaxation time of a few phonon modes in the TA and LA branches, around 270--480 cm$^{-1}$, which is fully localized, is sharply reduced. For the ZO branch, the phonon modes around 550--700 cm$^{-1}$ show recognizable changes. All phonon modes in the TO and LO branches are affected to some extent. For other phonon modes, the relaxation time of defective samples is close to that of pristine samples. These changes are similar to the changes in PR, other than the phonon modes around 1200 cm$^{-1}$. Since few phonon modes exist with such a frequency, a small change can lead to a considerable difference overall. Consequently, the localization of phonon modes accounts for the reduction in thermal conductivity under such conditions.

**Figure 8.** Relaxation time ($\tau$) of pristine and defective hBNNSs with a $0.18\ \mathrm{cm}^{-2}$ defect concentration for each branch, as a function of frequency along the $\Gamma-\mathrm{M}-\mathrm{K}-\Gamma$ path. The solid black circle denotes the pristine hBNNS. The solid magenta downward triangle represents neighboring-substituted samples and the open blue upward triangle represents random-substituted samples. (a) ZA branch, (b) TA branch, (c) LA branch, (d) ZO branch, and (e) TO and LO branches. The TO and LO branches are grouped together since it is difficult to differentiate them. [View figure in PDF](manuscript.pdf#page=16).

The relaxation times ($\tau$) of pristine and defective hBNNSs at a $0.54\ \mathrm{cm}^{-2}$ defect concentration are shown in Fig. 9. For all phonon modes, the relaxation time is significantly decreased. In descending order, $\tau$ for different samples is as follows: pristine $>$ NS $>$ RS. The PR at this defect concentration differs very little from sample to sample, with defect concentrations larger than $0.36\ \mathrm{cm}^{-2}$. However, the relaxation time and thermal conductivity continue to decrease. Note that the phonon-defect scattering would also reduce the phonon mean free path. In this case, the primary cause for reduction in thermal conductivity should be phonon-defect scattering, which affects all phonon modes.

**Figure 9.** Relaxation time ($\tau$) of pristine and defective hBNNSs at a $0.54\ \mathrm{cm}^{-2}$ defect concentration for each branch, as a function of frequency along the $\Gamma-\mathrm{M}-\mathrm{K}-\Gamma$ path. The solid black circle denotes the pristine hBNNS. The solid magenta downward triangles represent neighboring-substituted samples, and the open blue upward triangles represent random-substituted samples. (a) ZA branch, (b) TA branch, (c) LA branch, (d) ZO branch, and (e) TO and LO branches. The TO and LO branches are grouped together since they are difficult to differentiate. [View figure in PDF](manuscript.pdf#page=17).

As mentioned above, the decrease in the mean free path owing to localization and phonon scattering is the immediate cause of the decrease in thermal conductivity. Therefore, we finally study the changes in the mean free path according to antisite defects. The mean free path can be calculated from the relaxation time $\tau$ and group velocity $v_{g}$ as follows:

$$
\lambda = v_{g}\tau.\tag{15}
$$

 The cumulative distribution of the mean free path is displayed in Fig. 10. The introduction of antisite defects reduces the mean free path. For pristine hBNNSs, the mean free path ranges from 2 nm to 400 nm. The range is 0.5 nm to 400 nm for NS samples and 1 nm to 30 nm for RS samples. These two kinds of antisite defects affect the mean free path in different ways. The upper bound of the phonon mean free path is decreased by RS, while NS diminishes the lower bound. In other words, RS has a larger effect on the phonon modes with long mean free paths, while NS affects the phonon modes with various mean free paths to the same extent.

**Figure 10.** Cumulative distribution of pristine and antisite-substituted samples with different defect concentrations. The solid lines represent NS, while the dashed lines represent RS. [View figure in PDF](manuscript.pdf#page=19).

## Conclusion

In summary, we used non-equilibrium MD modeling to study the thermal transport in pristine and antisite-substituted hBNNSs. The extep potential is employed in our study. Our calculations investigated the phonon-distribution relation directly from MD simulation, along with the size effect of hBNNS, predicting the thermal conductivity of bulk pristine hBN to be 471.58 $\pm$ 30 W/(mK). Our results are consistent with the experimental results, which indicate that the extep potential and our other findings are reliable. Then, we studied the effect of antisite substitutions on thermal transport. Even a concentration of $0.2\ \mathrm{nm}^{-2}$ could reduce the thermal conductivity by half. Neighboring substitution leads to a smaller reduction in thermal conductivity in comparison to random substitution.

The almost-unchanged PDOS curves prove that the decrease in $\kappa$ arises owing to the restricted phonon mean free path. From the examination of the participation ratio, it is clear that the phonon modes of the ZA, ZO, and TO branches around K point are sharply localized by both antisite defects and random substitution. In contrast, the phonon modes of the LA branch around the M point are only localized by random substitution. However, these phonon modes have small group velocities and low distributions. Therefore, the localization of these phonon modes does not play an important role in the decrease of $\kappa$.

Further investigations through the normal-mode analysis indicated that changes in PR are consistent with changes in relaxation time when the defect concentration is low. At higher defect concentrations, PR shows little change while the thermal conductivity and the relaxation time of all phonon modes keep decreasing. This makes it clear that localization is the primary cause of thermal conductivity reductions when the defect concentration is low. For higher defect concentrations, the primary cause for reduction in thermal conductivity is the phonon-defect scattering of all phonon modes. The changes in the phonon mean free path are finally studied. The introduction of antisite defects reduces the mean free path. Furthermore, different kinds of antisite substitution affect the mean free path in different ways. Random substitutions affect the phonon modes more---with a long mean free path---while neighboring substitution affects the phonon modes with various mean free paths to the same extent.

We hope that our research could provide insight into the phonon transport in defective hBNNSs and facilitate future studies on the thermal management of electronic devices.

## Acknowledgments

The author(s) disclosed receipt of the following financial support for the research, authorship, and/or publication of this article. The authors acknowledge financial support provided by the National Natural Science Foundation of China (Grant No. 52076048), the Guangxi Natural Science Foundation (Grant Nos. 2017JJA160108 and 2019JJG160011), Guangxi Colleges and Universities Program of Innovative Research Team and Outstanding Talent, and the Innovation Project of GUET Graduate Education (2020YCXS006).

## Data availability

The data that support the findings of this study are available from the corresponding author upon reasonable request.

## References

1.  Z. C. Xia and Y. H. Xue, *Preparation of Metallic Materials for Electronic Packaging Based on Space Environment* (IEEE, New York, 2018).

2.  W. Cai, A. L. Moore, Y. Zhu, X. Li, S. Chen, L. Shi, and R. S. Ruoff, *Nano Lett.* **10**(5), 1645--1651 (2010).

3.  J.-U. Lee, D. Yoon, H. Kim, S. W. Lee, and H. Cheong, *Phys. Rev. B* **83**(8), 081419 (2011).

4.  H. Malekpour, P. Ramnani, S. Srinivasan, G. Balasubramanian, D. L. Nika, A. Mulchandani, R. K. Lake, and A. A. Balandin, *Nanoscale* **8**(30), 14608--14616 (2016).

5.  X. Xu, L. F. C. Pereira, Y. Wang, J. Wu, K. Zhang, X. Zhao, S. Bae, C. Tinh Bui, R. Xie, J. T. L. Thong, B. H. Hong, K. P. Loh, D. Donadio, B. Li, and B. Özyilmaz, *Nat. Commun.* **5**(1), 3689 (2014).

6.  Q. R. Cai, D. Scullion, W. Gan, A. Falin, S. Y. Zhang, K. Watanabe, T. Taniguchi, Y. Chen, E. J. G. Santos, and L. H. Li, *Sci. Adv.* **5**(6), eaav0129 (2019).

7.  L. H. Li and Y. Chen, *Adv. Funct. Mater.* **26** (16), 2594--2608 (2016).

8.  L. H. Li, J. Cervenka, K. Watanabe, T. Taniguchi, and Y. Chen, *ACS Nano* **8**(2), 1457--1462 (2014).

9.  R. Kumar, G. Rajasekaran, and A. Parashar, *Nanotechnology* **27**(8), 085706 (2016).

10. A. Falin, Q. Cai, E. J. G. Santos, D. Scullion, D. Qian, R. Zhang, Z. Yang, S. Huang, K. Watanabe, T. Taniguchi, M. R. Barnett, Y. Chen, R. S. Ruoff, and L. H. Li, *Nat. Commun.* **8**(1), 15815 (2017).

11. J. H. Crawford and L. M. Slifkin, *Point Defects in Solids: General and Ionic Crystals* (Springer Science & Business Media, 2013).

12. H. I. Rasool, C. Ophus, and A. Zettl, *Adv. Mater.* **27**(38), 5771--5777 (2015).

13. A. I. Khan, R. Paul, and S. Subrina, *RSC Adv.* **7**(71), 44780--44787 (2017).

14. A. Tabarraei, *Comput. Mater. Sci.* **108**, 66--71 (2015).

15. N. N. Yang, X. L. Zeng, J. B. Lu, R. Sun, and C. P. Wong, *Appl. Phys. Lett.* **113**(17), 171904 (2018).

16. T. Zhu and E. Ertekin, *Phys. Rev. B* **90**(19), 195209 (2014).

17. T. Iwata and K. Shintani, *Phys. Chem. Chem. Phys.* **20**(7), 5217--5226 (2018).

18. H. Dong, P. Hirvonen, Z. Fan, and T. Ala-Nissila, *Phys. Chem. Chem. Phys.* **20**(38), 24602--24612 (2018).

19. B. Mortazavi, L. F. C. Pereira, J.-W. Jiang, and T. Rabczuk, *Sci. Rep.* **5**, 13228 (2015).

20. C. Sevik, A. Kinaci, J. B. Haskins, and T. Çağın, *Phys. Rev. B* **84**(8), 085409 (2011).

21. L. Lindsay and D. A. Broido, *Phys. Rev. B* **84**(15), 155421 (2011).

22. K. Albe and W. Möller, *Comput. Mater. Sci.* **10**(1), 111--115 (1998).

23. A. Kınacı, J. B. Haskins, C. Sevik, and T. Çağın, *Phys. Rev. B* **86**(11), 115410 (2012).

24. J. H. Los, J. M. H. Kroes, K. Albe, R. M. Gordillo, M. I. Katsnelson, and A. Fasolino, *Phys. Rev. B* **96**(18), 184108 (2017).

25. S. Plimpton, *J. Comput. Phys.* **117**(1), 1--19 (1995).

26. T. L. Bergman, F. P. Incropera, D. P. DeWitt, and A. S. Lavine, *Fundamentals of Heat and Mass Transfer* (John Wiley & Sons, 2011).

27. E. N. Koukaras, G. Kalosakas, C. Galiotis, and K. Papagelis, *Sci. Rep.* **5**, 9 (2015).

28. S. L. Marple, Jr., and W. M. Carey, *Digital Spectral Analysis with Applications* (Acoustical Society of America, 1989).

29. J. M. Dickey and A. Paskin, *J. Phys. Rev.* **188**(3), 1407--1418 (1969).

30. G. C. Loh, E. H. T. Teo, and B. K. Tay, *Diam. Relat. Mater.* **23**, 88--92 (2012).

31. S. E. Burkov, B. E. C. Koltenbah, and L. W. Bruch, *Phys. Rev. B* **53**(21), 14179 (1996).

32. T. Feng, X. Ruan, Z. Ye, and B. Cao, *Phys. Rev. B* **91**(22), 224301 (2015).

33. J. Serrano, A. Bosak, R. Arenal, M. Krisch, K. Watanabe, T. Taniguchi, H. Kanda, A. Rubio, and L. Wirtz, *Phys. Rev. Lett.* **98**(9), 095503 (2007).

34. P. K. Schelling, S. R. Phillpot, and P. Keblinski, *Phys. Rev. B* **65**(14), 144306 (2002).

35. D. P. Sellan, E. S. Landry, J. E. Turney, A. J. McGaughey, and C. H. Amon, *Phys. Rev. B* **81**(21), 214305 (2010).

36. C. Wang, J. Guo, L. Dong, A. Aiyiti, X. Xu, and B. Li, *Sci. Rep.* **6**, 25334 (2016).
