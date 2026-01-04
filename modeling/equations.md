# Nonlinear Oscillator Model

## Physical system
Description of the mechanical system and modeling assumptions.

The system considered is a single-degree-of-freedom mechanical oscillator
composed of a mass attached to a spring and a damper.

A nonlinear restoring force is introduced through a cubic stiffness term.
The system may be subjected to an external time-dependent forcing.

## Governing equation
Presentation of the equation of motion.

The motion of the oscillator is governed by the following second-order
ordinary differential equation:

m x¨(t) + c x˙(t) + k x(t) + α x(t)^3 = F(t)

where x(t) denotes the displacement of the mass.

## State-space formulation
First-order dynamical system.

Introducing the state variables:

x1 = x  
x2 = x˙

the system can be written as a first-order dynamical system:

x˙1 = x2  
x˙2 = (1/m) [ -c x2 - k x1 - α x1^3 + F(t) ]

## Parameters and variables
Definition of all variables and parameters.

- x(t): displacement
- x˙(t): velocity
- m: mass
- c: damping coefficient
- k: linear stiffness
- α: nonlinear stiffness coefficient
- F(t): external forcing

## Remarks
Comments on modeling choices and simplifications.

When α = 0, the system reduces to the classical linear mass-spring-damper model.

The nonlinear term introduces amplitude-dependent stiffness, leading to
nonlinear dynamical behaviors such as frequency shifts and possible
bifurcations.