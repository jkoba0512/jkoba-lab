---
title: "Fixed-parameter feedback can hold the hand near a target under gravity in two musculoskeletal arm models"
authors:
  - me
date: "2026-06-20T00:00:00Z"
publishDate: "2026-06-20T00:00:00Z"
publication_types: ["manuscript"]
publication: "*bioRxiv*"
publication_short: ""
hugoblox:
  ids:
    doi: "10.64898/2026.06.15.732510"
abstract: "Whether fixed-parameter feedback can hold a musculoskeletal arm near a target depends on both the plant and the implemented controller. We compare muscle-length reflex and endpoint PD/PID controllers in the 34-muscle MyoSuite myoArm after correcting the simulation start state and muscle-force allocation. On a predefined grid of 5640 settings, 163 met the near-target criterion (mean hand error <0.05 m, drift <0.005 m, maximum joint speed <0.01 rad/s); one setting from each of 11 successful groups also held in all three windows of 18.6-s runs from nine nearby starts. These are hand holds, not joint-posture holds, using static plant information. Frozen-controller tests with series compliance and damping showed preserved holding, condition-dependent departures and separately classified force-equilibrium domain stops. In a post-hoc nominal-start follow-up, shortening one oscillating setting's controller period from 20 to 4 ms at unchanged gains recovered holding at two physics steps; its mechanism was not isolated. No qualifying native full-state spectrum was obtained for any controller in the local-diagnostic set. In a separate post-hoc test at verified static equilibria, the open-loop mechanics with excitation fixed at holding activation had positive real eigenvalues of 4.08 and 1.22 s−1 in two rigid-model settings. Perturbations grew over 0.5 s at consistent rates for both signs and two physics steps. Fixed-parameter feedback can therefore maintain near-target hand holding in the tested model, while the mechanics at fixed holding activation need not be locally restoring. These results establish neither general closed-loop stability, biological validity nor a need for learned or predictive control. The submitted general failure claim is withdrawn."
tags:
  - Musculoskeletal Simulation
  - Motor Control
  - Equilibrium-Point Control
  - Impedance Control
  - MyoSuite
featured: false
links: []
---
