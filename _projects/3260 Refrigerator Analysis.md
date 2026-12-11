---
layout: project
title: MAE 3260 Refrigerator Response Analysis
description: System Dynamics Analysis on a household refrigerator 
technologies: [Matlab]
image: /assets/images/3260final/refrigerator.png
---

# Refrigerator Cooling System

**MAE 3260 – Final Group Work**  
**Fall 2026**  
**Professor Campbell’s Ice Cold Elves**

**Team**  
- Cole Finnan (`cjf226`) – Transfer functions, state-space models, block diagrams, parameter studies  
- Magnus Carson (`mac624`) – MATLAB modeling & simulation, response verification  
- Mallory Moore (`mem569`) – System parameters, response goals, free response & step inputs  
- Susanna Aufrichtig (`sma283`) – Mathematical modeling of free & controlled response, analytical parameter selection  

---

## Abstract

This project investigates a refrigerator and models its temperature regulation. We chose this system because refrigerators are used daily and provide a practical application of feedback control. A MATLAB script was developed to model refrigerator temperature using parameters such as heat capacity, input power, compressor efficiency, insulation, ideal temperature, and temperature limits. Both open-loop and closed-loop responses were simulated to examine how different control strategies affect temperature regulation, settling time, and steady-state error. Performance goals were established to ensure the refrigerator sufficiently cools its contents while limiting power consumption, minimizing temperature overshoot (to prevent freezing), and reducing settling time. The system’s response to external disturbances such as opening the fridge door was also investigated.

---

## MAE 3260 Concepts and Skills Used

- Physical system modeling – derivation of governing linear and nonlinear differential equations  
- Numerical simulation and analysis of transient system responses using MATLAB  
- Selection of model parameters from physical properties and performance specifications  
- Analysis of open-loop and closed-loop systems  
- Design of feedback block diagrams  
- Design of a closed-loop on/off controller with hysteresis to meet system requirements  
- Analysis of system response to external disturbances  
- Evaluation of design trade-offs based on requirements  

---

## System Overview

A refrigerator preserves food and beverages by maintaining a cool interior temperature below ambient room temperature. Heat continuously enters the refrigerator’s interior through insulated walls. The refrigeration system uses electrical energy to reject internal heat to the surroundings.

![Side-by-side refrigerator]({{ "/assets/images/3260final/refrigerator.jpg" | relative_url }}){: style="display: block; width: 400px; height: auto; margin: 20px auto;"}
*Side-by-side Whirlpool-style refrigerator used as the physical basis for the model.*


![Refrigeration cycle schematic]({{ "/assets/images/3260final/refrigeration-cycle.png" | relative_url }}){: style="display: block; width: 400px; height: auto; margin: 20px auto;"}
*Simplified vapor-compression refrigeration cycle showing evaporator coils, compressor, condenser, and expansion device.*

The refrigerator was modeled assuming a **uniform internal temperature**. The primary input is electrical power supplied to the compressor. The output is the internal refrigerator temperature. A temperature sensor provides feedback to the controller, which turns the compressor on or off.

---

## Physical Parameters

Dimensions were estimated from a typical side-by-side refrigerator (refrigerator compartment only), assuming 2 in of insulation. Internal dimensions: 28 in deep × 63 in tall × 15 in wide.

**Internal Volume**  

$$ 28 \times 63 \times 15 = 26\,460\,\text{in}^3 = 0.434\,\text{m}^3$$


**Internal Surface Area**  

$$2(28\times63) + 2(28\times15) + 2(63\times15) = 6\,258\,\text{in}^2 = 4.037\,\text{m}^2$$


Contents were simplified as 20 L of water + remaining volume as air (average use case). Water approximates the thermal properties of vegetables, fruits, and liquids.

**Total Heat Capacity**  

$$C = \rho_w V_w c_{p,w} + \rho_a V_a c_{p,a} = 84.18\,\text{kJ/K} = 84\,180\,\text{J/K}$$


| Parameter                        | Value   | Units        |
|----------------------------------|---------|--------------|
| Ambient temperature \(T_0\)      | 21      | °C           |
| Optimal temperature \(T_ref\) | 2.78 | °C        |
| Lower temperature bound \(T_min) | 1.67 | °C        |
| Upper temperature bound \(T_max\) | 3.89 | °C        |
| Heat transfer coefficient \(U\)  | 0.37    | W/(m²·K)     |
| Internal surface area \(A\)      | 4.037   | m²           |
| Thermal capacity \(C\)           | 84 180  | J/K          |
| Compressor power \(P\)           | 400     | W            |
| Fraction of Carnot COP \($$\mu$$\)   | 0.5     | –            |

---

## Performance Requirements

| Requirement                     | Target              |
|--------------------------------|---------------------|
| Optimal temperature            | 37 °F (2.78 °C)     |
| Normal operating range         | 35–39 °F            |
| Allowable temperature range    | 32–40 °F            |
| Electrical power               | Minimize            |
| Disturbance recovery time      | Minimize            |
| Compressor switching frequency | Minimize            |

The narrower 35–39 °F band provides margin against freezing or unsafe storage temperatures while supporting compressor longevity through reduced switching.

---

## Energy Balance & Governing Equations

Conservation of energy:


$$C \frac{dT_R}{dt} = \dot{Q}_{\text{in}} - \dot{Q}_{\text{out}}$$


**Heat transfer into the refrigerator**


$$\dot{Q}_{\text{in}} = UA(T_0 - T_R)$$


**Refrigeration cycle (Carnot COP with efficiency factor)**

$$
\text{COP} = \mu \frac{T_R}{T_0 - T_R}
\qquad\Rightarrow\qquad
\dot{Q}_{\text{out}} = P\mu\frac{T_R}{T_0 - T_R}
$$

**Governing differential equation (compressor ON)**


$$\frac{dT_R}{dt} = \frac{UA}{C}(T_0 - T_R) - \frac{P\mu}{C}\frac{T_R}{T_0 - T_R}$$


**Compressor OFF** (\(P = 0\))


$$\frac{dT_R}{dt} = \frac{UA}{C}(T_0 - T_R)$$

Open-loop time constant:


$$\tau = \frac{C}{UA} = \frac{84180}{0.37 \times 4.037} \approx 15.65\,\text{h}$$

---

## Block Diagram

![Block diagram of the refrigeration system]({{ "/assets/images/3260final/block-diagram.png" | relative_url }}){: style="display: block; width: 400px; height: auto; margin: 20px auto;"}
*Feedback structure with on/off controller. The system has two branches: compressor off (heat leak only) and compressor on (heat removal via the refrigeration cycle).*

An on/off controller was chosen because the compressor has an optimal efficiency range; it is simpler and more efficient to run it at full power and cycle it rather than modulate speed continuously.

---

## Controller Logic

On/off feedback controller with hysteresis:

$$
P(t) =
\begin{cases}
400\,\text{W} & \text{if } T_R \ge T_{\max} \\
0\,\text{W}   & \text{if } T_R \le T_{\min} \\
P(t^-)        & \text{if } T_{\min} < T_R < T_{\max}
\end{cases}
$$

The compressor turns on at the upper bound (39 °F) and remains on until the lower bound (35 °F) is reached.

---

## Simulation Results

### Closed-Loop Response (Normal Operation)

![Closed-loop temperature regulation]({{ "/assets/images/3260final/closed-loop-normal.png" | relative_url }}){: style="display: block; width: 400px; height: auto; margin: 20px auto;"}
*Refrigerator temperature oscillates between the upper and lower bounds. Cycle period is approximately two hours. Cooling phases are much shorter than heating phases because the compressor removes heat far faster than it leaks in through the insulation.*

The on/off controller with hysteresis does not converge to a single steady-state temperature; temperature oscillates within the specified band. This matches real refrigerator behavior.

### Effect of Elevated Ambient Temperature

![Response at 30 °C ambient]({{ "/assets/images/3260final/closed-loop-hot.png" | relative_url }}){: style="display: block; width: 400px; height: auto; margin: 20px auto;"}
*With ambient temperature raised to 30 °C (hot summer day outdoors), the compressor cycles approximately 2.23 times as often as the baseline (21 °C) case. Energy consumption scales directly with the temperature difference between the interior set-point and ambient.*

### Effect of Increased Thermal Capacity

![Doubled thermal capacity({{ "/assets/images/3260final/closed-loop-double-c.png" | relative_url }}){: style="display: block; width: 400px; height: auto; margin: 20px auto;"}
*Doubling the thermal capacity (modeling a more fully loaded refrigerator) approximately doubles the time required to heat up and cool down, but the compressor runs about half as often. Total compressor on-time (and therefore total energy use) remains essentially unchanged.*

### Open-Loop Response (Compressor Continuously Off)

![Open-loop warm-up]({{ "/assets/images/3260final/open-loop.png" | relative_url }}){: style="display: block; width: 400px; height: auto; margin: 20px auto;"}
*With the compressor off, temperature rises exponentially toward ambient. Analytic solution:*

$$
T_R(t) = T_0 + \bigl(T_R(0) - T_0\bigr)e^{-(UA/C)t}
$$

The model reaches the upper safe limit (40 °F) relatively quickly compared with many commercial refrigerators, suggesting that the chosen heat-transfer coefficient or thermal capacity may be somewhat conservative.

---

## Reflection on the Model

The model successfully captures the essential dynamics of a refrigerator under on/off control and allows quantitative exploration of design trade-offs (insulation quality, compressor power, hysteresis band width, ambient conditions, and loading). The relatively fast open-loop warm-up indicates that real refrigerators typically have better insulation or higher effective thermal mass than the simplified parameters used here. Future refinements could include more detailed insulation modeling, door-opening disturbance profiles, and comparison with experimental temperature data.

---

## MATLAB Implementation Notes

The governing ODE was integrated with `ode78` and event detection to switch the compressor state at the temperature bounds. Key features of the script:

- Event functions detect crossing of \(T_{\max}\) (upward) and \(T_{\min}\) (downward)
- Integration is restarted after each switching event with the updated compressor state
- Temperature trajectories are recorded across the full simulation horizon and plotted in °C

The complete script is available in the group report and associated repository.

---

## References

1. “Development of a PID-Controlled Refrigeration System for Reduced Power Consumption,” ResearchGate, 2024.  
2. Whirlpool, “Guide to Refrigerator Sizes and Dimensions.”  
3. MathWorks, “Model a Dynamic Refrigeration Cycle.”  
4. U.S. Food and Drug Administration, “Refrigerator Thermometers: Cold Facts About Food Safety.”  
5. “Heat Transfer Mechanisms in Refrigerated Spaces…,” *Energies*, vol. 18, no. 23, 2025.  
6. Fantastic Fridges, “How Does a Fridge Work?”

---

*[Back to Projects]({{ site.baseurl }}/projects/)*