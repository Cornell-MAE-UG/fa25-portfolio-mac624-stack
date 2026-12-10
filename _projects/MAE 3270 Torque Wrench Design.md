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
##### Deformation:

![Original wrench deformation results]({{ "/assets/images/3270final/o_deformation.png" | relative_url }}){: style="display: block; width: 400px; height: auto; margin: 20px auto;"}

The deformation from Ansys is 0.467, which is 11% greater than the hand calculations. This is likely due to the fact that the ansys also considers the twisting of the drive. 

##### Stress (normal in Z direction, scoped to whole body then to just a path):

![Original wrench stress normal in z]({{ "/assets/images/3270final/o_normal.png" | relative_url }}){: style="display: block; width: 400px; height: auto; margin: 20px auto;"}

![Original wrench stress along the tensioned side results]({{ "/assets/images/3270final/o_stress.png" | relative_url }}){: style="display: block; width: 400px; height: auto; margin: 20px auto;"}

This readout of stress is chosen because it shows the highest bending stress in the handle, which is the part of the design that the hand calculations are based on. The ansys model gives a stress of 33.7 Ksi maximum, which is 5% less than what the hand calculation predicts. This is partially because of the way that I decided to scope the stress. Taking the maximum normal stress gives 96 Ksi, which is almost 3 times the predicted stress. This is because the ansys shows a stress concentration and stress singularity at a single node

## New Design

![Drawing showing dimensions of new torque wrench]({{ "/assets/images/3270final/sld_drawing.PNG" | relative_url }}){: style="display: block; width: 400px; height: auto; margin: 20px auto;"}

![Drawing showing dimensions of new torque wrench]({{ "/assets/images/3270final/cad.png" | relative_url }}){: style="display: block; width: 400px; height: auto; margin: 20px auto;"}

The new torque wrench is made from 6150 Low Alloy steel, oil quenched then tempered at 205C. This is often called Chrome Vanadium steel, and is a common alloy for making hand tools. The relevant mechanical properties are:  
Elastic Modulus: 30,600 Ksi  
Poisson's Ratio: 0.285  
Yield Strength: 245 Ksi  
Fracture Toughness KIC: 33.2 Ksi sqrt(in)  
Fatigue Strength for 10^5 Cycles: 110 Ksi  
Density: 0.285 lb/in^3  
Cost: 0.601 $/lb  

Strength in fatigue was determined from this graph from Granta:

![Fatigue strength graph for 6150]({{ "/assets/images/3270final/fatigue.png" | relative_url }}){: style="display: block; width: 400px; height: auto; margin: 20px auto;"}

This material was decided for its good balance of fatigue strength and yield strength. 

I used this chart to determing that this specific heat treatment of 6150 steel was the best for my application:

![Fatigue strength vs. fracture toughness]({{ "/assets/images/3270final/cracking.png" | relative_url }}){: style="display: block; width: 400px; height: auto; margin: 20px auto;"}

Here are the results of the hand calculations on the new wrench design:

![Hand calcs for the new design]({{ "/assets/images/3270final/n_calc.png" | relative_url }}){: style="display: block; width: 400px; height: auto; margin: 20px auto;"}

I set up the ansys in the same way as was done before:

![Setup for new Wrench]({{ "/assets/images/3270final/n_setup.png" | relative_url }}){: style="display: block; width: 400px; height: auto; margin: 20px auto;"}

The results are as shown:
##### Deformation:

![Deformation for new wrench]({{ "/assets/images/3270final/n_deformation.png" | relative_url }}){: style="display: block; width: 400px; height: auto; margin: 20px auto;"}

##### Stress (normal in Z direction, scoped to whole body then to just a path)

![New wrench stress normal in z]({{ "/assets/images/3270final/n_normal.png" | relative_url }}){: style="display: block; width: 400px; height: auto; margin: 20px auto;"}

![New wrench stress along the tensioned side results]({{ "/assets/images/3270final/n_stress.png" | relative_url }}){: style="display: block; width: 400px; height: auto; margin: 20px auto;"}

The maximum stress on the side of the wrench from Ansys is 39.7 Ksi, which is 4% less than the hand calculations. This is likely due to where I decided to scope the stress (center of the side of the wrench). The maximum normal stress was again many times higher than the predicted stress due to stress concentrations. 

The weight of the design is 1.39 lbs, which is about 33% heavier than the initial design, but it is still very light and manageable. It will cost an estimated $0.84 to make, which is a much smaller material cost (about 1/10th). This material is recyclable, able to be machined, and has "acceptable" corrosion resistance. 

## Reflection

While this design passes all of the given reqirements, that is not the whole picture. It would never sell, as it is very visually unappealing. It is not practical for ergonomics, as it would have sharp edges. Also, it would likely cost a huge amount of money to machine. This sort of tool is commonly forged, which might have more requirements on design geometry. 

In order to evaluate the cost and manufacturability I would have to learn more about different manufacturing processes and also how materials like this are sourced. I would have to learn to coordinte the procurement, forming, heat treating, quality control, and selling of the wrench. I don't have a huge amount of any of these skills. 

I think the first thing I would do to find these skills would be to talk to previous colleagues of mine from internships I have done. I would also like to talk to professors that have experience in the industry to learn from them. You can ask suppliers that could potentially make these products for their input as well. 

Lifelong learning is essential because engineering is a constantly changing field. It is not the same as it was 20 years ago and it will not be the same in 20 years. It is also an increadibly broad field that has neverending opportunities for learning. I would like to have the opportunity to explore many of these different fields and concepts as I work as an engineer. I believe it would be a waste to do the same thing for too long. I guess if I truly loved it, it wouldnt be that bad and I could just read books to learn more. 