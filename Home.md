[[mices]]
Minimal Complexity Earth Simulator (MiCES)
------------------------------------------

This study uses a simple model emulator developed by the authors in
MATLAB to predict the global mean response of CESM to an emissions
scenario, a simple energy balance representation of the Earth’s
temperature and carbon cycle response. The model is open-source and
freely available at the MiCES github repository
(`https://github.com/benmsanderson/mices`).

image:mices.pdf[An illustration of the logic flow in the MiCES simple
model]

The core of the model is a set of five differential equations. The first
describes the evolution of the atmospheric temperature:

latexmath:[\[\begin{aligned}
\frac{\partial T_a}{\partial t}(t)&=\frac{1}{\kappa_l}6.3\cdot log(C_a(t)/C_a(0))+F(t)-\lambda \cdot T_a(t))-D_{o} \cdot (T_a-T_o) \label{eq:1}\end{aligned}\]]

where latexmath:[$t$] is time, latexmath:[$T_a$] and latexmath:[$T_o$]
are the atmospheric and ocean temperatures, latexmath:[$F(t)$] is the
sum of all non-COlatexmath:[$_2$] forcing, latexmath:[$\kappa_l$] is the
thermal heat capacity of the land surface, latexmath:[$C_a$] is the
atmospheric carbon content in Pg, latexmath:[$\lambda$] the climate
sensitivity parameter in (Klatexmath:[$^{-1}$]) and latexmath:[$D_{o}$]
is the thermal diffusion-like coupling parameter between the atmosphere
and the shallow ocean.

The second equation describes the evolution of the atmospheric carbon
content: latexmath:[\[\begin{aligned}
\frac{\partial C_a}{\partial t}(t)&=\frac{E(t)-(\gamma_l+\gamma_o) \cdot \frac{\partial T_a}{\partial t}(t) \cdot (1+\delta T_a)}{1+\alpha(\beta_l)}-\beta_o(\alpha C_a-\rho_o C_o), \label{eq:2}\end{aligned}\]]
where latexmath:[$E(t)$] is the carbon emissions at time latexmath:[$t$]
in Pg, latexmath:[$\gamma_l$] and latexmath:[$\gamma_o$] are the land
and ocean temperature driven carbon feedbacks (in Pg/K),
latexmath:[$\delta$] is a carbon feedback amplification factor (allowing
the carbon release from the land or ocean to respond non-linearly to
temperature, in Klatexmath:[$^{-1}$]), latexmath:[$\alpha$] is a
conversion factor from Pg to atmospheric carbon concentration,
latexmath:[$\beta_l$] is the COlatexmath:[$_2$] fertilization parameter
and latexmath:[$\beta_o$] is the carbon diffusion coefficient between
the atmosphere and ocean, latexmath:[$(\alpha C_a-\rho C_o)$] is the
difference in carbon concentration between the atmosphere and ocean,
where latexmath:[$\rho_o$] is the conversion factor between ocean carbon
content in Pg and ocean carbon concentration.

The third equation describes the evolution of the shallow ocean carbon
content: latexmath:[\[\begin{aligned}
\frac{\partial C_o}{\partial t}(t)&=\beta_o (\alpha C_a-\rho C_o)+\gamma_o (1+\delta T_a) \frac{\partial T_a}{\partial t}(t)-\beta_{od} \cdot (\rho_o \cdot C_o-\rho_{od} \cdot C_{od}), \label{eq:3}\end{aligned}\]]

where latexmath:[$\beta_o (\alpha C_a-\rho C_o)$] is the diffusion-based
carbon flux from the atmosphere,
latexmath:[$\gamma_o (1+\delta T_a) \frac{\partial T_a}{\partial t}(t)$]
is the loss of carbon from the ocean to the atmosphere due to
temperature-driven feedbacks, latexmath:[$\beta_{od}$] is the carbon
diffusion coefficient between ocean and deep ocean and
latexmath:[$(\rho_o \cdot C_o-\rho_{od} \cdot C_{od})$] is the carbon
concentration difference between the shallow and deep oceans
(latexmath:[$C_{od}$] is the conversion factor between deep ocean carbon
content in Pg and deep ocean carbon concentration).

The fourth equation describes the evolution of carbon in the deep ocean,
latexmath:[$C_{od}$], which changes due a diffusive flux of carbon from
the shallow ocean: latexmath:[\[\begin{aligned}
\frac{\partial C_{od}}{\partial t}(t)&=\beta_{od}(rho \cdot C_o-rho2 \cdot C_{od}), \label{eq:4}\end{aligned}\]]

Finally, the fifth equation describes the temperature evolution of the
shallow ocean, where latexmath:[$\kappa_o$] is the thermal heat capacity
of the shallow ocean and latexmath:[$D_o$] is the diffusion coefficient.
Heat diffusion across the shallow ocean bottom boundary was not found to
be a necessary complexity for emulation.

latexmath:[\[\begin{aligned}
\frac{\partial T_o}{\partial t}(t)&=D_o \cdot \kappa_o \cdot (T_a-T_o), \label{eq:5}\end{aligned}\]]

The source code for MiCES is included in the supplementary material of
this paper. Non-COlatexmath:[$_2$] forcings latexmath:[$F(t)$] are
calculated using the atmospheric chemistry model defined and published
in , which calculates the lifetimes and radiative forcings of
non-COlatexmath:[$_2$] atmospheric components (CHlatexmath:[$_4$],
Nlatexmath:[$_2$]O, HCFCs, CFCs). Aerosols are calculated by assuming
that net aerosol radiative forcing is proportional to global, annual
SOlatexmath:[$_x$] emissions. The coupled equations are solved using the
ODE solver (ode45) in MATLAB.

[[mices_tuning]]
Tuning for model emulation
--------------------------

The model defined in Section [mices] has a number of free parameters,
both in the climate and carbon cycle equations defined in the text and
in the chemistry treatment of . Our aim in this study is to reproduce
the behavior of the CMIP5 configuration of CESM1-CAM5. . This requires
reproducing the carbon-cycle and atmospheric chemistry behavior of the
closed-source MAGICC model used to produce the concentration pathways
for the RCPs , as well as emulating the global mean temperature response
of CESM1-CAM5.

The free parameters in the model, as well as their prior boundary
values, are listed in Table [tab:param_mices].

||l l l l l||

Submodel & Description & Name & Lower & Upper +
[0.5ex]

climate & Climate Sensitivity
(Wmlatexmath:[$^{-2}$]Klatexmath:[$^{-1}$]) & latexmath:[$\lambda$] &
0.6 & 3.8 +
climate & Land Surface Heat Capacity
Kalatexmath:[$^{-1}$](Wmlatexmath:[$^{-2}$])latexmath:[$^{-1}$] &
latexmath:[$\kappa_l$] & 1 & 30 +
climate & Ocean Heat capacity alatexmath:[$^{-1}$] & latexmath:[$D_o$] &
1 & 300 +
climate & Atmosphere-ocean diffusion coefficient
Kalatexmath:[$^{-1}($]Wmlatexmath:[$^{-2}$])latexmath:[$^{-1}$] &
latexmath:[$\kappa_o$] & 0.001 & 1 +
climate & Pre-industrial COlatexmath:[$_2$] concentration (ppm) &
latexmath:[$ppm\_1850$] & 270 & 290 +
climate & biosphere COlatexmath:[$_2$] fertilization parameter (Pg/ppm)
& latexmath:[$\beta_l$] & 0 & 3 +
climate & biosphere temperature response (Pg/K) & latexmath:[$\gamma_l$]
& -.5 & 0.5 +
climate & Shallow ocean initial carbon stock (Pg) & latexmath:[$C_o(0)$]
& 100 & 10000 +
climate & Ocean carbon diffusion parameter (Pg/ppm) &
latexmath:[$\beta_o$] & 0 & 5 +
climate & Ocean carbon solubility response (Pg/K) &
latexmath:[$\gamma_o$] & 0 & 0.5 +
climate & Deep-shallow ocean carbon diffusion coefficient (Pg/ppm) &
latexmath:[$\beta_{od}$] & 0. & 4 +
climate & Deep ocean initial carbon stock (Pg) & latexmath:[$C_{od}(0)$]
& 20000 & 100000 +
climate & Aerosol 1990 forcing (Wmlatexmath:[$^{-2}$]) &
latexmath:[$ f_{1990}$] & -3 & 0 +
CH4 & Present-day OH feedback, unitless & sOH & -0.37 & -0.27 +
CH4 & Present-day loss frequency due to tropospheric Cl, 1/a & kCl &
0.0025 & 0.0075 +
CH4 & Present-day loss frequency due to all stratospheric processes, 1/a
& kStrat & 0.0073 & 0.02 +
CH4 & Present-day loss frequency due to surface deposition, 1/a & kSurf
& 4e-3 & 8e-2 +
CH4 & Present-day loss frequency due to surface deposition, 1/a & cPI &
650 & 750 +
CH4 & Pre-industrial concentration, ppb & cPD & 1600 & 1815 +
CH4 & Present-day growth rate, ppb/a & dcdt & 4 & 6 +
CH4 & Ratio of PI/PD natural emissions, unitless & anPI & 0.8 & 1.2 +
CH4 & Ratio of PI/PD loss frequency due to tropospheric OH, unitless &
aPI & 0.75 & 3 +
CH4 & Ratio of y2100/PD loss frequency due to tropospheric OH, unitless
& a2100 & 0.5 & 2 +
CH4 & Present-day methyl-chloroform decay frequency, 1/a & kMCF & 0.176
& 0.3 +
CH4 & Present-day MCF loss frequency due to ocean uptake, 1/a &
kMCFocean & -7.1e-3 & 7.1e-3 +
CH4 & k(Species+OH)/k(MCF+OH) at 272 K & r272 & 0.1 & 0.66 +

N2O & Present-day concentration & cPD & 300 & 326 +
N2O & Present-day growth rate, ppb/a & dcdt & 0.6 & 0.9 +
N2O & Pre-industrial concentration, ppb & cPI & 100 & 300 +
N2O & Present-day loss frequency due to all stratospheric processes, 1/a
& kStrat & 7.e-3 & 9e-3 +
N2O & Ratio of PI/PD loss frequency due to stratosphere, unitless &
aPIstrat & 0.75 & 1 +
N2O & Present-day stratosphere feedback, unitless (dln(kStrat)/dln(C)) &
sStrat & 0.06 & 0.2 +
N2O & Conversion between tropospheric abundance and total burden, Tg/ppb
& b & 4.78 & 4.9 +
N2O & MCF fill factor, global/troposphere mean mixing ratios, unitless &
fill & 0.96 & 1.0 +
N2O & Ratio of y2100/PD loss frequency due to stratosphere, unitless &
a2100strat & 0.9 & 1.1 +
N2O & Ratio of y2100/PD loss frequency due to tropospheric OH, unitless
& a2100 & 0.9 & 1.1 +
N2O & Ratio of PI/PD loss frequency due to tropospheric OH, unitless &
aPI & 0.5 & 3.0 +

In order to tune the model to CESM1-CAM5, we perform historical and
future climate simulations which can be compared to CESM1-CAM5. Climate
simulations are conducted from 1850 to 2100 for the 3 scenarios. The
models are validated against CMIP5 simulations from CESM-CAM5. The
inputs to MiCES are global total emissions of greenhouse gas emissions
(COlatexmath:[$_2$], CHlatexmath:[$_4$], Nlatexmath:[$_2$]O, CFCs,
HCFCs, CO). There is no explicit aerosol scheme in MiCES, instead global
mean SOlatexmath:[$_2$] emissions are used as a scaling factor for net
anthropogenic aerosol forcing.

The CMIP5 greenhouse gas pathways are derived from MAGICC , hence our
calibration target is actually a hybrid of CESM and MAGICC, where
temperatures are matched to CESM and greenhouse gas concentrations to
MAGICC’s CMIP5 default configuration.

The methane and nitrous oxide components are each calibrated in
isolation because their evolution is not sensitive to the temperature or
carbon state of the model. In each case, an error function is computed
as the sum-squared difference in concentration over the integration
period for the 3 scenarios:

latexmath:[\[\begin{aligned}
E^{N_2O}(p)=\sum_{s=1}^3\sum_{t=1850}^{2100}(c^{N_2O}_{mices}(t,s,p)-c^{N_2O}_{magicc}(t,s))^2\\
E^{CH_4}(p)=\sum_{s=1}^3\sum_{t=1850}^{2100}(c^{CH_4}_{mices}(t,s,p)-c^{CH_4}_{magicc}(t,s))^2\end{aligned}\]]

where latexmath:[$E^{N_2O}(p)$] and latexmath:[$E^{CH_4}(p)$] are the
error terms for parameter state latexmath:[$p$], latexmath:[$c$] is the
annual mean concentration of methane or nitrous oxide at time
latexmath:[$t$] in MiCES and MAGICC, latexmath:[$s$] represents the 3
scenarios (RCP2.6, RCP4.5 and RCP8.5). The parameter state
latexmath:[$p$] is initialized from the default values in and optimized
to minimize the value of latexmath:[$E^{CH_4}(p)$] using MATLAB’s
`fmincon' function. Other non-COlatexmath:[$_2$] components (CFCs,
HCFCs, CO) are simple decay functions kept at the default values from .

Once the non-COlatexmath:[$_2$] components are calibrated, the climate
component is tuned by considering the temperature from CESM1-CAM5 and
the COlatexmath:[$_2$] trajectories from MAGICC from the CMIP5 RCP2.6,
RCP4.5 and RCP8.5 simulations. We start by performing a
10latexmath:[$^6$] member perturbed ensemble of the model for 3
different scenarios - RCP2.6, RCP4.5 and RCP8.5. Each parameter in the
`climate' sub-component in Table [tab:param_mices] is perturbed using a
flat prior sampling with lower and upper bounds as listed. A cost
function latexmath:[$E^{climate}(p)$] for the climate components is
calculated as a product of combination of the COlatexmath:[$_2$] and
temperature cost functions:

latexmath:[\[\begin{aligned}
E^{CO_2}(p)&=\sum_{s=1}^3\sum_{t=1850}^{2100}(c^{CO_2}_{mices}(t,s,p)-c^{CO_2}_{magicc}(t,s))^2\\
E^{T^g}(p)&=\sum_{s=1}^3\sum_{t=1850}^{2100}(T^g_{mices}(t,s,p)-c^{T^g}_{CESM-CAM5}(t,s))^2\\
E^{climate}(p)&=E^{CO_2}(p)E^{T^g}(p),\end{aligned}\]]

where latexmath:[$c^{CO_2}$] is the concentration of COlatexmath:[$_2$],
and latexmath:[$T_g$] is the global mean temperature. The parameter
configuration with the lowest cost function in the 10latexmath:[$^6$]
member ensemble is used as an initial condition for an fmincon
optimization, which adjusts the parameters to minimize
latexmath:[$E^{climate}(p)$]. Figure [fig_calib] shows the calibrated
behavior of MiCES for reproducing the concentrations and temperature
response of the CESM1-CAM5/MAGICC hybrid used to create the CMIP5
simulations.

image:yangyang.pdf[Calibrated behaviour of the MiCES model in the
context of the temperature targets (subplot a, target is CESM1-CAM5) and
the concentration targets (subplots b-d, where target is MAGICC). In
each case, the target is represented by a solid line, and the optimized
MiCES simulation is represented by a dashed line. The colors represent
the three scenarios used in calibration.]

[[sec_emis]]
Emissions scenario design
-------------------------

The emissions scenarios developed for this study are not produced in an
integrated assessment model. Rather, we use the strategy of , which
produced idealized emissions scenarios which follow RCP8.5 until a
mitigation phase begins at time latexmath:[$t_m$], after which emissions
follow a smooth trajectory (the derivative of emissions is continuous at
time latexmath:[$t_m$]), peaking and then decaying asymptotically to an
`emissions floor' (latexmath:[$E^0_m$]). A parameter
latexmath:[$t^{50}_m$] determines how quickly mitigation occurs, and
sets the length of time after latexmath:[$t^m$] that emissions are 50
percent of the way to the asymptotic emissions floor.

In this study, we add a second `rampdown' phase to allow a period of
intensive negative emissions followed by a long term relaxation of
effort to achieve a stable temperature level. The rampdown phase follows
a simple exponential decay, beginning at time latexmath:[$t_r$], with a
long term asymptotic emissions level of latexmath:[$E^0_r$] and a
relaxation time latexmath:[$t^{50}_r$], such that COlatexmath:[$_2$]
emissions at time latexmath:[$t$] can be described as follows:

latexmath:[\[E(t)= 
\begin{cases}
    E_{RCP8.5},& \text{if } t\leq t_m\\
    A_m[(t-t^e_m)e^{-t/\tau_m}]-E^0_m,& \text{if } t_m < t \leq t_r\\
    A_r[e^{-(t)/\tau_r}]-E^0_r,& \text{if } t>t_r\\
\end{cases}\]] with 5 parameters to solve: latexmath:[$A_m$] and
latexmath:[$A_r$], latexmath:[$t^e_m$], latexmath:[$\tau_m$] and
latexmath:[$\tau_r$]. These parameters can be solved using boundary
conditions already established. We first solve for the parameters for
the mitigation stage by fixing the emissions and rate of change of
emissions at time latexmath:[$t_m$], as well as the timescale of
mitigation:

latexmath:[\[\begin{aligned}
E(t_m) &=& E_{RCP8.5}(t_m) \\
\frac{dE}{dt}(t_m) &=&  \frac{dE_{RCP8.5}}{dt}(t_m) \\
E(t_m+t_m^{50}) &=& (E_{RCP8.5}(t_m)+E_0)/2.\end{aligned}\]]

We can then solve for the rampdown parameters in a similar fashion by
fixing the emissions at time latexmath:[$t_r$] to allow a smooth
transition into the rampdown phase.

The parameters (latexmath:[$E^0_m$], latexmath:[$t^{50}_m$],
latexmath:[$t_r$], latexmath:[$E^0_r$] and latexmath:[$t^{50}_r$]) for
the three scenarios were adjusted manually to achieve the desired
temperature behaviour: a stable 2latexmath:[$^{\circ}$]C climate, a
stable 1.5latexmath:[$^{\circ}$]C climate and an overshoot of
1.5latexmath:[$^{\circ}$]C, with a stable 1.5latexmath:[$^{\circ}$]C
climate post-2100. The parameters which were found to achieve these
characteristics in the calibrated MiCES model are listed in table
[tab:param_scenario].

.Parameters for the three scenarios described in this study, using the
functional form established in , latexmath:[$t^m$] is the year that
emissions depart from the RCP8.5 scenario and begin the mitigation
phase, latexmath:[$t^{50}_m$] describes the rate of decarbonization in
the mitigation phase, defined as the number of years after the
mitigation phase start time that the emissions are equidistant between
2018 emissions and the emissions floor level, latexmath:[$E^0_m$] is the
asymptotic level to which carbon emissions decay in the mitigation
phase, latexmath:[$t_r$] is the year in which the mitigation phase ends
and the rampdown phase begins, latexmath:[$t^{50}_r$] is the number of
years after the rampdown start time that the emissions are equidistant
between emissions in year latexmath:[$E^0_r$] and the long term
emissions floor level and latexmath:[$e_f^r$] is the asymptotic level to
which carbon emissions decay in the rampdown phase.
[cols="<,<,<,<,<,<,<",]
|=======================================================================
|*Scenario* |*Year to begin mitigation phase* |*Time to 50% of long term
(years, mitigation phase)* |*Mitigation phase emissions floor (PgC/yr)*
|*Year to begin rampdown phase* |*Time to 50% of long term (years,
rampdown phase)* |*Long term emissions level (PgC/yr, rampdown phase)*

|[0.5ex] Parameter |*latexmath:[$t_m$]* |*latexmath:[$t^{50}_m$]*
|*latexmath:[$E^0_m$]* |*latexmath:[$t_r$]* |*latexmath:[$t^{50}_r$]*
|*latexmath:[$E^0_r$]*

|[0.5ex] 1.5 never-exceed |2018 |10 |-1.8 |2065 |35 |-0.3

|2.0 never-exceed |2018 |25 |-0.85 |2120 |60 |-0.4

|1.5 overshoot |2018 |18 |-4 |2080 |15 |-0.5
|=======================================================================

image:newscen.pdf[New scenarios used for this study. Figure (a) shows
the predicted global mean temperature evolution, (b) shows the radiative
forcing evolutions, (c) shows net anthropogenic carbon emissions (fossil
fuel and land use combined), (d) shows COlatexmath:[$_2$]
concentrations, (e) shows methane emissions and (f) shows the methane
concentrations. Blue, green and orange lines are
2latexmath:[$^{\circ}$]C, 1.5latexmath:[$^{\circ}$]C and
1.5latexmath:[$^{\circ}$]C overshoot respectively.]

As in , non-COlatexmath:[$_2$] greenhouse gas emissions depart from
RCP8.5 at time latexmath:[$y_m$], and then decay asymptotically in a
simple exponential to the RCP2.6 pathway using a timescale defined by
latexmath:[$t^m$]. Each follows RCP8.5 until latexmath:[$t^m$], and then
decays to the respective RCP2.6 pathway with the decay constant
latexmath:[$\tau_m$], such that for a gas latexmath:[$j$]:

latexmath:[\[E^j(t)= 
\begin{cases}
    E^j_{RCP8.5},& \text{if } t\leq t_m\\
    E^j_{RCP8.5}e^{-(t-t_m)/\tau_m}+E^j_{RCP2.6}(1-e^{-(t-t_m)/\tau_m}),              & \text{otherwise}
\end{cases}\]]

Where latexmath:[$j$] can correspond to CHlatexmath:[$_4$],
Nlatexmath:[$_2$]O, CO, VOCs, NOx, CFC-11, CFC-12, HFC-134a, HCFC-22 and
SOx. There is no separate rampdown phase for non-CO2 emissions. Non
greenhouse gas concentrations (aerosols, ozone etc.) follow RCP8.5
throughout the simulation.