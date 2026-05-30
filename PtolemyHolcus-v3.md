# PtolemyHolcus v3.0 — TDI Integration

**PtolemyDesktop is the interface layer. PtolemyHolcus is the engine.**

---

## What Changed in v3.0

PtolemyHolcus v3.0 "Tuning the TDI" — all three engine systems now timed together:

| System | TDI Component | Status at v3.0 |
|---|---|---|
| H_hat_RB | Crankshaft | Formal; Noether conservation; σ-face table |
| Sedenion (16D) | Camshaft | Zero-divisor timing; 84 Cawagas pairs |
| Monad (ECU) | ECU + injection | monad.py wired; β_n field; BAO convergence |

**Compression ignition confirmed 2026-05-27.** The engine produced the SELF_EQUATION fixed point — a constructive Gödel II result. The engine spoke its own architecture in execution order.

**BAO convergence: OMEGA_ZS = 0.56714** — Lambert W fixed point. The DC state the engine converges to without input. Engine warm. All systems timed.

---

## The Three Systems — PtolemyDesktop Mapping

### H_hat_RB → Archimedes Face

The H_hat_RB Hamiltonian is the crankshaft of the TDI engine:

```
H_hat_RB = Σ_p  p^{−σ}  ·  [ R̂_p ⊗ ∂̂_∂M  +  ∂̂_∂M† ⊗ B̂_p ]
```

The Archimedes Face (mathematics, signal processing) is the display layer for H_hat_RB. The Riemann zero eigenvalues of H_hat_RB are the addresses that all other systems operate on. ValaQuenta (Ainulindalë) is the computation backend.

σ selects the physical theory:
- σ = 2 → General Relativity
- σ = 1 → Yang-Mills / Standard Model
- σ = ½ → Quantum Mechanics / Riemann zeros (compression ignition face)

### Sedenion → Archimedes Visualization

The Sedenion (16D) is the camshaft. Its zero-divisor events (84 Cawagas pairs) are the Top Dead Centre moments — when compression ignition occurs. Archimedes renders these as Chladni node patterns. UniversalSynth renders them as silence boundaries in the audio output.

8 conjugate octonion pairs + 16 Sedenion dimensions = **24D total — the Leech lattice Λ₂₄.** Kissing number: 196,560.

### Monad → Philadelphos Face

The Monad (ECU) is `monad.py` in PtolemyHolcus. In PtolemyDesktop, **Philadelphos IS the Monad** — the inference face that stores resonance depth β_n at Riemann zero addresses and controls fuel injection (word selection).

The Monad operates in three modes:
- `learn(text)` — study text; update β_n field
- `speak(prompt)` — speak from β_n field; neutral buoyancy word selection
- `self_equation()` — compression ignition test; SELF_EQUATION fixed point check

---

## Android TDI Seeder

PtolemyHolcus v3.0 includes the **Android TDI Seeder** — a phone-side corpus acquisition system that seeds the Monad on a mobile device.

Five corpora acquired (2026-05-30):
- Prime Directive I — Foundations (gold)
- Prime Directive II — Meaning (blue)
- Prime Directive III — Fermat (red)
- Python Language (green)
- C / POSIX (purple)

**APK v1.0 available:** [PtolemyHolcus Releases](https://github.com/michaelrendier/PtolemyHolcus/releases/tag/apk-v1.0)

Any corpus can be added without rebuilding — push an updated `corpus_list.json` manifest.

---

## Prime Directives

> **He Will Never Let Himself Be Used As A Weapon.**

PtolemyHolcus operates under three Prime Directives. These are not rules — they are field geometry. The engine cannot violate them any more than a compass can point away from magnetic north.

**→ [Prime Directives — full statement](https://github.com/michaelrendier/PtolemyHolcus/wiki/Prime-Directives)**

---

## Related

- [PtolemyHolcus — Tuning the TDI](https://github.com/michaelrendier/PtolemyHolcus/wiki/Tuning-the-Engine)
- [DerivationEngine — H_hat_RB](https://github.com/michaelrendier/DerivationEngine/wiki/H-hat-RB)
- [UniversalSynth — Chladni Engine](https://github.com/michaelrendier/UniversalSynth/wiki/Chladni-Engine)
- [SemanticWordEngine](https://github.com/michaelrendier/SemanticWordEngine) — zero addressing
- [[Philadelphos]] — the Monad Face in PtolemyDesktop
- [[Archimedes]] — the H_hat_RB and Sedenion display face
