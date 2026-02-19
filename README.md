>.Chaos Theory Simulations ("Project")

*)This repository contains a collection of chaos theory simulations implemented in Python as part of my learning process in nonlinear dynamics and scientific computing.

*)This is not an original research project. The systems implemented here are well-known classical chaotic models. The goal of this repository is to understand the mathematics, numerical methods, and visualization techniques involved in simulating chaotic systems.

----------------------------------------------------------------------

>>Overview

//The repository currently contains three simulations://

1. Lorenz Attractor

    Implementation of the Lorenz system originally introduced by Edward Lorenz.

    System of three coupled nonlinear differential equations

    Numerical integration using SciPy

    3D phase space visualization using Matplotlib

    Demonstrates sensitive dependence on initial conditions

2. Double Pendulum

    Simulation of a double pendulum derived using classical mechanics.

    Equations derived using Lagrangian mechanics

    Numerical solution using SciPy ODE solvers

    Animation built with Matplotlib

    Illustrates chaotic motion for certain initial conditions

    Planned improvement:

    Add trajectory trail visualization to better highlight chaotic behavior

3. Three-Body Problem

    Numerical simulation of three gravitationally interacting bodies under Newtonian gravity.

    Coupled second-order differential equations

    Converted into first-order system for numerical integration

    Visualizes complex and chaotic orbital dynamics

---------------------------------------------------------------------------
>>Tech Stack

 -Python

 -NumPy

 -Matplotlib

 -SciPy

 -SymPy
---------------------------------------------------------------------------------

This project focuses on understanding how these libraries work together for mathematical modeling and visualization.

Demo

YouTube Demo
https://youtu.be/a917H5UJOXY?si=CS_NIDfryQ7n_7Me
[![Watch the demo]

--------------------------------------------------------------------------------

References

This project was built while learning from the following educational resources.

>>YouTube Channels

Younes Lab

Sabine Hossenfelder

Mr. P Solver

Papers and Concepts

Lorenz

Standard formulations of the double pendulum using Lagrangian mechanics

Newtonian gravitational formulation of the three-body problem

If certain implementation patterns resemble tutorial structures, that is because the systems were studied from these sources and then re-implemented as part of my learning process.
-------------------------------------------------------------------------------------
Purpose of This Repository

Practice implementing nonlinear differential equations

Develop intuition for chaotic systems

Improve scientific computing skills in Python

Strengthen understanding of numerical integration methods

This repository reflects a learning process and ongoing improvement rather than polished production-level work.

-----------------------------------------------------------------------

Future Improvements

Add trajectory trails to the double pendulum simulation

Possibly add parameter controls or interactivity

------------------------------------------------------------------------