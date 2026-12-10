---
layout: project
title: Wrench Design
description: FEM analysis on wrench design
technologies: n/a
image: /assets/images/2026wrench/wrench.png
---

This project involved using FEM analysis on torque wrench designs, and comparing the results to beam-theory-based calculations. 







**Part 1**

*calculations*

The first part of this project is to calculate the deflection, the stress, and the safety factors for a given, baseline design. The properties of this baseline are given below:

___________________________________________________________________________
name = ’M42 Steel’; % material name

M = 600; % max torque (in-lbf)

L = 16; % length from drive to where load applied (inches)

h = 0.45; % width

b = 0.5; % thickness

E = 32.E6; % Young’s modulus (psi)

nu = 0.29; % Poisson’s ratio

su = 370.E3; % tensile strength use yield or ultimate depending on material (psi)

KIC = 15.E3; % fracture toughness (psi sqrt(in))

sfatigue = 150.e3; % fatigue strength from Granta for 10^5 cycles, R = -1 (used roughly)

rho = 0.29 % pound per cubic inch

cost = 6 % dollars per pound

recyclable = ’yes’ % look for check mark

fresh_water_resistance = ’acceptable’ % from database

machinability = ’average’ % machinability rating

______________________________________________________________

My code returned these results:

* deflection = 0.42 in

* normal stress = 35.56 ksi

*FEM simulation*

From the simulation, I recieved these values:

* deflection = 0.37 in

* normal stress = 34 ksi

*discussion*

The FEM values were undersetimates, but they were generally consistent with the results of the calculations. The normal stress was correct except for points of stress concentration. Because my calculations are based on beam theory and focus on the properties of the handle, this is expected. 

The deflection was underestimated by the FEM analysis. This may be due to the way the driver at the end of the wrench is modeled. It is also possible FEM generally differs from pure beam theory calculations. 

As seen in the pictures below, I used a point close to the center of the wrench driver to estimate the max stress, because there were signifcant stress concentration points on the driver itself. 

**Part 2**

By iterating with my script, I created this design:

______________________________________________________________________________________________
name = '1095 Carbon Steel'; % material name

M = 600; % max torque (in-lbf)

L = 21; % length from drive to where load applied (inches)

h = 0.31; % width

b = 0.95; % thickness

E = 30.E6; % Young's modulus (psi)

nu = 0.29; % Poisson's ratio

su = 86.E3; % tensile strength use yield or ultimate depending on material (psi)

KIC = 47.E3; % fracture toughness (psi sqrt(in))

sfatigue = 60.e3; % fatigue strength from Granta for 10^5 cycles, R = -1 (used roughly

rho = 0.280; % pound per cubic inch

cost = 0.7; % dollars per pound

recyclable = 'yes'; % look for check mark

fresh_water_resistance = 'acceptable'; % from database

machinability = 'average'; % machinability rating

_______________________________________________________________________

Below is a model of my design. Although I made the head of the wrench larger to accomodate the driver, I considered this to be a negligible factor in stress and deflection analysis, because the additional material is close to the driver (where the deflection is fixed at 0). 

![Shaded rendering of earlier version]({{ "/assets/images/2026wrench/wmeasure.png" | relative_url }}){: .inline-image-c style="width: 576px"}

The material I chose was 1095 carbon steel. It has the same corrosion resistance as tool steel, is generally machinable, and has 1) lower strength and 2) higher fracture resistance. This indicates this steel is harder and more brittle, which will satisfy the requirements better than a tougher steel. The price is low, and the weight is manageable, although heavier than the first design. 

This design yielded these values in the script calculations:

* deflection = 1.25 in

* normal stress = 39.43 ksi

![Shaded rendering of earlier version]({{ "/assets/images/2026wrench/wimprove.png" | relative_url }}){: .inline-image-c style="width: 576px"}

*FEM analysis*

With my FEM model, I fixed the driver part of the wrench at 0 deflection, and I applied a force of 28.5 lbf at the end of the 21 in wrench. 

![Shaded rendering of earlier version]({{ "/assets/images/2026wrench/wload.png" | relative_url }}){: .inline-image-c style="width: 576px"}

The FEM calculated the following:

* deflection = 1.29 in

* normal stress = 39 ksi

These numbers were comparable to the script calculations.

![Shaded rendering of earlier version]({{ "/assets/images/2026wrench/wgrad.png" | relative_url }}){: .inline-image-c style="width: 576px"}

The script found these properties for the wrench design. These numbers make the design a good product for practical use, although the weight could be heavy compared to what is needed. 

* weight = 1.73 lbs

* price = 1.21 dollars

* corrosion resistance: good

*reflection*

* *What other environmental, economic, safety or aesthetic factors would you consider in a design that you were going to manufacture and sell?*

If I were to continue designing this wrench as a product, I would primarily focus on the surfaces that a consumer would touch and otherwise evaluate for the quality of the wrench. I would design and choose materials for the handle (which was not considered in this project), round sharp corners in the base design, and work on the surface finish and fitting of the final product. These considerations create a product that is safer, more comfortable to use, and more appealing for a consumer.  

* *What additional information, knowledge and skills would you need to acquire to fullydesign, cost and manufacture such a torque wrench?*

To finish manufacturing this wrench, I would need to know what finishes would give my wrench visual appeal and longevity, what materials are preferred in tool handles, and what the best design for a handle attachment would be. I would also need to know the associated costs with these factors.

* *Beyond Google searching and AI queries, and if your job depended on it, how would you go about acquiring the requisite knowledge and skills and where might you find needed information?*

If I worked in a tool manufacturing location, I would seek to borrow and assess existing handle designs and finishing methods, because this would possibly reduce additional costs. Otherwise, I would use contacts with other people in similar industries to gather ideas and recieve expert opinions. 

* *As you consider the above questions, why do you think that lifelong learning is essential for engineers? How do you envision yourself approaching continuous learning throughout your career?*

Engineers are equipped to create modern solutions. These solutions can be new, unproven ideas, which makes it important for us engineers to constantly learn and innovate. 


**Addendum**

*criteria*

The goal of this project was to compare torque wrench designs to criteria listed below:

From the numerical properties, I wrote a Matlab script to calculate the relevant criteria. These criteria were:

* 1 in deflection or greater at handle

* Xo > 2; safety factor for yielding

* Xk > 2; safety factor for fracturing

* Xs > 2; safety factor for fatigue

*code*

To calculate values for my designs, I wrote the following piece of code. This code corresponds with the material property inputs for the two steels used (M42 tool and 1095 carbon).

_____________________________________________________________________________________________

I=(b*h^3)/12;

LPD = (M*L^2)/(3*E*I);

fprintf('load point deflection: %.2f in \n', LPD)

stress = M*(h/2)/I/10^3;

fprintf('max normal stress: %.2f ksi \n', stress)

xo = su/stress/10^3;

fprintf('safety factor for strength: %.2f \n', xo)

a = 0.04;

F = 1.12;

Sg = 6*M/(h^2*b);

K = F*Sg*sqrt(pi*a);

xk = KIC/K;

fprintf('safety factor for crack growth: %.2f \n', xk)

xs = sfatigue/(stress*10^3);

fprintf('safety factor for fatigue: %.2f \n', xs)

n = 0;

if LPD<1

   disp('deflection not satisfied')

   n = n + 1;

end

if xo<2

   disp('yield strength not satisfied')

   n = n + 1;

end

if xk<2

   disp('fracture not satisfied')

   n = n + 1;

end

if xs<1.5

   disp('fatigue not satisfied')

   n = n + 1;

end

if n == 0

   disp('all conditions met')

end

weight = b*h*L*rho;

fprintf('unit weight: %.2f lbs \n', weight)

price = weight*cost;

fprintf('unit price: %.2f dollars \n', price)
________________________________________________________________________________________________________

