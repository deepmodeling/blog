---
title: "What Can DP Do Too? Extending Molecular Simulations at Coupled-Cluster Accuracy to Liquid Water and Ice"
date: 2026-12-18
categories:
- DeePMD-kit
---

At atmospheric pressure, the density of liquid water first increases and then decreases with temperature, while ice Ih has a lower density than liquid water. Describing these phenomena requires a model that gives reasonable intermolecular interactions and hydrogen-bond structures simultaneously at different temperatures. High-level coupled-cluster theory can provide quantum references for molecular interactions, but solving it step by step for many water molecules is computationally expensive.


<!-- more -->
A team led by Jinfeng Liu at China Pharmaceutical University and Xiao He at East China Normal University published a paper in Journal of Chemical Information and Modeling titled “Coupled-Cluster Theory for Water Empowered by Quantum Fragmentation and Deep Learning.” The study combines quantum fragmentation, active learning, and model training with DeePMD-kit: it first fits a relatively large set of CCD reference configurations and then fine-tunes with a smaller amount of CCSD(T) data to obtain the DP-CC potential. The simulations examine the structure, dynamics, and temperature dependence of density for liquid water and ice Ih.

## From Quantum Fragmentation to a DeePMD-kit Water Model

The paper uses the electrostatically embedded generalized molecular fragmentation (EE-GMF) method to generate reference data, with condensed-phase water systems as the training set. Fragmentation decomposes the quantum calculation of a condensed-phase configuration into molecular fragments and their combinations while accounting for the electrostatic effects of the surrounding environment. The reference energies and forces of condensed-phase systems are obtained from fragmentation calculations and then used to fit the neural network potential.

Training is divided into two stages. The first stage uses CCD, i.e., coupled-cluster doubles data. Figure 1 shows that active learning first trains multiple models on existing data, then runs exploration trajectories, and screens configurations for labeling based on the disagreement of force predictions among models. The base training set finally contains 7,756 configurations. Then, configurations are selected from candidate structures for higher-level CCSD(T) calculations, yielding 377 reference configurations for fine-tuning. When generating this reference dataset, the study recalculates the one-body and two-body contributions in the fragmentation expansion at the CCSD(T) level, while the three-body contributions continue to use CCD results.

 

<center><img src="https://dp-public.oss-cn-beijing.aliyuncs.com/community/Blog%20Files/DeePMD-kit_2026_12_18/pic5.png" pic_center width="100%" height="100%" /></center>

Figure 1. The overall illustration of the proposed DP-CC approach in generating the potential energy surface of liquid water. a, The workflow of building the DP-CC potential by combining the EE-GMF fragmentation and neural networks methods through an active learning scheme. b, The neural network architecture that generates the potential energy surface. c, The active learning iteration process to generate the reference data set needed for neural network training. d, Finetuning the foundation CCD neural network potential to the CCSD(T) level of theory. (Original paper Figure 1)

DeePMD-kit is responsible for fitting the potential energy surface. The paper adopts a deep potential model with an attention mechanism, representing the total energy as a sum of local atomic energies. The embedding network maps neighbor coordinates to local descriptors, and the fitting network outputs energies from them. On 500 independent CCD test configurations, the first-stage model gives a mean absolute energy error of 0.6 meV/atom and a force error of 0.04 eV/Å. In the second stage, starting from the pretrained CCD model, the model is fine-tuned for 10⁵ steps using higher-level reference data. Fine-tuning updates only the last two hidden layers and the output layer of the fitting network; the remaining parameters retain their pretrained values.

Whether fine-tuning is effective depends on whether the potential energy surface can follow energy variations among different configurations. The paper compares DP-CC with EE-GMF/CCSD(T) for energies and forces, and separately checks relative energies. After setting a common reference configuration as the zero point, the model can still follow the reference energy changes among condensed-phase water configurations. Subsequent simulations use this potential energy surface as input for classical and quantum dynamics calculations, respectively.

## From Water-Molecule Neighbors to Temperature Scans

At 300 K, the study calculates oxygen–oxygen, oxygen–hydrogen, and hydrogen–hydrogen radial distribution functions for a system containing 256 water molecules and compares them with diffraction experiments. The oxygen–oxygen distribution reflects the spatial arrangement of neighboring water molecules; both classical and quantum calculations reproduce the position and intensity of the first experimental peak. The paper also compares structural, dynamical, and vibrational properties to evaluate how well the potential describes different observables of liquid water.

Figure 2 presents the density curves at atmospheric pressure. The calculated density of liquid water increases with temperature at the low-temperature end, reaches a maximum, and then decreases. DP-CC gives a temperature of maximum density of about 280 K, and the literature experimental value is about 277 K. Table 2 in the original paper lists two different comparison points. At 300 K, classical simulation gives 0.995 g/cm³, quantum simulation gives 0.999 g/cm³, and the experimental reference value is 0.997 g/cm³. At their respective density maxima, the maximum densities from classical and quantum simulations are 0.996 and 1.002 g/cm³, respectively. In the low-temperature region of liquid water, quantum simulation gives a higher density, and its difference from classical simulation widens as the temperature decreases. Figure 2b places side by side results from other potentials cited in the paper to compare density trends among different models.

 

<center><img src="https://dp-public.oss-cn-beijing.aliyuncs.com/community/Blog%20Files/DeePMD-kit_2026_12_18/pic9.png" pic_center width="100%" height="100%" /></center>

Figure 2. Density profiles of liquid water and ice Ih over temperature. a, Classical and quantum simulated density profile of liquid water and ice Ih over temperature at atmospheric pressure with the DP-CC potential, in comparison with the experimental data taken from ref 72. b, Previous classical simulated densities with the DP-MP2 potential obtained from ref 37 and MB-pol potentials obtained from ref 52. (Original paper Figure 5)

The study also applies the model to ice Ih. At 190 K, the classical simulation density is 0.920 g/mL, and the experimental value is 0.924 g/mL. Within the temperature range of ice Ih examined in the paper, including nuclear quantum effects brings the simulated density closer to experiment. For example, at 270 K, classical and quantum simulations give 0.906 and 0.910 g/mL, respectively, while the experimental value is 0.917 g/mL.

The density changes are also supported by local structural evidence from Figure 6 of the original paper. The study counts hydrogen bonds according to geometric criteria: an oxygen–oxygen distance below 3.5 Å and a hydrogen-bond deviation angle below 30°. In classical simulations at atmospheric pressure, as the temperature increases from 240 K to 350 K, the most probable oxygen–oxygen distance increases from about 2.78 Å to about 2.83 Å, and the most probable deviation angle increases from about 8° to about 12°. The angular distribution also broadens, indicating that the geometric constraints on hydrogen bonds weaken upon heating.

The paper further counts the number of hydrogen bonds in water. In the same classical simulations, the proportion of water molecules acting as double hydrogen-bond donors decreases from 91.5% at 240 K to 65.3% at 350 K, while the proportion of single hydrogen-bond donors increases from 8.1% to 30.6%. These statistics show that within the temperature range of the density scan, not only does the average volume change, but the proportions of local hydrogen-bond configurations also change with temperature.

## How Nuclear Quantum Effects Change the Motion of Water Molecules

The study computes diffusion coefficients from the mean squared displacement of water molecules and applies a finite-size correction. At 300 K, the corrected diffusion coefficients from classical and quantum simulations are 0.264 and 0.294 Å²/ps, respectively, and the experimental reference value is about 0.246 Å²/ps. In this comparison, including nuclear quantum effects speeds up water diffusion while increasing the deviation of the simulated value from experiment. Thus, the same potential must be assessed separately for density and dynamics.

As temperature increases, the diffusion coefficients from classical and quantum simulations gradually converge. At 370 K, the quantum simulation gives 0.879 Å²/ps and the classical simulation gives 0.870 Å²/ps. The paper links the shrinking difference to the fact that translational motion becomes increasingly dominated by thermal motion, and points out that nuclear quantum effects have a more pronounced influence on liquid water dynamics at room temperature and below.

## When Ice and Water Coexist, Which Way Does the Interface Move?

The paper further starts from a system in which liquid water and ice Ih coexist and directly runs molecular dynamics to estimate the phase-transition temperature. At 260 K, the entire system freezes into ice within nanoseconds; at 280 K, the ice region melts completely. At 270 K, different repeated trajectories either freeze or melt, and on this basis the paper estimates the model's melting point at about 270 K, compared with the experimental value of 273.15 K.

During the phase transition, density and potential energy change in opposite directions along the phase-change pathway. At 260 K, the system density decreases from about 0.94 g/mL in the initial coexisting state to about 0.91 g/mL in the solid state, while the potential energy also decreases. At 280 K, the density rises toward about 1.0 g/mL for liquid water, and the potential energy increases accordingly. The paper uses these changes to test how well the potential describes the ice–water phase transition and its energy changes.

Using the same potential for classical and quantum simulations allows the paper to compare nuclear quantum effects separately for different observables. At 270 K, including this effect brings the density of ice Ih closer to experiment, while at 300 K the size-corrected diffusion coefficient of liquid water deviates further from experiment. These two sets of results correspond to equilibrium density and dynamics, respectively, indicating that validating a water model requires preserving the comparison metrics and temperature conditions.

## Summary

The reference accuracy of DP-CC comes from coupled-cluster calculations after quantum fragmentation, and DeePMD-kit converts these reference data into a potential usable for molecular dynamics through pretraining and fine-tuning. The paper tests this workflow with structural and density data for liquid water and ice Ih. The current validation mainly covers liquid water and ice Ih; other ice phases, high-pressure water, and heterogeneous water environments still require expanded training data and validation.

Article link:

https://doi.org/10.1021/acs.jcim.6c01715