# Interactive model notes

## Kuramoto phase oscillator model

The page integrates `dθᵢ/dt = ωᵢ + (K/N) Σⱼ sin(θⱼ − θᵢ)` using explicit Euler steps of Δt = 0.02 (dimensionless) and three steps per visual frame. Intrinsic frequencies use a seeded normal-like sample with adjustable standard deviation. Initial phases and frequencies are reproducible from seed 2026 when reset. The mean-field coupling is computed in O(N) per integration step. `r = |N⁻¹ Σ exp(iθⱼ)|` is plotted as the order parameter. This educational model assumes global coupling and does not represent empirical data. At K = 0, phases evolve independently at their sampled frequencies; identical frequencies with positive coupling tend toward phase alignment.

## Rescorla–Wagner model

Each trial samples reward from a Bernoulli process; expected value follows `V(t+1)=V(t)+α[R(t)−V(t)]`. Prediction error is `δ(t)=R(t)−V(t)`. Linear congruential random generation with the selected seed makes outcomes reproducible. At α = 0, value does not update; at α = 1, the next value equals the current outcome. The model omits action selection, multiple cues, temporal discounting, and biological mechanism. Associations between dopamine activity and reward prediction errors are a research framework, not evidence that this scalar equation models dopamine neurons.

Both models are synthetic, educational illustrations. Neither produces research findings, clinical predictions, or validated biological estimates.
