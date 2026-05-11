--- 
title: Maxwell's Equations
draft: false
tags:
- CEM


---


||Differential Form|Integral Form|
|---|---|---|
|Ampère's Law| $$\nabla \times \vec H = \vec J_v + \frac{\partial D}{\partial t}$$ | $\oint_L \vec H \cdot d\vec \ell = \int_S \vec J_v \cdot d\vec s + \frac{d}{dt}\int_S \vec D \cdot  d\vec s$|
|Faraday's Law| $$\nabla \times \vec E = - \frac{\partial B}{\partial t}$$| $\oint_L \vec E \cdot d\vec \ell = - \frac{d}{dt} \int_s \vec B \cdot d\vec s $ |
| Gauss' Law | $$\nabla \cdot \vec D = \rho$$ | $\oint_S \vec D \cdot d\vec s = Q_{\text{enc}}$ |
| NMM | $\nabla \cdot \vec B = 0$ | $\oint_S \vec B \cdot d\vec s = 0$

## Constitutive Relations
$\vec B = \mu \vec H$

$\vec D = \epsilon \vec E$

## Divergence (Guass') Theorem
The volume integral of the divergence of a field F, is the same as the flux integral of F through the bounding surface.

$\int_V (\nabla \cdot \vec F) dV = \oint_S \vec F \cdot d\vec s$


## Stokes' Theorem
The open-surface flux integral of the curl of F, is the same as the closed loop-integral (circulation) of F along bounding curve L.

$\int_S (\nabla \times \vec F) \cdot d\vec s = \oint_L \vec F \cdot d\vec \ell$ 