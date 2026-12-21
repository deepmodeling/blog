---
title: "What Can DP Do Too? Tracking Hydrogen Diffusion and Trapping at W–ZrC Interfaces under Tension"
date: 2026-12-21
categories:
- DeePMD-kit
---

Tungsten is widely regarded as one of the most promising candidate materials for plasma-facing components in fusion devices, but once hydrogen enters the material it may migrate or reside near defects, second phases, and interfaces. In zirconium carbide dispersion-strengthened tungsten, W–ZrC interfaces may alter the tensile response of the material and may also serve as hydrogen trapping sites. Experiments find it difficult to track interfacial hydrogen atom-by-atom directly; first-principles calculations can provide local energies but cannot easily cover long diffusion trajectories. To understand how applied tensile strain affects hydrogen motion, an interatomic interaction model capable of treating W, Zr, C, and H simultaneously is needed.


<!-- more -->
Wu Xuebang's team at the Institute of Solid State Physics, Hefei Institutes of Physical Science, Chinese Academy of Sciences, published a research paper in *Journal of Nuclear Materials* titled “A deep learning W-Zr-C-H quaternary interatomic potential for simulating H behaviors at W-ZrC interfaces,” in which they trained a quaternary deep potential with DeePMD-kit to study the coherent W–ZrC interface with Baker–Nutting orientation. The simulations show that tensile strain increases the activation energy for hydrogen diffusion at the defect-free interface and keeps hydrogen trapping by interfacial tungsten vacancies stable up to higher temperatures; these conclusions are limited to the interface model established and validated in the paper.

## Why All Four Elements Need to Be Put into the Same Potential

The B–N-oriented interface studied in the paper brings the (100) planes of W and ZrC into contact. Hydrogen may diffuse in bulk W or ZrC, move along the interface, or be trapped by W vacancies. Existing W–Zr–C potentials can address some interfacial mechanical problems but cannot directly treat hydrogen; using only a W–H potential lacks zirconium carbide and cross-interface interactions. Therefore, the study included bulk phases, vacancies, interstitial hydrogen, stacking faults, and hydrogen-containing interface configurations in the quaternary training scope.

The model development followed a cycle of training, structural exploration, and first-principles labeling. Molecular dynamics in the exploration stage generated candidate structures, and differences in atomic-force predictions among multiple models were used to screen configurations requiring additional labeling. The training data also included hydrogen diffusion paths in ZrC, jumps between tetrahedral interstitial sites at the B–N interface, and structures containing interfacial W vacancies. The resulting dataset serves both interfacial strength and hydrogen migration problems, avoiding direct application of a model designed only for ideal bulk phases to defective interfaces.

## How DeePMD-kit Supports Calculations of Interfacial Hydrogen Behavior

Section 2.1 of the paper explicitly states that the interatomic potential was trained with DeePMD-kit; DP-GEN organized training, phase-space exploration, and labeling, LAMMPS performed molecular dynamics, and VASP provided density functional theory reference data. The model outputs structural energy, atomic forces, and virial quantities, which determine atomic motion in subsequent simulations. The descriptor used combines the two-body embedding se\_e2\_a of DeepPot-SE with the three-body embedding se\_e3, which includes explicit bond-angle information, to describe the complex local environments of W, Zr, C, and H near the interface.

The study did not evaluate the model solely by training error, but instead compared bulk properties, interfacial energy, vacancy formation energy, stacking fault energy, tensile stress–strain response, and hydrogen occupancy and diffusion item by item with first-principles or existing data. The paper points out that for the interfacial W vacancy formation energy, the potential is consistent with first-principles trends; for the C vacancy formation energy, predictions of the compared potentials still deviate. Therefore, the subsequent discussion focuses on hydrogen trapping by W vacancies and the B–N coherent interface, where validation is more adequate, and cannot be generalized to all defect types as equally accurate.

The tensile tests also provide a stricter comparison than single-point energies: the potential in the paper generally reproduces the first-principles interfacial stress–strain curve, although it slightly overestimates the ultimate tensile strain; both methods predict that fracture occurs within the ZrC phase. When the temperature is further increased, the stress at a given strain in the simulation decreases with increasing temperature. These mechanical comparisons help define the potential's ability to describe the stressed state of the coherent interface, but they do not imply that the simulation directly measures the fracture process of experimental samples.

Before hydrogen enters the interface, the study also examined its stable positions and migration in the bulk phases on both sides. The potential predicts that the tetrahedral interstitial site in W and the Tri-2 site in ZrC are relatively stable hydrogen sites, in agreement with first-principles comparisons; segregation-energy calculations at different interface positions show that hydrogen tends to accumulate at the B–N interface, with the most stable candidate site located at a 3W1Zr tetrahedral interstitial site near the geometric interface. These static energy results provide a basis for subsequently selecting the starting point of hydrogen diffusion and the comparison with W-vacancy trapping.

## Defect-Free Interface: Tension Changes In-Plane Hydrogen Migration

Hydrogen starts from the 3W1Zr tetrahedral interstitial site at the interface and hops between adjacent sites at the B–N interface. Using a 577-atom interface model, the study compared no strain, 2.5%, and 7.5% tensile strain, equilibrating for 10 ps at the target temperature and then collecting diffusion trajectories for 1 ns. The paper also extended the runs to 2 ns to check time convergence, and the resulting diffusion coefficients and strain trends were consistent within statistical fluctuations. Under all strains, the trajectories show that hydrogen moves mainly in the interface plane, rather than significantly across the interface normal direction.

The mean squared displacement as a function of time and Arrhenius fitting give the diffusion activation energies (see Figure 1). Under no strain, 2.5%, and 7.5% tension, the activation energies are 0.24, 0.26, and 0.45 eV, respectively. The paper also reports that the prefactor for normal diffusion is three to five orders of magnitude lower than those for the two in-plane directions, further quantifying the quasi-two-dimensional diffusion character. Tensile strain does not turn hydrogen into another dominant path; it raises the effective barrier of the existing interfacial hopping path, reducing the diffusion coefficient at a given temperature.

<center><img src="https://dp-public.oss-cn-beijing.aliyuncs.com/community/Blog%20Files/DeePMD-kit_2026_12_21/pic8.png" pic_center width="100%" height="100%" /></center>

Figure 1. H diffusion at the W–ZrC interfaces: (a–c) MSDs and (d) Arrhenius fitting for H diffusion at the interface under various strains. (Original paper Fig. 12)

This activation energy is not the single transition-state barrier of a single hop. The paper explains that different local hopping steps exist between adjacent interstitial sites at the interface; taking the strain-free case as an example, the two-step migration barriers cited in the text are 0.36 and 0.15 eV, while the 0.24 eV obtained from finite-temperature trajectories is the Arrhenius fitting result for overall diffusion. Only by distinguishing the local energy path from the trajectory statistics can one correctly understand what “tension hinders diffusion” means.

## Interfacial Tungsten Vacancies: How High a Temperature Can They Still Trap Hydrogen?

A tungsten vacancy provides hydrogen with a local environment different from that of the perfect interface. The paper compares the B–N model containing an interfacial W vacancy with an isolated W vacancy in pure W. Near the interfacial vacancy, the mean squared displacement of hydrogen at lower temperatures is small, indicating that it is bound by the vacancy; upon heating, hydrogen can leave the vacancy and move along the interface instead (see Figure 2). This process differs from the isolated vacancy in pure W: within the 600–1500 K range examined in the paper, the latter continues to trap hydrogen.

<center><img src="https://dp-public.oss-cn-beijing.aliyuncs.com/community/Blog%20Files/DeePMD-kit_2026_12_21/pic11.png" pic_center width="100%" height="100%" /></center>

Figure 2. (a–c) MSDs of H diffusion at the B–N interface with a W vacancy under various strain states and temperatures. Transition temperatures for ε = 0, 0.025, and 0.075 are within (800 K, 1000 K), (1000 K, 1250 K), and (1250 K, 1500 K), respectively. (d) MSDs of H diffusion in an isolated W vacancy at various temperatures. (Original paper Fig. 13)

The temperature interval over which the interfacial vacancy changes from trapping to releasing hydrogen also increases with tension. In the order of no strain, 2.5%, and 7.5%, the paper gives intervals of 800–1000 K, 1000–1250 K, and 1250–1500 K, respectively. The larger the strain, the higher the temperature required for hydrogen to clearly escape from the interfacial vacancy; the paper therefore concludes that tension enhances hydrogen trapping by this defect. These temperatures are transition intervals under finite simulation conditions, not a single precise critical temperature.

## Summary

This study used DeePMD-kit to build a W–Zr–C–H quaternary potential, making it possible to compare the tensile response, hydrogen diffusion, and vacancy trapping at the B–N coherent W–ZrC interface within the same atomic model. The simulations show that tension raises the effective activation energy for in-plane hydrogen diffusion at the interface and also raises the temperature interval required for interfacial tungsten vacancies to release hydrogen. The paper limits the model's valid range to the validated bulk phases, oriented interface, strain, and point-defect conditions.

Article link:

https://doi.org/10.1016/j.jnucmat.2026.157056