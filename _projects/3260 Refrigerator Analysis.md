---
layout: project
title: MAE 3260 Refrigerator Response Analysis
description: System Dynamics Analysis on a household refrigerator 
technologies: [Matlab]
image: /assets/images/BlueGreen.png
---

 **MAE 3260**  
   
Fall 2026  
Final Group Work  
12/9/2026 

**Professor Campbell’s Ice Cold Elves**  
   
**By:**  
Cole Finnan, cjf226  
Magnus Carson, mac624  
Mallory Moore, mem569  
Susanna Aufrichtig, sma283  
   
**Topic of Interest:** Refrigerator Cooling System

**Abstract:**   
This project will investigate a refrigerator and model its temperature regulation. We chose this system because we use refrigerators on a daily basis. They provide a practical application of feedback control. Possible aspects to study include a MATLAB script to model refrigerator temperature using parameters such as heat capacity, input power, compressor efficiency, insulation, ideal temperature, and temperature limits. We can simulate both open-loop and closed-loop responses to see how different control models affect temperature regulation, settling time, and steady-state error. We will establish performance goals and limitations to ensure the refrigerator sufficiently cools its contents while limiting power consumption, minimizing temperature overshoot to prevent freezing, and reducing settling time to prevent food from remaining at elevated temperatures for too long. We will also investigate how the system responds to external disturbances such as opening the fridge door.

| Student  | Task/Role | Portfolio Link |
| :---- | :---- | :---- |
| Magnus Carson | Write a MATLAB script to model the system.  Verify response targets.  | [3260 Refrigerator Analysis Project](https://cornell-mae-ug.github.io/fa25-portfolio-mac624-stack/projects/3260%20Refrigerator%20Analysis/) |
| Mallory Moore | Determine system parameters and response goals.  Model free response and simple step inputs (like putting warm things in the fridge).  | [https\://cornell-mae-ug.github.io/fa25-portfolio-mallory-569/projects/systems%20final/](https://cornell-mae-ug.github.io/fa25-portfolio-mallory-569/projects/systems%20final/) |
| Susanna Aufrichtig | Mathematically model free response and simple control response.  Analytically determine starting system parameters.  | [https\://cornell-mae-ug.github.io/fa25-portfolio-susannaufr/projects/MAE3260/](https://cornell-mae-ug.github.io/fa25-portfolio-susannaufr/projects/MAE3260/) |
| Cole Finnan | Build transfer functions, state-space models, and block diagrams for system models.  Investigate how changing parameters of the refrigerator affects energy use, efficiency, and response metrics.  | [Cole Finnan \- Portfolio](https://cornell-mae-ug.github.io/fa25-portfolio-cjf226/projects/)  |

List of MAE 3260 Concepts and Skills Used

* Physical system modeling Derivation of governing linear and nonlinear differential equations  
* Numerical simulation and analysis of transient system responses using MATLAB  
* Selection of model parameters from physical properties and performance specifications  
* Analysis of open-loop and closed-loop systems  
* Design of feedback block diagrams  
* Design of a closed-loop on/off controller with hysteresis to meet system requirements  
* Analysis of system response to external disturbances, evaluation of disturbance response  
* Evaluation of design trade-offs based on requirements

**System Overview**  
A refrigerator preserves food and beverages for extended periods by maintaining a cool interior temperature below ambient room temperature. Heat continuously enters the refrigerator’s interior through insulated walls as it travels from hot to cold regions. The refrigeration system uses electrical energy to reject internal heat to the surroundings.  
The refrigerator was modeled assuming a uniform internal temperature. The primary input to the system is electrical power supplied to the compressor. The output is internal refrigerator temperature. A temperature sensor provides feedback to the controller, which determines whether to turn the compressor on or off.  
**Physical Parameters**  
The refrigerator dimensions were estimated using a side-by-side Whirlpool refrigerator. Only the refrigerator compartment was considered. Assuming an insulation thickness of 2 in, the internal dimensions were determined to be 28 in deep, 63 in tall, and 15 in wide.  
**Internal Volume**:  
$\ 28in\cdot 63in\ \cdot 15in=26460{in}^{3}=0.434{m}^{3}{\ }$  
**Internal Surface Area:** $2\ \cdot \ 28n\cdot 63in\ +2\ \cdot \ 28in\cdot 15in\ \ +2\ \cdot \ 63in\cdot 15in\ =6258{in}^{2}=$$\ 4.037{m}^{2}$  
Because food is mostly water, the refrigerator contents were simplified as 20 liters of water and the remaining volume as air as an average use case for a refrigerator of this size. Water was used as an approximation for the thermal properties of vegetables, fruits, and liquid contents. 

| cp,w \=  4.184 kJ/kg·K. Vw \=  1220.5in3 \= 0.02m3	 ⍴w \= 1000 kg/m3 | cp,a \= 1.005 kJ/(kg·K) 		 Va \= $26460$in3\-1220.5 in3 \= 25239.6 in3 \=  0.41m3.  ⍴a \= 1.225 kg/m3 |
| :---- | :---- |

 Equation for total heat capacity:  
C \= mwcp, w \+ macp,a \= ⍴wVwcp, w \+  ⍴aVacp,a   
$\ C\ =0.41{m}^{3}\cdot \ 1.005\ kJ/(kgK)\ \cdot 1.225kg/{m}^{3}\ +\ 0.02{m}^{3}\cdot 4.184\ kJ/(kgK)\cdot 1000kg/{m}^{3}$  
**$=84.18\ kJ/K$**

| Parameter | Value | Units |
| :---- | :---- | :---- |
| Ambient temperature (T0) | 21 | °C |
| Optimal temperature (Tref) | 2.78 | °C |
| Lower temperature bound (Tmin) | 1.67 | °C |
| Upper temperature bound (Tmax) | 3.89 | °C |
| Heat transfer coefficient (U) | 0.37 | W/(m2K) |
| Internal surface area (A) | 4.037 | m2 |
| Thermal capacity (C) | 84180 | J/k |
| Compressor power (P) | 400 | W |
| Fraction of Carnot COP (μ) | 0.5 | – |

**Performance Requirements**  
The optimal refrigeration temperature was selected to be 37°F (2.78°C). To prevent food from freezing or reaching unsafe storage temperatures, the refrigerator must remain between 32°F and 40°F. A narrower range of 35°F to 39°F was chosen to provide margin between operating and allowable temperatures. In addition, we want to minimize the refrigerator's power consumption to reduce its environmental impact. Disturbances are common, as refrigerator doors are opened frequently throughout the day. As a result, we would like to minimize recovery time from disturbances. Finally, we aim to support compressor component longevity by minimizing its switching frequency.

| Requirement | Target |
| :---- | :---- |
| Optimal temperature | 37°F |
| Normal operating range | 35-39°F |
| Allowable temperature range | 32-40°F |
| Electrical power | Minimize |
| Disturbance recovery time | Minimize |
| Compressor switching frequency | Minimize |

**Energy Balance**  
The refrigerator's dynamic behavior was modeled using conservation of energy. The rate of change of thermal energy within the refrigerator equals the difference between the rate of heat entering and the rate of heat leaving.  
$\frac{dE}{dt}=\ {Q̇\ }_{in}-{Q̇\ }_{out}{}_{}{\ }$  
Thermal capacity: E \= CTR, where TR is the internal refrigerator temperature  
Therefore, $C\frac{d{T}_{R}}{dt}=\ {Q̇\ }_{in}-{Q̇\ }_{out}{}_{}{\ }$  
**Heat Transfer**  
Heat Transfer from the environment into the refrigerator was modeled as proportional to the temperature difference between the interior and exterior. As the temperature difference increases, there is greater heat transfer into the refrigerator.  
Q̇in \=UA(To \- TR)

**Refrigeration Cycle**  
The coefficient of performance (COP) for a Carnot refrigeration cycle while accounting for system inefficiencies is defined as follows:  
COP  \=  μ$\frac{{T}_{R}}{{T}_{O}-{T}_{R}}$, giving us the rate of heat removal as Q̇out \= Pμ$\frac{{T}_{R}}{{T}_{O}-{T}_{R}}$  
The refrigeration and heat transfer equations give values in terms of energy, so they have to be normalized by the heat capacity C in order to keep the state variable consistent as the internal temperature of the refrigerator.   
**Governing Equation**  
We combine the rate of heat transfer in and out to get:   
$\frac{d{T}_{R}}{dt}$ \= $\frac{UA}{C}$(To \- TR) \-$\frac{Pμ}{C}\frac{{T}_{R}}{{T}_{O}-{T}_{R}}$  
When the compressor is turned off, P=0, so the governing equation is   
$\frac{d{T}_{R}}{dt}$ \= $\frac{UA}{C}$(To \- TR)  
**Block Diagram**  
![][image1]  
Our block diagram of the refrigeration cycle looks slightly different from any block diagrams we have worked with this semester. This is due to the fact that we used an on/off controller for our system, which is not something that we studied in this class. We did this because the compressor has an optimal efficiency range, so you don’t want to run it slower or faster, it is just simpler to turn it on and off. Additionally, that would use less electricity because your refrigerator is not constantly running.   
So, our block diagram ends up having two different branches: one that follows the off cycle with just the heat transfer out of the refrigerator using U as the heat transfer coefficient and A being the surface area of the refrigerator. The other branch is the on branch, which first accounts for the compressor with an efficiency of 0.5 before going to our heat transfer equation of the refrigerator. 

**State-Space Model**  
Creating the state space model is quite simple, because there is only a single state variable. The temperature of the refrigerator has no ‘inertia’ term, so the only state that needs to be considered is the internal temperature. Conveniently, the output is also the temperature. The inputs/constants to the system are the  
$[x]=\ {T}_{R}\ \ \ ,\ \ [ẋ]={Ṫ\ }_{R}\ ,\ \ [y]=\ {T}_{R}\ {\ }$  
The system is difficult to model using the standard state-space matrix models, because the relationship between ẋ  and  x is not a linear function. Therefore, there can not be specific A or B matrices. 

In order to analyze our fridge in an extreme condition, we chose to look at the system response of a refrigerator used outdoors on a hot summer day with an ambient room temperature of 30°C. As compared to the control case (ambient temperature at 21°C), the refrigerator compressor was turned on 2.23 times as often. This scales directly with the total energy usage of the refrigerator; we can conclude that the ambient temperature of the refrigerator’s environment directly affects the energy consumption of the system. Increasing the difference between targeted system temperature and ambient temperature of the environment will greatly impact power usage.

Next, we double the thermal capacity of the fridge to model an example where the refrigerator has more items inside it. The system takes about twice as long to heat up and cool down, but only does so about half as often, so the total time the compressor spends on (and therefore the total power used) is unchanged. 

**MATLAB Modeling**  
The governing differential equation was modeled in MATLAB to simulate the refrigerator's response using the parameters defined above. An on/off feedback controller with hysteresis was implemented to regulate the refrigerator's internal temperature. The controller uses the internal temperature as feedback and turns the compressor on or off based on the required temperature range. When the temperature reaches the upper bound of 39°F, the compressor turns on and remains on until the lower bound of 35°F is reached. 

**Logic:** P(t) \= {400W, TR \>= Tmax ; 0W, TR \<= Tmax ; P(t\-), Tmin \< TR \<  Tmax} where P(t\-) represents the previous compressor state

**Closed-Loop Response**  
As shown in the figure to the right, the refrigerator initially increases from the optimal temperature due to heat transfer from the surroundings. Once the upper bound is reached, the compressor turns on and quickly decreases the internal temperature to the lower bound. This cycle repeats approximately every two hours. The cooling period is significantly shorter than the heating period because the compressor’s rate of heat removal is much greater than the rate of heat transfer through the insulation. This is consistent with real refrigerators because the compressor/refrigeration system only runs for a small fraction of the time that the refrigerator is powered on.   
The on/off controller with hysteresis does not converge to a single steady-state temperature. Temperature oscillates within the specified temperature range.  
**Open-Loop Response**  
The open-loop response was simulated with the compressor turned off continuously. As shown in the figure, the refrigerator temperature increases exponentially and approaches an ambient temperature of 21°C. This behavior can be modeled analytically using the governing equation with no compressor power, $\frac{d{T}_{R}}{dt}$ \= $\frac{UA}{C}$(To \- TR).  
Solving the differential equation gives us: Tr(t) \= To \+ (TR(0) \-To)e\-(UA/C) \*t  
The time constant of the refrigerator is 𝛕 \= C/UA \= 84180/(0.37\*4.037) \= 15.65h  
**Reflection on Model**  
This model of the heat transfer and heat capacity of the refrigerator shows that the refrigerator goes above the recommended temperature of 40 degrees Fahrenheit very quickly, in only a couple of hours. This number is not perfectly consistent with on-the-market refrigerator options, which can passively maintain their safe temperature for a much longer time. This is likely due to the heat transfer approximations used, or to the relatively low heat capacity that we decided on. 

## 

## **REFERENCES**

\[1\] “Development of a PID-Controlled Refrigeration System for Reduced Power Consumption,” *ResearchGate*, 2024\. \[Online\]. Available: [https\://www\.researchgate.net/publication/385430635\_Development\_of\_a\_PID-Controlled\_Refrigeration\_System\_for\_Reduced\_Power\_Consumption](https://www.researchgate.net/publication/385430635_Development_of_a_PID-Controlled_Refrigeration_System_for_Reduced_Power_Consumption?utm_source=chatgpt.com)

\[2\] Whirlpool, “Guide to Refrigerator Sizes and Dimensions.” \[Online\]. Available: [https\://www\.whirlpool.com/blog/kitchen/guide-to-refrigerator-sizes-dimensions.html](https://www.whirlpool.com/blog/kitchen/guide-to-refrigerator-sizes-dimensions.html?utm_source=chatgpt.com)

\[3\] MathWorks, “Model a Dynamic Refrigeration Cycle.” \[Online\]. Available: [https\://www\.mathworks.com/help/hydro/ug/ModelADynamicRefrigerationCycle.html](https://www.mathworks.com/help/hydro/ug/ModelADynamicRefrigerationCycle.html?utm_source=chatgpt.com)

\[4\] U.S. Food and Drug Administration (FDA), “Refrigerator Thermometers: Cold Facts About Food Safety.” \[Online\]. Available: [https\://www\.fda.gov/food/buy-store-serve-safe-food/refrigerator-thermometers-cold-facts-about-food-safety](https://www.fda.gov/food/buy-store-serve-safe-food/refrigerator-thermometers-cold-facts-about-food-safety?utm_source=chatgpt.com)

\[5\] “Heat Transfer Mechanisms in Refrigerated Spaces: A Comparative Study of Experiments, CFD Predictions and Heat Load Software Accuracy,” *Energies*, vol. 18, no. 23, Art. no. 6280, 2025\. \[Online\]. Available: [https\://www\.mdpi.com/1996-1073/18/23/6280](https://www.mdpi.com/1996-1073/18/23/6280?utm_source=chatgpt.com)

\[6\] Fantastic Fridges, “How Does a Fridge Work?” \[Online\]. Available: [https\://www\.fantasticfridges.com/younglearners/howdoesafridgework](https://www.fantasticfridges.com/younglearners/howdoesafridgework?utm_source=chatgpt.com)

**Code**   
% Script to evaluate the behavior of a refrigerator  
T\_outside= 21; % deg C  
T\_optimal= 2.78; % deg C  
T\_bound= \[1.67 3.89\]; % deg C  
U= 0.37; % heat transfer coefficient  
P= 400; % W  
A= 4.037; % m^2  
C= 84.18\*10^3; % J/K  
eff= 0.5; % refrigerator efficiency  
T\_outside\_K \= T\_outside \+ 273.15;  
T\_optimal\_K \= T\_optimal \+ 273.15;  
T\_bound\_K \= T\_bound \+ 273.15;  
% integrator setup  
t\_span= \[0 60\*800\];  
T\_0 \= T\_optimal\_K;  
y\_current \= T\_0;  
cooling \= false;              % start with fridge OFF  
t\_all \= \[\];  
y\_all \= \[\];

function dydt \= free(\~,y,cooling,T\_outside\_K,T\_bound\_K,U,A,C,P,eff)

if cooling  
    dydt \= \-P\*eff/C\*(y/(T\_outside\_K-y)) \+ U\*A/C\*(T\_outside\_K-y);  
else  
    dydt \= U\*A/C\*(T\_outside\_K-y);  
end

end  
function \[value, isterminal, direction\] \= fridgeEvents(\~, y, T\_bound\_K)  
% Event 1: crossing the upper bound  
% Event 2: crossing the lower bound

value \= \[y \- T\_bound\_K(2); y \- T\_bound\_K(1)\];

isterminal \= \[1; 1\];                % stop integration when either occurs

direction  \= \[1; \-1\];               % \+1 → only detect upward crossing of Upper  
% \-1 → only detect downward crossing of Lower  
end

options \= odeset('Events', @(t,y) fridgeEvents(t,y,T\_bound\_K), ...  
    'MaxStep', 10, ...  
    'RelTol', 1e-6, ...  
    'AbsTol', 1e-8);  
t\_current \= t\_span(1);

while t\_current \< t\_span(2)

    \[t, y, te, ye, ie\]= ode78(@(t, y) free(t,y,cooling,T\_outside\_K,T\_bound\_K,U,A,C,P,eff), t\_span, y\_current, options);

    t\_all \= \[t\_all; t\];  
    y\_all \= \[y\_all; y\];

    if isempty(te)              % reached final time  
        break;  
    end

    % An event occurred  
    t\_current \= te(end);  
    y\_current \= ye(end,:);

    % Decide which event and flip state  
    if ie(end) \== 1             % hit UPPER bound  
        cooling \= true;  
        fprintf('t \= %.1f s : Hit UPPER → Fridge ON\\n', t\_current);  
    elseif ie(end) \== 2         % hit LOWER bound  
        cooling \= false;  
        fprintf('t \= %.1f s : Hit LOWER → Fridge OFF\\n', t\_current);  
    end  
    t\_span(1)= t\_current;  
end

figure  
plot(t\_all/3600, y\_all-273.15, '-o', 'LineWidth', 1.2, 'MarkerSize', 4\)

xlabel('Time (h)')  
ylabel('Temperature (°C)')  
title('Refrigerator interior temperature')  
grid on  
yline(T\_bound(1),'--','Lower');  
yline(T\_bound(2),'--','Upper');  
yline(T\_optimal,'-','Optimal’);

[image1]: <data:image/png;base64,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edOjRw95/vnn3eLEsSfW4aAEhGPfQN706tVLnnzySbc4ceyJdTgoAeHYN5A3ffr0kYcfftgtThx7Yh0OSkA49g3kzcCBA2XixIluceLYE+twUALCsW8gby677DK566673OLEsSfW4aAEhGPfQN4MHz5cbrvtNrc4ceyJdTgoAeHYN5A3N9xwg/z1r391ixPHnliHgxIQjn0DeTNq1CgZMWKEW5w49sQ6HJSAcOwbyBv9/vpPf/qTW5w49sQ6HJSAcOwbyBv9hfigQYPc4sSxJ9bRg9Ls2bOlZcuW0qpVK1l99dVljTXWkJ/85Cey1lprydprry3rrLOOrLvuurL++uvLBhtsIBtuuKH89Kc/ldatW8tGG20kG2+8sWyyySay6aabymabbSabb765/PznP5cttthCttxyS9lqq61k6623lm222Ua23XZb2X777WWHHXaQHXfcUdq2bSu/+MUvZKeddpJddtlFdt11V9ltt91k9913lz322EP23HNPadeunbRv3146dOgge+21l+y9997y61//WvbZZx/Zd999Zb/99pMDDjjAu9PMQQcdJAcffLB3X9dDDjlEDjvsMO+C9p06dfJuHde5c2f5zW9+I126dJGuXbtKt27d5KijjvKuoXvMMcfIscceK8cdd5wcf/zxcsIJJ3iX6jvppJOke/fucvLJJ8spp5wip556qndFoNNPP11+//vfyxlnnCFnnnmm9OzZU8466yw5++yzvQsQnHPOOfKHP/xBzj33XDnvvPOkd+/e3v859u3bV/r16yfnn3++9O/fXy688EIZMGCAXHTRRd6/VegOc/HFF8sll1wiQ4YMkUsvvdT79ab2fK+44gq58sorZejQoTJs2DD585//LFdddZX3MdbVV18t11xzjfzlL3+Ra6+9Vq6//vrCd1IjR46UG2+8UW666Sa55ZZbvI++Ro8eLbfeeqv3I5Pbb79dxowZI3/7299k7Nixcuedd3q97XHjxsndd98tEyZMkHvuuUfuvfdeb6e+77775O9//7vcf//98sADD8ikSZPkwQcflIceesj7P85HHnlEHn30UZk8ebI8/vjj8sQTT3gXZJgyZYo89dRTMnXqVHn66aflmWeekX/+85/y7LPPynPPPeddZemFF16QGTNmyIsvvigzZ86Ul156ybtc4iuvvCKvvvqq115fe+01ef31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>