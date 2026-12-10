---
layout: project
title: MAE 3270 Torque Wrench Design
description: Design and Analyze a Torque Wrench 
technologies: [Ansys, Solidworks, Matlab]
image: /assets/images/3270final/photo.png
---

The goal of this assignment is to design and analyze a torque wrench. The 3/8" drive wrench must withstand a 600in*lbf torque. It must maintain a factor of safety of 2 against yielding and 1mm crack propogation and 1.5 against fatique for a fully reversed cycle with N=10^5. 

## Original Design
The original design has very simple geometry: 

![drawing of torque wrench with dimensions]({{ "/assets/images/3270final/drawing.png" | relative_url }}){: style="display: block; width: 400px; height: auto; margin: 20px auto;"}

It is made of M42 tool steel with a length of 16 inches, width of 0.45", and a height of 0.5". 

Performing hand calculations yields these results, which do not meet all of the requirements:

![Original design hand calculation results]({{ "/assets/images/3270final/o_calc.png" | relative_url }}){: style="display: block; width: 400px; height: auto; margin: 20px auto;"}

The Ansys setup is as shown: 

![Original design ansys setup]({{ "/assets/images/3270final/o_setup.png" | relative_url }}){: style="display: block; width: 400px; height: auto; margin: 20px auto;"}

The results of the ansys are as shown:
### Deformation:

![Original wrench deformation results]({{ "/assets/images/3270final/o_deformation.png" | relative_url }}){: style="display: block; width: 400px; height: auto; margin: 20px auto;"}

The deformation from Ansys is 0.467, which is 11% greater than the hand calculations. This is likely due to the fact that the ansys also considers the twisting of the drive. 

### Stress (normal in Z direction, scoped to whole body then to just a path):

![Original wrench stress normal in z]({{ "/assets/images/3270final/o_normal.png" | relative_url }}){: style="display: block; width: 400px; height: auto; margin: 20px auto;"}

![Original wrench stress along the tensioned side results]({{ "/assets/images/3270final/o_stress.png" | relative_url }}){: style="display: block; width: 400px; height: auto; margin: 20px auto;"}

This readout of stress is chosen because it shows the highest bending stress in the handle, which is the part of the design that the hand calculations are based on. The ansys model gives a stress of 33.7 Ksi maximum, which is 5% less than what the hand calculation predicts. This is partially because of the way that I decided to scope the stress. Taking the maximum normal stress gives 96 Ksi, which is almost 3 times the predicted stress. This is because the ansys shows a stress concentration and stress singularity at a single node

## New Design

