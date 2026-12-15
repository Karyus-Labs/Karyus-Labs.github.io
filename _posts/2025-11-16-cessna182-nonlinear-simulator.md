---
layout: post
title: "Cessna 182: comparing a nonlinear simulator with the linear model"
date: 2025-11-16
categories: [Aerospace, Simulation]
tags: [Flight Dynamics, MATLAB, Simulink, SAA0184, USP]
image: /assets/images/Simulink.png
description: "A nonlinear 3-DOF simulator of a Cessna 182 in MATLAB/Simulink, compared with the linear state-space model."
math: true
---

In May and June 2025, six of us studied the stability of a Cessna 182 for the Flight Dynamics course (SAA0184) at EESC-USP, taught by Prof. Ricardo Angélico. Our group was called *Zona de Turbulência*. I worked on the MATLAB/Simulink modelling, starting from scripts provided in the course.

We wanted to see how far the linear model drifts from the nonlinear one for the same elevator input.

## Trim

The simulation starts from steady, level flight at 5000 ft and 67.1 m/s. Lift has to equal weight and the pitching moment has to be zero. That gives two linear equations for the angle of attack and the elevator deflection. The aerodynamic derivatives come from Roskam, Appendix B.

The result is an angle of attack of -0.21° and an elevator deflection of 2.16°, with 1195 N of thrust.

## The nonlinear model

The longitudinal equations are written in body axes:

$$
\begin{cases}
\dot{u} = \frac{X}{m} - g \sin\theta - qw \\
\dot{w} = \frac{Z}{m} + g \cos\theta + qu \\
\dot{q} = \frac{M}{I_{yy}}
\end{cases}
$$

The Simulink model has three main blocks: aerodynamic coefficients, forces and moments, and motion.

![Simulink model](/assets/images/Simulink.png)

## What we found

We applied a 1° elevator step to both models.

![Linear and nonlinear responses](/assets/images/Comparation_Models.png)
*Blue: linear model. Dashed red: nonlinear model.*

The two curves are close during the first seconds. After that, the slow oscillation (the phugoid) separates them. Its period is about 49 s in the nonlinear model and 44 s in the linear one. They also settle at different pitch angles, about -0.10 rad and -0.13 rad.

A 1° step doesn't look like much, but the airspeed goes from 67 m/s to more than 100 m/s on the first oscillation. That is already far from the trim point used for the linear model.

## Code

The MATLAB scripts and the Simulink model are on GitHub:

<a href="https://github.com/Karyus-Labs/cessna182-nonlinear-simulator" class="btn btn--primary">View the repository</a>
