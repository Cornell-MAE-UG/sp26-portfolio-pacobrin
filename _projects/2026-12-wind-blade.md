---
layout: project
title: Wind Blade Final Design
description: MAE 4272 Final Project
technologies: [MATLAB, CAD, ANSYS Fluent]
image: /assets/images/power_curves.jpg
---

## Project Overview

Our team was tasked with designing, manufacturing, and testing a 
small-scale wind turbine to maximize power generation at a constant 
rotational speed under variable wind conditions. The design was subject 
to geometric, structural, and operational constraints, requiring us to 
balance aerodynamic performance with physical feasibility.

## Design Process

We investigated how blade twist and thickness distributions influence 
power generation, using an existing NACA 4412 blade as our baseline. 
Through Blade Element Momentum (BEM) theory, structural analysis, and 
a differential evolution optimization algorithm, we determined an 
optimized chord distribution, pitch distribution, and operating 
rotational speed. Our final design was predicted to generate 103% 
more power than the baseline.

## Testing and Results

We experimentally tested our blades at three wind speeds, varying 
braking torque and recording steady-state rotational speed to generate 
power curves. Our design achieved a maximum measured power of 1.47 W 
and demonstrated a **158% improvement over the baseline** at 4.5 m/s 
while satisfying all design constraints. Equipment limitations 
highlighted the importance of incorporating experimental capabilities 
into computational models.

## My Contribution

My role centered on establishing the engineering framework for the 
project, defining the engineering question and hypothesis, and 
translating design constraints into measurable performance objectives. 
I also developed and organized the experimental testing procedure, 
establishing how we would collect data, evaluate performance, and 
validate our design decisions against computational predictions.

## Project Figures

## Project Figures

![Optimized blade CAD model]({{ "/assets/images/blade_cad.jpg" | relative_url }}){: .inline-image}

*Figure 1. Final optimized blade geometry featuring variable chord length and pitch distributions.*

![Experimental power curves]({{ "/assets/images/power_curves.jpg" | relative_url }}){: .inline-image}

*Figure 2. Experimental power curves across three wind velocities, demonstrating a maximum measured power output of 1.47 W at 847 RPM.*

![Baseline vs optimized blade]({{ "/assets/images/power_curve_comparison.jpg" | relative_url }}){: .inline-image}

*Figure 3. Experimental comparison of baseline and optimized blade performance, demonstrating a 158% increase in maximum measured power at 4.5 m/s.*