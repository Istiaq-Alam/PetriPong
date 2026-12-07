# PetriPong

*Two dishes of 64 spiking neurons learn to play Pong against each other.*

![A dish of 64 neurons drawn as a network, with one lit green signal path through it, beside the title "A dish of 64 neurons learns to play Pong"](assets/og-image.png)

Every hit earns a calm, steady beat; every miss earns a burst of random noise.
Synapses that led to calm are strengthened, those that led to noise are weakened.
In the two-dish mode there are two of these cultures, one behind each paddle, and
they are trained at the same time in the same court.


- Live page: https://istiaq-alam.github.io/PetriPong/ 
- Report: [`docs/PetriPong-Report.pdf`](docs/PetriPong-Report.pdf)
     
---

## 1. What this project is

No build step, no dependencies, no `package.json`:

- **`index.html`** — the entire program. Markup, ~860 lines of CSS, one
  `<script>` holding the simulation core and one holding the interface. Open it
  directly in a browser; no server needed.
- **`DESIGN.md`** — the design system the page is actually built from: tokens,
  layout, components, canvas rules, what the two modes look like.
- **`overvie.md`** — the experiment log: what was tried, what plateaued, which
  variant won.

The page has two views, switched by the **Mode** segment in the toolbar:

| Mode | Court | Dishes | What is learning |
|---|---|---|---|
| **One dish** | `#g` | `#d` | one culture plays both ends |
| **Two dishes** | `#g2` | `#dl`, `#dr` | two independent cultures, one per paddle |

Both views share the same controls, the same spacing buttons, the same sound
switch and the same synapse ledger. Switching mode is a view change, not a
reset: every culture keeps its weights, its history and its score.

**What it actually is:** a one-file spiking neural network learning a 1-D control
task by reward-modulated Hebbian plasticity. Pong is the excuse; the only thing
in a culture's world is the ball's vertical offset from its own paddle. The duel
mode is the same experiment run twice, side by side, so the variance between two
random cultures becomes something you can watch instead of something you have to
average over.

---

## 2. How it is built

### Four layers

**Layer 1 — the core** (`// CORE` … `// END CORE`). Pure JavaScript, zero DOM
references. Four things: constants, `Culture`, `Game`, `Sim`. These markers are
load-bearing: they exist so the learning logic can be extracted and run
headlessly in Node. The core is single-paddle and it is deliberately unchanged
by the duel mode.

**Layer 2 — the duel layer** (`duelStep()`, in the interface script). The core's
`Sim` knows about one paddle, so the two-paddle physics lives here instead of in
the core: two paddles, one ball, both cultures acting every step, a net down the
middle, and a score. Each side is a small `Side` object — its culture, its
history, its own point total, its own pinned cell. In one-dish mode the `Side`
borrows the core's arrays; in two-dish mode each `Side` owns a culture.

**Layer 3 — the renderer** (`draw()`). Reads state and paints whichever canvases
the current mode shows. It never writes simulation state except clearing the
`fr` fire counters it uses for the glow.

**Layer 4 — the driver** (`frame()`). One `requestAnimationFrame` loop that runs
`speed` simulation steps per painted frame — `sim.step()` in one-dish mode,
`duelStep()` in two-dish mode. That is what the 12×/60× buttons control:
steps-per-frame, so simulation speed is decoupled from wall-clock time.

### The neuron model (`Culture.step`)

64 leaky integrate-and-fire neurons with random wiring:

```js
c.v[i] = c.v[i] * 0.9 + I;                   // leak 0.9 → ~10-step memory
if (c.v[i] > 1) { c.v[i] = 0; ns[i] = 1; }   // threshold 1, hard reset
```

Each neuron sums three inputs:

- **sensory drive** `dr[i]`, from the 10-channel input mapping
- **recurrent input** from 6 random partners: `+0.12` if excitatory, `−0.25` if
  inhibitory (20% of neurons are inhibitory, fixed at construction)
- **noise**, `(R() − 0.5) * 2 * nz` — this is the exploration knob

Then 12 output neurons (two groups of 6) read out the 64 with learned weights
`W`, with **mutual inhibition** between the groups:

```js
let I = -1.6 * c.r[1 - g];   // each group suppresses the other → winner-take-all
```

The action is the rate difference between the two groups:

```js
return clamp((c.r[0] - c.r[1]) / 0.07, -1, 1);
```

which becomes paddle velocity `vel * 4` px/step. Positive is down, since canvas y
grows downward, so:

- **group 0 (▼) pushes the paddle down**
- **group 1 (▲) pushes the paddle up**

The wiring is frozen: the 6 random partners and the sensor mapping never change.
**Only the 768 readout weights `W` learn.** That is why learning is stable and
fast — it is a fixed random reservoir with a trained readout, not a fully trained
RNN. And it is why two dishes can be trained at once for the price of one: 1536
numbers total, no shared state, no batched gradient anywhere.

### The task plumbing

**Observation** — 10 Gaussian RBFs over the ball's vertical offset from the
paddle, centered at `(k − 4.5) * 44` px with σ = 22. That is a smooth "which
lane is the ball in" code spanning ±198 px of a 360 px court:

```js
gs.push(Math.exp(-(((d - (k - 4.5) * 44) / 22) ** 2)))
```

Only `ball_y − paddle_y` is encoded. **No horizontal position, no ball velocity.**
The task therefore reduces to a pure pursuit controller: move toward the sign of
the offset. This is a large part of why it learns inside 500 balls, and it is the
reason it learns to chase rather than intercept. The duel uses the identical ten
channels, so a dish never knows whether a court has one paddle or two.

**Feedback protocol** — a terminal event opens a window in which the paddle stops
receiving input (`gs = null`, so `dr` is all zeros) and the culture is stimulated
on its own:

- **hit → 40 steps of "calm beat":** `I += 0.5` on the first of every 4 internal
  steps — a synchronized pulse driving the whole dish.
- **miss → 60 steps of noise:** `nz = 0.6`, and the ball parks.

Hits keep serving; misses reset the serve. During a miss the game is paused
(`frozen`); on a hit the paddle coasts on noise-driven output while the beat
plays.

---

## 3. The learning rule, in RL vocabulary

This is genuinely reinforcement learning, just not gradient-based RL.

| RL concept | Where it lives in PetriPong |
|---|---|
| Environment | `Game` (one dish) or `duelStep` (two dishes) — ball physics, wall bounce, paddle collision, speed-up per hit |
| State | 10 RBF features of `ball_y − paddle_y`, per paddle |
| Action | `clamp((r₀ − r₁)/0.07, −1, 1)` → paddle velocity |
| Policy | stochastic spiking readout; parameters are `W` (64 × 12 = 768 numbers per dish) |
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

**Which synapses were active just before the outcome, times whether the outcome
was good.** This is the standard reward-modulated STDP scheme used in
neuromorphic RL.

Three deliberate design choices that are really RL ideas:

1. **Asymmetric reward.** `a = 0.3r` on gains, full `r` on losses. A miss teaches
   roughly 3× harder than a hit of the same magnitude.
2. **Homeostatic normalization** in `learn()` — every neuron's outgoing weight
   mass is pulled toward 1.2, every output's incoming mass toward 6.4, both with
   fractional exponents. This acts as a **trust region**: it stops the winning
   group from saturating at the `0.6` clamp and killing exploration. Remove it
   and the policy collapses.
3. **`c.e.fill(0)` after every ball.** Credit assignment is deliberately confined
   to a single episode. No cross-ball traces, no replay. In the duel each dish
   clears its own traces on its own trial boundary, so the two cultures never
   share an update — which is the whole point of running them side by side.

### What it is not

- **No value function and no baseline.** Raw reward is applied directly, so
  gradient variance is high — hence the occasional culture that stalls.
- **No discounting or bootstrapping.** It is not TD; it is closer to a contextual
  bandit with within-episode eligibility traces.
- **All weights are non-negative** (`clamp(…, 0, .6)`). The sign of the action
  comes purely from *which group fires more*, never from an inhibitory readout.
  The learnable policy class is therefore monotone steering — exactly what Pong
  needs, and a real limitation on a task that requires "go left when the ball is
  on the right".
- **Variance across cultures is large.** That is a property of random wiring, not
  a bug, and the duel makes it visible rather than averageable.

---

## 4. Two dishes, one court

The two-dish view runs the same experiment twice and puts a scoreboard on it.

- **Two cultures, no sharing.** `#dl` and `#dr` each own a `Culture` with its own
  random reservoir, its own readout, its own eligibility traces and its own
  feedback window. Nothing is copied between them at reset, so a match is two
  independent draws from the same distribution.
- **Both act every step.** The ball's offset from the *left* paddle is fed to the
  left dish and the offset from the *right* paddle to the right dish, in the same
  step, before the ball moves. One ball, two controllers, no hidden coupling.
- **Points are conceded, not scored.** `dl.pts` counts balls the *left* paddle let
  past, so it is the right dish's point. Each dish card carries its own score
  block at the foot; the match card repeats both numbers in the head and adds a
  verdict in words: `level`, `left ahead by 3`, `right ahead by 1`.
- **A match is a race to 3, 5 or 10 — your call.** The toolbar carries a `Match`
  switch for the length; at 3 a match is a sprint, at 10 it is a real test of
  drift. Lowering the length below the score on court closes the current match at
  once, and a tie is left to the next ball. When a side reaches the length the
  scores go back to 0 and play continues without a pause; the record strip under
  the court keeps what the reset takes away — `Matches` won and `Balls` won, both
  `left – right`, both cumulative. Best rally is a running maximum across every
  match, so it can outlive the match it was set in. **Reset record** clears the
  cumulative results without replacing either dish; **New culture** also clears
  the record because that is the control that replaces both dishes.
- **The record survives a reload.** Match wins, balls won, the chosen length,
  the last eight match margins, speed and paused state are written to
  `localStorage` (throttled during a burst of points, flushed on `pagehide`), so
  a refresh restores the scoreboard and the controls without restoring either
  dish's weights or on-court state. **Reset record** clears the counters, margins
  and best rally without replacing the dishes or changing the current match.
  New matches add a signed margin to the small strip sparkline: left above the
  baseline, right below it.
- **The serve follows the mistake.** After a point the ball parks for 60 frames
  and then serves toward the side that missed it, so a dish that just failed gets
  the first look at the next ball instead of a free point.
- **No steering.** Dragging the court drives the paddle in one-dish mode only.
  In the duel both paddles belong to their cultures, otherwise the score means
  nothing.
- **One chart, two lines.** The shared return-rate chart draws one line per dish
  and labels each line at its own end; there is no legend, because at 320px a
  legend costs more than it explains.

Two consequences worth knowing before you read a scoreboard:

1. **A lopsided score is the expected result, not a bug.** Individual cultures
   differ widely (see the spread below), so in a short match one dish will often
   be much better than the other purely because of its wiring draw. The score is
   a measurement of this pair, not a ranking of the algorithm.
2. **The verdict is not a reward signal.** Neither dish sees the score. Each one
   only ever sees `ball_y − paddle_y` and its own hit or miss. That separation is
   the point: the score is for you, the reward is for the culture.

---

## 5. How to use it for reinforcement learning

### Level 0 — just run it

Open `index.html`, click **60×**, and watch the chart. A fresh culture starts near
25% (what a motionless paddle returns); most clear 80% by ball 500. Toggle
**plasticity off** to see the control flatline — that ablation is the most
important experiment in the file. Switch to **Two dishes** and the same ablation
runs in duplicate: pause plasticity mid-match and both lines flatten while the
score keeps moving on the weight they had already learned.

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

The harness measures one-dish learning, because the core is still single-paddle.
The duel is not reachable from Node: `duelStep()` lives in the interface script
and reads canvases. That is a deliberate trade — the core stays extractable and
the two-paddle physics stays scribbleable — but it means dual-mode numbers have
to be read off the page, not computed.

**Reference measurements** — return rate per 50 balls, 600 balls each:

```
plastic culture 1:  13 40 45 38 57 55 57 40 33 45 75 45    ← plateaus ~45%
plastic culture 2:  28 30 65 68 83 90 85 100 100 100 93 90
plastic culture 3:  23 40 38 55 78 83 78 100 100 100 90 100
CONTROL (frozen):   28 20 20 30 15 13 33 23 35 23 23 20    ← never improves
```

Which matches the log: a ~25% floor, most cultures past 80%, a minority stuck at
40–50%.

Learning-rate sensitivity, 4 fresh cultures each, measured at ball 600:

```
ETA = 1.5e-5  →   65  13  40  75    (too slow, huge spread)
ETA = 1.5e-4  →   45  90 100        (default; from the run above)
ETA = 1.5e-3  →   33 100 100  80    (faster, but one collapse)
```

The learning rate trades plateau risk against speed. **Never conclude anything
from a single culture** — and a duel is two single cultures, not an average.

### Level 2 — the knobs, in the order that matters

| Change | Where | What it tests |
|---|---|---|
| Reward baseline | `Sim.step` / `returned` + `passed`, subtract a running mean of `r` before `cu.learn` | **Highest-value upgrade** — variance reduction; this is the missing critic |
| Observation | `gs` construction | Add `g.vy` channels → interception instead of pursuit |
| Exploration schedule | `nz` in `Sim.step` / `duelStep` | Constant vs. miss-adaptive vs. annealing |
| Credit horizon | `cu.e.fill(0)` and the `0.9975` decay | Multi-ball credit assignment |
| Reward shape | `r = hit ? 1 : -(…)` | Accuracy bonus for centered hits; loss scaling |
| Policy class | `clamp((r[0] - r[1])/.07)` | Hard argmax (discrete) vs. soft rate difference (continuous) |
| Normalization strength | exponents in `learn()` | Whether homeostasis is a trust region or a ceiling |
| Match symmetry | `serveTo` in `passed` | Serve to the loser (current) vs. alternating serve |

A baseline is a three-line diff and the one to do first:

```js
// in Sim.prototype.step, before c.learn(r):
s.rmean = (s.rmean || 0) * .99 + .01 * r;
if (s.learn) c.learn(r - s.rmean);
```

In the duel the same idea goes in `returned()` and `passed()`, once per dish.

### Level 3 — report honestly

The protocol that makes results trustworthy: **N = 10 fresh cultures, report mean
and spread of the final 40-ball return rate at ball 500, always alongside the
frozen control.** The `roll` array already provides the metric. For a duel, run N
fresh *pairs* and report the score spread next to the per-dish return rate — the
score alone tells you which dish won, not whether either dish learned.

### Pitfalls

- One culture proves nothing — the observed range is 13–100%.
- The reservoir is frozen, so you are only ever tuning 768 readout numbers per
  dish.
- `c.b = -.5` in the `Culture` constructor is dead code.
- The culture only ever sees vertical offset, so "gets better at Pong" here means
  "learns a proportional controller", not "learns to intercept".
- A duel score is not evidence: two dishes differ by their random wiring before
  either has learned anything, so a 5–1 match can be decided at construction.
- The page has been exercised in Chromium (Playwright) at 1440, 768 and 390px in
  both modes: mode switching, both canvases, both paddles, points, pinning,
  the ledger's left/right switch, keyboard toggles and no horizontal overflow.
  It has not been reviewed in Firefox or Safari, and no one has watched a full
  600-ball match by eye.
