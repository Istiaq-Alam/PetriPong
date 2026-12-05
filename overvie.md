
All 10 cultures improve over the frozen control (about 24%), but half plateau around 40%. Testing quieter exploration and a learning rate that slows as performance rises.

Variant A is best: 9 of 10 cultures climb past 60% and the mean settles near 92%. Applying it, fixing the motor-bar labels (group 0 pushes the paddle down), and syntax-checking before I publish.

PetriPong is published and the paddle does get better with play. In headless runs, a fresh culture starts at roughly 25–35% of balls returned, which is what a motionless paddle gets. By about 500 balls most cultures reach 80–100%.

Across two batches of 10 fresh cultures, every culture improved. In one batch 9 of 10 got past 60% and in the other 7 of 10 did. A few plateau around 40–50%, and "New culture" gives you another draw. I only tested the learning logic headlessly, not the page itself in a browser.

**How it works**
- **The culture:** 64 spiking neurons with random wiring. The ball's offset from the paddle is fed in as stimulation across 10 channels. Two groups of output neurons compete to push the paddle up or down.
- **A hit:** the culture gets a regular synchronized pulse (the calm beat) and a mild strengthening of the synapses that were active just before.
- **A miss:** it gets a burst of random noise and a stronger weakening of those synapses, larger for bigger misses.
- **After misses:** exploration noise rises, then settles as the return rate improves.
- **The learning rule:** this is my simplification of the "brain cells in a dish" idea, not a model of real neurons. The mapping is mine: noise punishes, the calm beat gently rewards.

**What to watch**
- **Speed:** it starts at 12×. Use 60× to see improvement in under a minute.
- **Plasticity toggle:** "plasticity on" is your control. Turn it off and the return rate stays near 25%.
- **Dish panel:** it shows the neurons firing, with the two output bars below.
- **Chart:** it tracks the rolling return rate.

Live page: https://claude.ai/artifact/UgaASFGVvxxYuF8ZiTm6iL
~