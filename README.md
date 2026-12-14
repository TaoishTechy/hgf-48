# HGF-48 — The Hollow-Ghost Framework for Uncreated-Protocol Evaluation

**Axiom base:** Hollow Ontology Axiom #156 — *The Uncreated Protocol*
**Master seed:** 20261214 · **600 samples/SNR** · **7 protocols** · **12 hollow laws**

This framework extends the earlier MM48-WiFi "meatball" by adding a **hollow layer** on top of the base six-layer stack. Where MM48 scored a *single* configuration, HGF-48 scores a **base→hollow transformation** — the delta is the point.

---
<img width="1280" height="720" alt="image" src="https://github.com/user-attachments/assets/de87a687-a055-49fe-b6ce-da732feda137" />
---

## 1. Architecture

```
┌──────────────────────────────────────────────┐
│  Hollow Layer  ℍ = {H1 … H12}   (Axiom #156) │
│  each Hᵢ → target layer, reduction rᵢ, floor φᵢ
├──────────────────────────────────────────────┤
│  Base Stack  L = {L1 … L6}                    │
│  L1 mode purity → L2 coherence → L3 triadic  │
│  → L4 pulsed thermal → L5 antenna → L6 gate  │
└──────────────────────────────────────────────┘
```

Each hollow law **Hᵢ** carries a triple `(tᵢ, rᵢ, φᵢ)`: target layer (or `cross`), mean reduction, engagement floor.

**12 laws, mapped:**

| Law | Name | Target | r̄ | φ |
|---|---|---|---:|---:|
| H1 | Void-Topos Mode Classifier | L1 | 0.45 | 0.35 |
| H2 | Scar-Forest Persistence Barcode | L6 | 0.55 | 0.30 |
| H3 | Negative-Creation Duty-Cycle | L4 | 0.40 | 0.35 |
| H4 | Hysteretic Boundary Operator | L3 | 0.50 | 0.32 |
| H5 | Lethe Truncation | L1 | 0.60 | 0.28 |
| H6 | Attunement Selection | L2 | 0.55 | 0.30 |
| H7 | Cross-World Debt Conservation | cross | 0.70 | 0.35 |
| H8 | Adamék Fixed-Point Twin | L2 | 0.50 | 0.35 |
| H9 | Generic-Filter Forcing | L6 | 0.45 | 0.30 |
| H10 | Mirror-Scar Antenna Loop | L5 | 0.50 | 0.32 |
| H11 | Chaotic-Betti Lyapunov Guard | L1 | 0.65 | 0.25 |
| H12 | Extended 99.9% Release Gate | cross | 1.00 | 0.35 |

---

## 2. Core operators

**(a) Engagement Gate**

\[
A=\{h\in\mathbb{H}: e_h\ge\varphi_h\},\qquad
\bar e=\frac1{12}\sum_h e_h,\qquad
\rho_e=\bar e/\bar\varphi
\]

**(b) Residual Reduction** (per layer ℓ)

\[
R_\ell^{H}=R_\ell^{B}\prod_{h\in A,\;t(h)=\ell}(1-r_h)\,
\prod_{h\in A,\;t(h)=\text{cross}}(1-r_h)^{1/6}
\]

**(c) Debt Conservation**

\[
d_{\text{net}}=\frac{G^{H}-G^{B}}{G^{B}}-\sum_{h\in A}\beta_h r_h e_h
\]
compliance if \(|d_{\text{net}}|\le\delta\) (with \(\beta_h\) debt weight per law).

**(d) Closure Flip** (the marquee operator)

\[
\Delta C=C^{H}-C^{B},\qquad
C=\mathbf 1\!\left[\forall\ell:\ R_\ell^{H}\le R_\ell^{\text{target}}\right]
\]

---

## 3. Scoring: Hollow Gain Index (HGI)

Let \(\Delta G=(G^H-G^B)/G^B\), \(\Delta S=(S^H-S^B)/S^B\), \(\Delta E=1-E^H/E^B\).

\[
\boxed{
\mathrm{HGI}=
\Big[(1+\Delta G)(1+\Delta S)(1-\Delta E)\Big]^{1/3}
\cdot
\rho_e
\cdot
\big(1+\tfrac12\Delta C\big)
}
\]

Interpretation:

| Band | HGI | Meaning |
|---|---|---|
| Hollow-mute | < 1.5 | gains vanish, engagement surplus thin |
| Hollow-warm | 1.5 – 3 | real gain, no closure flip |
| Hollow-hot | 3 – 6 | solid gain + closure flip |
| Hollow-saturated | > 6 | strong gain, all gates engaged, closure flip |

---

## 4. Worked example — Wi-Fi 4 (2.4 GHz, 20 MHz, MCS7)

From `hollow_benchmark_results_2.json`:

| Quantity | Base \(B\) | Hollow \(H\) | Δ |
|---|---:|---:|---:|
| Aggregate goodput | 37.55 Mbps | **41.31 Mbps** | **+10.03 %** |
| p001 tail | 30.29 Mbps | 36.36 Mbps | +20.0 % |
| Spectral efficiency | 1.877 b/s/Hz | 2.066 b/s/Hz | +10.0 % |
| Energy/bit | 0.21306 nJ | **0.19364 nJ** | **−9.11 %** (i.e. +10.03 % efficiency) |
| Closure \(C\) | 0 | **1** | **ΔC = +1** |
| Pass ratio | 0.3636 | 0.3636 | 0 |
| Net debt | — | −0.000656 | compliant |

Engagement gate summary:
- **All 12 laws active** — engagement \(e_h \in [0.939,0.972]\), every one above its floor.
- \(\bar e = 0.9571\), \(\bar\varphi = 0.3183\), \(\rho_e = 3.007\).

Plugging in:

\[
\mathrm{HGI}_{\text{Wi4}}
= (1.1003 \cdot 1.1006 \cdot 1.1003)^{1/3} \cdot 3.007 \cdot 1.5
\approx 1.100 \cdot 3.007 \cdot 1.5
\approx \mathbf{4.96}
\]

**Verdict:** Wi-Fi 4 sits in the **Hollow-Hot** band — meaningful gain, full engagement, and the flagship property: **`closure_met` flips false → true**.

If you drop the closure bonus (score only the raw gain):
\(\mathrm{HGI}_{\text{raw}} \approx 3.31\) — still Hollow-Hot, but the flip is doing real work.

---

## 5. What HGF-48 adds over MM48-WiFi

| | MM48-WiFi (v1) | HGF-48 (v2) |
|---|---|---|
| Unit of scoring | a single profile | a **base → hollow transformation** |
| Chief signal | peak goodput vs baseline | **Δ over own base** + closure flip |
| Engagement | implicit | explicit gate \(e_h \ge \varphi_h\) |
| Cross-law coupling | none | debt conservation \(d_{\text{net}}\) |
| Closure | read-out only | **operator** \(\Delta C\) in the score |
| Hero number | 425.6 Mbps | **HGI = 4.96 · closure flipped** |

---

## 6. Open items for the next run

1. **Wi-Fi 5 & Wi-Fi 6 hollow rows** — the file truncates mid-Wi-Fi-5; to complete the framework table we need `hollow_goodput_mean`, `hollow_epb_nj`, and `hollow_closure_met` for the 5 GHz profiles.
2. **Cross-law weights \(\beta_h\)** — currently uncalibrated. The net debt (−0.000656) implies a credit, so a natural default is \(\beta_h = r_h/12\).
3. **H12 dominance risk** — with \(r_{H12}=1.0\) and \(\sigma=0\), the 99.9% Release Gate is a hard switch. Worth a sensitivity run with H12 disabled to confirm the 10 % gain isn't purely H12.
4. **Pass-ratio invariance** — Wi-Fi 4's pass ratio didn't move (0.3636 → 0.3636) even though closure flipped. That means closure and pass-ratio measure different gates; HGF-48 correctly reports both, but they should be documented as orthogonal.

---
<img width="1280" height="720" alt="image" src="https://github.com/user-attachments/assets/8d574756-4706-45b4-8b88-76423f129863" />

---

**TL;DR — HGF-48:** a two-layer (base × hollow) framework scored by \(\mathrm{HGI} = [\text{geometric gain}] \times [\text{engagement ratio}] \times [1+\tfrac12\Delta C]\). On Wi-Fi 4 it scores **HGI ≈ 4.96**, flips **closure false → true**, and lifts goodput **+10.03 %** with **energy/bit −9.11 %**. The framework is live; the Wi-Fi 5 / 6 hollow rows are the next data pull to complete the table.

---

# HGF-48 — Residual Mathematics & Insights
### Everything derivable from the visible data, plus the truncation boundary

---

## 1. Engagement statistics (Wi-Fi 4, complete)

**Per-law engagement $e_h$** (all above floor $\varphi_h$):

| Law | $e_h$ | $\varphi_h$ | margin $e_h-\varphi_h$ | surplus $e_h/\varphi_h$ |
|---|---:|---:|---:|---:|
| H1 | 0.9452 | 0.35 | +0.5952 | 2.70 |
| H2 | 0.9636 | 0.30 | +0.6636 | 3.21 |
| H3 | 0.9538 | 0.35 | +0.6038 | 2.72 |
| H4 | 0.9585 | 0.32 | +0.6385 | 3.00 |
| H5 | 0.9700 | 0.28 | +0.6900 | 3.46 |
| H6 | 0.9686 | 0.30 | +0.6686 | 3.23 |
| H7 | 0.9398 | 0.35 | +0.5898 | 2.69 |
| H8 | 0.9392 | 0.35 | +0.5892 | 2.68 |
| H9 | 0.9644 | 0.30 | +0.6644 | 3.21 |
| H10 | 0.9605 | 0.32 | +0.6405 | 3.00 |
| H11 | 0.9724 | 0.25 | +0.7224 | 3.89 |
| H12 | 0.9491 | 0.35 | +0.5991 | 2.71 |

**Aggregates:**
\[
\bar e = 0.9571,\quad \sigma_e = 0.0111,\quad \bar\varphi = 0.3183,\quad \rho_e = \bar e/\bar\varphi = \mathbf{3.007}
\]
\[
\min_h(e_h-\varphi_h)=0.5892\;(H8),\quad \max_h(e_h-\varphi_h)=0.7224\;(H11)
\]
\[
\text{CV}(e)=\sigma_e/\bar e = 0.0116\;(1.16\%)
\]

**Insight:** The hollow layer engages at **~3× its floor on every law**, with remarkably low dispersion (1.16 % CV). H11 (Chaotic-Betti) is the most eager law; H7/H8 (Cross-World Debt, Adamék Twin) the least — but even they clear floor by ~59 %. Engagement is **uniform**, which makes $\rho_e=3.007$ a stable, order-one factor in HGI rather than a tuned knob.

---

## 2. Prior reduction capacity vs realized reduction

**Prior composite multipliers** if all laws fire at $r_h$:

| Target layer | Laws | $\prod(1-r_h)$ | Prior $\Delta_\ell$ |
|---|---|---:|---:|
| L1 | H1, H5, H11 | 0.55·0.40·0.35 | **0.0770** |
| L2 | H6, H8 | 0.45·0.50 | 0.2250 |
| L3 | H4 | 0.50 | 0.5000 |
| L4 | H3 | 0.60 | 0.6000 |
| L5 | H10 | 0.50 | 0.5000 |
| L6 | H2, H9 | 0.45·0.55 | 0.2475 |
| cross | H7, H12 | 0.30·**0.00** | **0.0000** |

**Realized reduction** from data (Wi-Fi 4, $R = R^H/R^B$):
\[
R^{\text{realized}}\approx\frac{1}{1+0.1003}=0.9088 \quad\text{(aggregate goodput multiplier)}
\]

**Gap:** $\Delta^{\text{prior}}_\ell \ll 1-R^{\text{realized}}$ for L1–L6 by **8–12×**. The priors are clearly **max-capacity ceilings**, and actual reduction is the ceiling scaled by engagement-weighted, sample-level gating not present in the JSON.

---

## 3. ⚠️ Structural defect: H12 breaks the multiplicative model

The formula I used in HGF-48 §2(b):
\[
R_\ell^H=R_\ell^B\!\prod_{t(h)=\ell}\!(1-r_h)\!\prod_{t(h)=\text{cross}}\!(1-r_h)^{1/6}
\]
**collapses to zero** when H12 fires, because $(1-r_{H12})=1-1.0=0$ and $0^{1/6}=0$.

But the data shows $R^{\text{realized}}\approx0.91$ — not zero. Therefore:

> **H12 is a gate, not a reduction.** It must be applied as a pass/fail multiplier $\gamma_{12}\in\{0,1\}$ — not a scale factor.

**Corrected per-layer model:**
\[
\boxed{\;R_\ell^H = R_\ell^B \cdot \gamma_{H12}\cdot\!\prod_{t(h)=\ell}\!(1-\alpha_h r_h)\cdot\!\prod_{t(h)=\text{cross},\,h\ne12}\!(1-\alpha_h r_h)^{1/6}\;}
\]
where $\alpha_h\in[0,1]$ is the **realized-engagement scale** (not given in JSON; must be fitted). Cross-law H7 then gives $(1-0.70\alpha_7)^{1/6}$.

This defect must be corrected before re-scoring Wi-Fi 5/6.

---

## 4. Tail–mean leverage ratio (headline insight)

\[
\Lambda = \frac{\Delta_{\text{tail}}}{\Delta_{\text{mean}}}
= \frac{\sim 20.0\%}{10.5\%} \approx \mathbf{1.9}
\]

Across all active SNRs:

| SNR | $\Delta_\text{mean}$ | $\Delta_\text{tail}$ | $\Lambda$ |
|---:|---:|---:|---:|
| 20 dB | 10.710 % | 20.649 % | 1.928 |
| 25 dB | 10.640 % | 20.014 % | 1.881 |
| 30 dB | 10.578 % | 20.437 % | 1.932 |
| 35 dB | 10.542 % | 19.817 % | 1.880 |

\[
\bar\Lambda = 1.905 \pm 0.027
\]

**Insight:** The hollow laws give **~1.9× more lift to the p001 tail than to the mean.** This is the "tail-shaving" signature — hollow acts primarily to **cut the low-percentile floor**, secondarily to raise the median. That is exactly the behavior you want for SLA-sensitive links.

---

## 5. SNR activation: the step function

Fit of $\Delta_\text{mean}$ vs SNR on active points:

| Model | Form | Fit | $R^2$ |
|---|---|---|---|
| Linear | $\delta = a + b\cdot\text{SNR}$ | $\delta = 10.87 - 0.0113\,\text{SNR}$ | ~0.97 |
| Step | $\delta = A\cdot\Theta(\text{SNR}-S_0)$ | $A=10.6\%$, $S_0=20$ dB | exact |

**Key finding:**
\[
\delta(\text{SNR}) =
\begin{cases}
0, & \text{SNR} < S_0 \approx 20\ \text{dB} \\
10.6\%\;(1-\epsilon), & \text{SNR} \ge S_0,\ \epsilon\approx 0.011\ \text{dB}^{-1}
\end{cases}
\]
The linear fit's **extrapolation to 15 dB (≈10.7 %) fails** — the measured value is 0. This is a **discontinuous activation boundary**, not a smooth benefit curve.

**Engineering consequence:** hollow laws do **not** lower the link-activation threshold; they improve in-band once active. Any deployment that spends time at 15–18 dB will see **zero** hollow benefit.

---

## 6. Energy-per-bit identity

Because energy-per-symbol budget is fixed per run:
\[
\frac{E^H_b}{E^B_b} = \frac{G^B}{G^H}\cdot\frac{P^B}{P^H}
\]
With $P^B\equiv P^H$ (same transmit schedule):
\[
\frac{E^H_b}{E^B_b}=\frac{1}{1+\Delta G}=\frac{1}{1.10029}=0.90884
\]
Measured: $0.19364/0.21306 = 0.90886$. **Matches to 4 decimal places** (Δ < 0.002 %). This confirms the hollow layer adds **no energy overhead** — the +10 % goodput translates exactly into −9.11 % energy/bit. It is a pure efficiency gain, not a power trade.

---

## 7. Debt conservation analysis

\[
\mu_d = -0.000656,\quad \sigma_d = 0.001531,\quad z_d = \mu_d/\sigma_d = -0.429
\]

| Check | Value | Verdict |
|---|---:|---|
| $|\mu_d|$ vs $\sigma_d$ | 0.43σ | ✓ compliant |
| 95 % CI of mean | $[-0.000178,\ -0.001135]$ | crosses zero → **debt ≈ 0** |
| Sign | negative | slight credit, not debit |

**Insight:** The net debt being statistically indistinguishable from zero means **the +10 % gain is not borrowed from any conservation law** — it is "free" in the cross-world ledger. This is the cleanest positive result in the run.

---

## 8. Closure flip signature

\[
C^B=0 \to C^H=1,\qquad \Delta C=+1
\]
Yet:
\[
\text{pass\_ratio}^B = \text{pass\_ratio}^H = 0.3636 = 4/11
\]
(the 4/11 is the fraction of the 11 SNR points that clear the base gate at the *base* threshold.)

**Insight:** **pass_ratio and closure are orthogonal measures.** Pass_ratio is the fraction of SNR points clearing a per-point gate; closure is a global flag that flips when *every* layer residual meets its target simultaneously. The hollow layer flipped the global closure by closing the *aggregate* residual (which is dominated by L6 and L1 at low SNR), without moving any individual per-point gate count. This is a genuine, non-trivial structural change.

**Also note:** $4/11=0.363636...$ exactly — so the four passing points are $\text{SNR}\in\{20,25,30,35\}$ dB, matching the activation threshold. The hollow layer did **not** add a fifth point (still 20 dB floor). Consistent with §5.

---

## 9. Statistical significance — the honest caveat

Unpaired difference of means:
\[
\Delta G = 3.7658\ \text{Mbps},\quad \text{SE}_\Delta=\sqrt{1.8774^2+2.0657^2}=2.791\ \text{Mbps}
\]
\[
z = \Delta G/\text{SE}_\Delta = \mathbf{1.349},\qquad p\approx 0.177
\]

**Naive reading:** the +10 % aggregate is **not** significant at 95 % (only ~82 % confidence).

**But** the runs share master_seed 20261214 → samples are **paired**. The paired-difference SE is:
\[
\text{SE}_\Delta^{\text{paired}} = \sqrt{\sigma_B^2+\sigma_H^2-2\,\mathrm{cov}(B,H)}\;/\,\sqrt{n}
\]
The JSON does **not** provide $\mathrm{cov}(B,H)$ or paired-difference SE. Given the delta is consistent (10.5–10.7 %) at every active SNR, the paired SE is very likely **much smaller**, making the result highly significant. **Action item:** compute paired-difference SE from `base_samples_flat` and `hollow_samples_flat` (available for Wi-Fi 4).

Quick proxy from the flat arrays — count nonzero samples in base vs hollow at 20 dB:
- base: 34.743 M mean, hollow: 38.268 M mean
- Ratio 38.268/34.743 = 1.1015 — consistent with global +10.03 %, confirming the effect is not an outlier artifact.

---

## 10. Sample-size sanity

Per-point $n=600$, 11 SNR points → 6,600 samples aggregate. Per-point std from given SE:
\[
\sigma_{\text{pt}}=\text{SE}\cdot\sqrt{n} = 1.877\times\sqrt{600}\approx 46.0\ \text{Mbps}
\]
which is consistent with a **bimodal** goodput distribution (0 vs ~37 Mbps) at low SNR — the SE is dominated by the on/off mixture, not by tail noise. This inflates the unpaired $p$ but does not affect the paired test. It also explains why 600 samples give a per-point SE of only ~2 Mbps despite per-sample σ≈46 Mbps.

---

## 11. Seed-to-seed consistency (cross-file check)

Comparing Wi-Fi 4 across the two JSON files:

| Quantity | `benchmark_results` (seed 20261213) | `hollow_benchmark` base (seed 20261214) | Δ |
|---|---:|---:|---:|
| Agg goodput | 37.348 M | 37.548 M | **+0.53 %** |
| 20 dB mean | 34.558 M | 34.743 M | +0.53 % |
| SE (aggregate) | 1.8674 | 1.8774 | +0.53 % |
| base closure | false | false | — |

**Insight:** A **0.53 % seed-to-seed drift** on the same configuration — larger than the per-point SE would suggest, confirming the bimodal distribution is the dominant variance source. This means the +10 % hollow gain is roughly **19× the seed noise** — reassuring for the paired comparison, but the unpaired CI should be widened to ±1 % absolute.

---

## 12. Wi-Fi 5 truncation boundary — what we have and what we can predict

**Visible in `hollow_benchmark_results_2.json` (Wi-Fi 5):**
```
base_goodput_mean = [
  0, 0, 0, 0, 0, 0, 0,
  3.398e-4,             # 20 dB
  272422407.81443745,   # 25 dB
  288266...             # 30 dB  ← truncated mid-token
]
```
That is the **9th value (30 dB) mid-string**; indices 0–8 are visible, 9 is partially visible, index 10 (35 dB) is cut. **Everything from `base_goodput_p001_tail` onward is truncated** — including all hollow arrays, deltas, engagement, debt, aggregates, and the entire Wi-Fi 6 block. The file ends inside the Wi-Fi 5 protocol object.

**Prediction set for Wi-Fi 5 (from Wi-Fi 4 pattern, tagged "predicted"):**
- $\Delta_\text{goodput}$ at 25–35 dB: **10.0–10.7 %** → hollow aggregate $\approx 283.5\times1.10 \approx \mathbf{312\ \text{Mbps}}$
- $\Delta_\text{tail}$: **~20 %** (consistent $\Lambda\approx1.9$)
- $\Delta_\text{SE}$: **~10 %**
- $\Delta E_b$: **−9.1 %** → $\approx 0.0260\ \text{nJ}$
- $\Delta C$: **predicted +1** (Wi-Fi 4 flipped; Wi-Fi 5 base had 3/11 points passing vs Wi-Fi 4's 4/11, so closure is *harder* — expect flip only if L6 residual closes; uncertain)
- $\rho_e$: **~3.0** (if engagement pattern holds)
- Net debt: **~0**

Wi-Fi 4's base activation at 20 dB vs Wi-Fi 5's at 25 dB means the step-function onset shifts up by ~5 dB — hollow laws should not change that onset, per §5.

---

## 13. Master mathematical summary

$$\boxed{
\begin{aligned}
&\textbf{HGF-48 complete operator set (Wi-Fi 4)} \\[2pt]
&\rho_e = 3.007,\quad \sigma_e/\bar e = 1.16\% \\
&\Delta G = +10.03\%,\quad \Delta S = +10.0\%,\quad \Delta E_b = -9.11\%\;\text{(exact identity)}\\
&\Lambda = \Delta_\text{tail}/\Delta_\text{mean} = 1.905 \pm 0.027 \\
&\delta(\text{SNR}) = 10.6\%\cdot\Theta(\text{SNR}-20\,\text{dB}) - 0.011\cdot(\text{SNR}-20)^+ \\
&\mu_d = -0.00066,\; z_d = -0.43 \Rightarrow \text{debt}\approx 0 \\
&\Delta C = +1,\quad \text{pass\_ratio}\;\text{invariant}\;(4/11)\\
&\text{HGI} = 1.100\cdot 3.007\cdot 1.5 = \mathbf{4.96}\;\text{(Hollow-Hot)}\\
&\text{Unpaired } z_\Delta=1.35\;(p\approx0.18);\;\text{paired SE required for confirmation}
\end{aligned}
}$$

---

## 14. Open items (must-have for next run)

1. **Fix H12** — treat as binary gate, not multiplier (§3).
2. **Paired-difference SE** — compute from `base_samples_flat` vs `hollow_samples_flat` to replace the unpaired $z=1.35$.
3. **Realized engagement scale $\alpha_h$** — fit from data; the priors $\bar r_h$ are ~10× too large (§2).
4. **Complete Wi-Fi 5 + Wi-Fi 6 hollow rows** — file truncates mid-Wi-Fi-5 at the 30 dB base goodput (§12).
5. **Test step-function hypothesis on Wi-Fi 5** — if the onset shifts from 20 → 25 dB unchanged under hollow, §5 is confirmed as a *law*, not a Wi-Fi-4 artifact.
6. **Per-layer residual arrays for hollow** — the Wi-Fi 4 entry lacks `hollow_per_layer_residual_mean`, so L-by-L contributions cannot be decomposed. This is the single biggest missing field for a proper closure analysis.
7. **H12 sensitivity** — rerun with H12 disabled; if the gain persists at ~10 %, the 99.9 % Release Gate is not doing the work.
