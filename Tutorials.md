# Workflow

> This part primarily introduces the big picture of the software.

## Basic idea

1. Use cryoSPARC to obtain particles with the biological membrane signal at the image center and their corresponding 2D averages;

2. For each 2D average, use methods like Radon transform and Bezier curve fitting to derive the functional expression of that type of biological membrane, which includes information about the membrane center, angle, curvature, etc.;

3. Based on the functional expression of the biological membrane signal and alignment information in cryoSPARC, perform membrane subtraction on all raw images of that type of biological membrane to obtain a membrane-subtracted particle stack;

4. Place the membrane-subtracted particle stack back into the original micrograph for subsequent analysis.

## Basic process

### 1 Obtaining 2D Averages with the membrane center at the image center

The goal is to make the analysis of the membrane signal in the second step more accurate and easier, as the Radon transforma might fail to analyze if the membrane center is not at the image center, especially with significant deviations.

#### 1.1 Creating a series of 2D Average templates with the membrane center at the image center

Select a 2D average with a good signal-to-noise ratio and dominant biological membrane signals from cryoSPRAC. Based on it, by using this software, create a series of 2D average templates where the biological membrane's center is at the image center, the direction is vertical, but with varying curvatures.

Use these new templates to pick particles again, to ensure the accurate positioning of the centers of the particles at the cell membrane.

#### 1.2 Extract Particles & 2D Classification

Extract these new particles for 2D classification. The obtained 2D averages should have their membrane centers at the image center. Use these 2D averages for subsequent analysis.

![Obtaining 2D Averages with the membrane center at the image center](https://github.com/ZhenHuangLab/MemXTerminator/assets/72512698/762aa3be-0342-4185-a0aa-5c05d3db20d3)

### 2 Analyzing 2D Averages to obtain corresponding mathematical models

#### 2.1 Radonfit

This method mainly uses Radon transform and cross-correlation to fit the 2D averages with **simple lines and arcs as models**, obtaining functional expressions that include the membrane center, angle, curvature, etc. It's suitable for **simpler biological membrane models**, such as viral envelopes.

1. Radon Analysis Blinking: Analyze each 2D average to determine the parameters for Radon transform, including crop rate, threshold, and the range of Radon transformation angles.

2. Membrane Analysis: Analyze the 2D averages, obtaining information for each 2D average like membrane center, angle, bilayer distance, monolayer thickness (sigma value after Gaussian fitting), and curvature. This information corresponds to the mathematical model, which can be used to obtain the averaged biological membrane and its mask.

#### 2.2 Bezierfit

This method mainly uses Bezier curves combined with Monte Carlo and genetic algorithms to fit the biological membrane in the 2D averages with **more complex irregular curves as models**, resulting in several control points and corresponding functional expressions. It's suitable for **more complex biological membrane models**, like S-shaped, W-shaped, etc., such as mitochondrial membranes.

1. Using the Monte Carlo method to randomly generate points in the membrane area

2. Preliminary fitting bezier curves using genetic algorithms

3. Adjusting control points using genetic algorithms to optimize fitting results

### 3 Membrane Subtraction

Each type of 2D average corresponds to several raw particle stacks. From the previous analysis of the 2D average, we can obtain the mathematical model of that type of biological membrane, which helps us to locate the membrane signal for each raw particle.

Perform membrane subtraction on each previously extracted raw particle to obtain the corresponding subtracted particle, forming another corresponding particle stack. This stack is the subtracted particle stack.

### 4 Placing the Membrane-subtracted Particles Back into the Micrograph

Replace the original particles in the micrographs with the corresponding membrane-subtracted particles to obtain new micrographs, where the membrane signals can be weakened or even removed.

### 5 Picking Particles in the New Micrograph Using Membrane Protein Templates

In the new subtracted micrographs, use membrane protein templates to pick particles for subsequent analysis.