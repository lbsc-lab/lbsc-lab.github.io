# Interactive model notes

## Kuramoto phase oscillator model

The page integrates `dθᵢ/dt = ωᵢ + (K/N) Σⱼ sin(θⱼ − θᵢ)` using explicit Euler steps of Δt = 0.02 (dimensionless) and three steps per visual frame. Intrinsic frequencies use a seeded normal-like sample with adjustable standard deviation. Initial phases and frequencies are reproducible from seed 2026 when reset. The mean-field coupling is computed in O(N) per integration step. `r = |N⁻¹ Σ exp(iθⱼ)|` is plotted as the order parameter. This educational model assumes global coupling and does not represent empirical data. At K = 0, phases evolve independently at their sampled frequencies; identical frequencies with positive coupling tend toward phase alignment.
