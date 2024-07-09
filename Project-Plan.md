# Predicting Trajectories with Physics Informed Neural Networks

This project will explore using Neural Networks to solve systems of ordinary and partial differential equations, with a specific focus on those that represent physical systems. The main goal of the project will be to accurately model balistics with a complex projectile, specifically the [note](https://www.andymark.com/products/frc-2024-am-4999) used in the 2024 FIRST Robotics game, CRESCENDO.

The interesting problem in the CRESCENDO game is that the projectile, [a foam donut called a 'note'](https://www.andymark.com/products/frc-2024-am-4999) is often launched with spin to increase sability. But this gyroscopic stability will also mean that the angle of the velocity vector relative to the orientatino of the projectile will change over the course of its trajectory, and this will result in a change in drag. Additionally, there may be other forces induced by the motion of the robot launching the projective. So, for this project, we will develop neural networks that can predict trajectories with complex drag functions, based both on simulations, and on data collected from the robots.

We will begin by studying:

Ballistics equations
Calculating systems of ODEs
Basic dense neural networks
Basic machine vision processing
Once students are comfortable with the basics, we will move on to:

Modeling systems with Recurrent and LSTM neural networks
Developing a physics informed neural network.
The physics informed network is very likely to be a combination of the traditional blassitics equations with the addition of a learned function for drag, however, we might discover that the drag function can be learned and predicted through other machine learning techniques.

## Overview

The basic idea of the project is to collect data from real trajectories -- robots flinging foam "notes" -- by video recoding the trajectories from the side, then extracting the position and orientation of the note using machine vision. Then we will train a model on the real data. Training the model will fit parameters for the trajectories to the data, then we can use the model to predict trajectories from the initial conditions. 

The important consideration for this project is that the "note" is not a ball, so its orientation will affect its drag. The notes are spun when they are launched to increase their stability, so there is a gyroscopic stability that will tend  to keep the note at the launch angle through its trajectory. Because the velocity vector will change over the trajectory, this means that the area of the note exposed to drag will change, and this variable drag must be accounted for to make accurate predictions. 

![](https://busboom-software-studio.github.io/PINNiped/img/trajectory.png)

Additionally, we don't know what the drag coefficient is for the note even if its effective area was not changing. Specifically, there is an unknown drag force function that is parameterized by:

* The orientation of the note relative to the velocity vector
* The magnitude of the velocity

Because the object is spinning, we will also have to deal with a transverse mangus lift force, but we'll deal with that later. 

The drag equation is:

The equation is:
$$F_{\rm d} = \tfrac{1}{2} \rho u^2 c_{\rm d} A$$
where
* $F_{\rm d}$ is the drag force, which is by definition the force component in the direction of the flow velocity,
* $\rho$ is the mass density of the fluid,<ref>For the Earth's atmosphere, the air density can be found using the barometric formula. Air is 1.293 kg/m³ (0.0805 lb/ft³) at 0°C (32°F) and 1 atmosphere</ref>
* $u$ is the flow velocity relative to the object,
* $A$ is the reference area, and
* $c_{\rm d}$ is the drag coefficient – a dimensionless coefficient related to the object's geometry and taking into account both skin friction and form drag. If the fluid is a liquid, $c_{\rm d}$ depends on the Reynolds number; if the fluid is a gas, $c_{\rm d}$ depends on both the Reynolds number and the Mach number.

The trajectory of a note ought to be a parabola in the absence of drag, so we can attribute deviations from a parabola to the drag force. We can calculate ( observe ) the velocity, and $\rho$ is a constant, so from experimental data we can infer the value of $u^2 c_{\rm d} A$, parameterized but the angle between the velocity vector and the major axis of the note. 

For ballistic trajectories, it may be simplest to fit to the function using [traditional curve fitting techniques](https://education.molssi.org/python-data-analysis/03-data-fitting/index.html), but we will also try using a PINN to compare the results. 


# Project Phases

The final workflow for developing the trajectory model will be:

* Collect trajectory data by videoing notes being launched
* Extract trajectory data from the videos using machine vision
* Train a model using the trajectory data
* Use the model to predict trajectories from initial conditions. 


Because the real trajectory data will be time consuming to collect, we should develop synthetic videos or trajectories to develop our programs. Developing these videos will involve:

* Creating synthetic trajectory data using the ballistic and drag equations. 
* Animating the data using realistic projectiles and backgrounds. 
* Converting the animations to videos. 

Some of the programs will will write are: 

* Extract trajectory data from a video
* Fit a collection of trajectories to the equations and estimate parameters
* Synthesize a trajectory and save the data
* Create an animation from a trajectory. 

