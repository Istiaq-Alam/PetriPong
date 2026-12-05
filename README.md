# PetriPong

*A dish of 64 spiking neurons learns to play Pong.*

Every hit earns a calm, steady beat; every miss earns a burst of random noise. Synapses that led to calm are strengthened, those that led to noise are weakened.

Live page: https://claude.ai/artifact/UgaASFGVvxxYuF8ZiTm6iL

---

## 1. What this project is

Two source files, no build step, no dependencies, no `package.json` (this README is the third file):

- **`index.html`** — the entire program. ~200 lines of CSS + markup and one `<script>` containing the whole simulation. Open it directly in a browser; no server needed.
- **`overvie.md`** — the experiment log: what was tried, what plateaued, which variant won.

The page shows three canvases:

| Canvas | Shows |
|---|---|
| `#g` | the Pong court (paddle, ball, feedback overlay) |
| `#d` | the dish — 64 neurons firing, with two motor-rate bars below |
| `#c` | rolling return rate over the last 40 trials |

Controls: speed 1×/12×/60×, a **plasticity on** checkbox, and **New culture**.

**What it actually is:** a one-file spiking neural network learning a 1-D control task by reward-modulated Hebbian plasticity. Pong is the excuse; the only thing in the culture's world is the ball's vertical offset from the paddle.

---

## 2. How it is built

### Three layers

**Layer 1 — the core** (`// CORE` … `// END CORE`). Pure JavaScript, zero DOM references. Four things: constants, `Culture`, `Game`, `Sim`. These markers are load-bearing: they exist so the learning logic can be extracted and run headlessly in Node.

**Layer 2 — the renderer** (`draw()`). Reads state and paints the three canvases. It never writes simulation state except clearing the `fr` fire counters it uses for the glow.

**Layer 3 — the driver** (`frame()`). One `requestAnimationFrame` loop that runs `speed` simulation steps per painted frame. That is what the 12×/60× buttons control: steps-per-frame, so simulation speed is decoupled from wall-clock time.

### The neuron model (`Culture.step`)

64 leaky integrate-and-fire neurons with random wiring:

```js
c.v[i] = c.v[i] * 0.9 + I;                   // leak 0.9 → ~10-step memory
if (c.v[i] > 1) { c.v[i] = 0; ns[i] = 1; }   // threshold 1, hard reset
```

Each neuron sums three inputs:

- **sensory drive** `dr[i]`, from the 10-channel input mapping
- **recurrent input** from 6 random partners: `+0.12` if excitatory, `−0.25` if inhibitory (20% of neurons are inhibitory, fixed at construction)
- **noise**, `(R() − 0.5) * 2 * nz` — this is the exploration knob

Then 12 output neurons (two groups of 6) read out the 64 with learned weights `W`, with **mutual inhibition** between the groups:

```js
let I = -1.6 * c.r[1 - g];   // each group suppresses the other → winner-take-all
```

The action is the rate difference between the two groups:

```js
return clamp((c.r[0] - c.r[1]) / 0.07, -1, 1);
```

which becomes paddle velocity `vel * 4` px/step. Positive is down, since canvas y grows downward, so:

- **group 0 (▼) pushes the paddle down**
- **group 1 (▲) pushes the paddle up**

The wiring is frozen: the 6 random partners and the sensor mapping never change. **Only the 768 readout weights `W` learn.** That is why learning is stable and fast — it is a fixed random reservoir with a trained readout, not a fully trained RNN.

### The task plumbing

**Observation** — 10 Gaussian RBFs over the ball's vertical offset from the paddle, centered at `(k − 4.5) * 44` px with σ = 22. That is a smooth "which lane is the ball in" code spanning ±198 px of a 360 px court:

```js
gs.push(Math.exp(-(((d - (k - 4.5) * 44) / 22) ** 2)))
```

Only `ball_y − paddle_y` is encoded. **No horizontal position, no ball velocity.** The task therefore reduces to a pure pursuit controller: move toward the sign of the offset. This is a large part of why it learns inside 500 balls, and it is the reason it learns to chase rather than intercept.

**Feedback protocol** — a terminal event opens a window in which the paddle stops receiving input (`gs = null`, so `dr` is all zeros) and the culture is stimulated on its own:

- **hit → 40 steps of "calm beat":** `I += 0.5` on the first of every 4 internal steps — a synchronized pulse driving the whole dish.
- **miss → 60 steps of noise:** `nz = 0.6`, and the ball parks.

Hits keep serving; misses reset the serve. During a miss the game is paused (`frozen`); on a hit the paddle coasts on noise-driven output while the beat plays.

---

## 3. The learning rule, in RL vocabulary

This is genuinely reinforcement learning, just not gradient-based RL.

| RL concept | Where it lives in PetriPong |
|---|---|
| Environment | `Game` — ball physics, wall bounce, paddle collision, speed-up per hit |
| State | 10 RBF features of `ball_y − paddle_y` |
| Action | `clamp((r₀ − r₁)/0.07, −1, 1)` → paddle velocity |
| Policy | stochastic spiking readout; parameters are `W` (64 × 12 = 768 numbers) |
| Reward | `+1` on a hit; `−(0.4 + 0.6·min(1, missDist/150))` on a miss — graded by how far it missed |
| Episode | one ball, ~150 control steps |
| Exploration | membrane noise `0.03 + 0.06·missEMA` |
| Credit assignment | eligibility trace `e`, decay `0.9975` per internal step (~400 steps; 4 internal per control step) |
| Update | `Δw = η · a · e`, with `a = 0.3r` if `r > 0`, else `a = r` |
| Regularizer | homeostatic row/column weight normalization |

The core rule is three-factor Hebbian:

```js
c.e[j*NO + m] += c.x[j]                            // when output m spikes: trace = presynaptic activity
c.W[k] = clamp(c.W[k] + ETA * a * c.e[k], 0, .6)   // trace × reward
```

**Which synapses were active just before the outcome, times whether the outcome was good.** This is the standard reward-modulated STDP scheme used in neuromorphic RL.

Three deliberate design choices that are really RL ideas:

1. **Asymmetric reward.** `a = 0.3r` on gains, full `r` on losses. A miss teaches roughly 3× harder than a hit of the same magnitude.
2. **Homeostatic normalization** in `learn()` — every neuron's outgoing weight mass is pulled toward 1.2, every output's incoming mass toward 6.4, both with fractional exponents. This acts as a **trust region**: it stops the winning group from saturating at the `0.6` clamp and killing exploration. Remove it and the policy collapses.
3. **`c.e.fill(0)` after every ball** in `Sim.step`. Credit assignment is deliberately confined to a single episode. No cross-ball traces, no replay.

### What it is not

- **No value function and no baseline.** Raw reward is applied directly, so gradient variance is high — hence the occasional culture that stalls.
- **No discounting or bootstrapping.** It is not TD; it is closer to a contextual bandit with within-episode eligibility traces.
- **All weights are non-negative** (`clamp(…, 0, .6)`). The sign of the action comes purely from *which group fires more*, never from an inhibitory readout. The learnable policy class is therefore monotone steering — exactly what Pong needs, and a real limitation on a task that requires "go left when the ball is on the right".
- **Variance across cultures is large.** That is a property of random wiring, not a bug.

---

## 4. How to use it for reinforcement learning

### Level 0 — just run it

Open `index.html`, click **60×**, and watch the chart. A fresh culture starts near 25% (what a motionless paddle returns); most clear 80% by ball 500. Toggle **plasticity off** to see the control flatline — that ablation is the most important experiment in the file.

### Level 1 — measure it, don't eyeball it

The `// CORE` markers make a headless harness trivial:

```bash
{ sed -n '/const clamp = (x, a, b)/,/\/\/ END CORE/p' index.html; cat harness.js; } | node -
```

with a harness such as:

```js
function trial(learn) {
  const s = new Sim(); s.learn = learn;      // Sim is pure — no DOM needed
  let n = 50, out = [], budget = 0;
  while (s.hist.length < 600 && budget++ < 600000) {
    s.step();
    if (s.hist.length >= n) { out.push(Math.round(s.roll.at(-1) * 100)); n += 50; }
  }
  return out;
}
```

**Reference measurements** — return rate per 50 balls, 600 balls each:

```
plastic culture 1:  13 40 45 38 57 55 57 40 33 45 75 45    ← plateaus ~45%
plastic culture 2:  28 30 65 68 83 90 85 100 100 100 93 90
plastic culture 3:  23 40 38 55 78 83 78 100 100 100 90 100
CONTROL (frozen):   28 20 20 30 15 13 33 23 35 23 23 20    ← never improves
```

Which matches the log: a ~25% floor, most cultures past 80%, a minority stuck at 40–50%.

Learning-rate sensitivity, 4 fresh cultures each, measured at ball 600:

```
ETA = 1.5e-5  →   65  13  40  75    (too slow, huge spread)
ETA = 1.5e-4  →   45  90 100        (default; from the run above)
ETA = 1.5e-3  →   33 100 100  80    (faster, but one collapse)
```

The learning rate trades plateau risk against speed. **Never conclude anything from a single culture.**

### Level 2 — the knobs, in the order that matters

| Change | Where | What it tests |
|---|---|---|
| Reward baseline | `Sim.step`, subtract a running mean of `r` before `c.learn` | **Highest-value upgrade** — variance reduction; this is the missing critic |
| Observation | `gs` construction | Add `g.vy` channels → interception instead of pursuit |
| Exploration schedule | `nz` in `Sim.step` | Constant vs. miss-adaptive vs. annealing |
| Credit horizon | `c.e.fill(0)` and the `0.9975` decay | Multi-ball credit assignment |
| Reward shape | `r = hit ? 1 : -(…)` | Accuracy bonus for centered hits; loss scaling |
| Policy class | `clamp((r[0] - r[1])/.07)` | Hard argmax (discrete) vs. soft rate difference (continuous) |
| Normalization strength | exponents in `learn()` | Whether homeostasis is a trust region or a ceiling |

A baseline is a three-line diff and the one to do first:

```js
// in Sim.prototype.step, before c.learn(r):
s.rmean = (s.rmean || 0) * .99 + .01 * r;
if (s.learn) c.learn(r - s.rmean);
```

### Level 3 — report honestly

The protocol that makes results trustworthy: **N = 10 fresh cultures, report mean and spread of the final 40-ball return rate at ball 500, always alongside the frozen control.** The `roll` array already provides the metric.

### Pitfalls

- One culture proves nothing — the observed range is 13–100%.
- The reservoir is frozen, so you are only ever tuning 768 readout numbers.
- `c.b = -.5` in the `Culture` constructor is dead code.
- The culture only ever sees vertical offset, so "gets better at Pong" here means "learns a proportional controller", not "learns to intercept".
- The page itself has not been verified in a browser; only the learning core has been exercised headlessly in Node. Drawing, dark mode and the speed buttons are unverified visually.
