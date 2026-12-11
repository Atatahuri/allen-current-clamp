# Allen current-clamp analysis

How does injected current affect a neuron's firing rate? How well can an Izhikevich model reproduce that relationship?

[Allensdk.ipynb](Allensdk.ipynb) uses public [Allen Cell Types recordings](https://alleninstitute.github.io/AllenSDK/cell_types.html) for specimen 324257146. It filters for Long Square sweeps, plots current and voltage on a shared time axis, and measures current relative to baseline. Sweep 24 gave a measured step of −50 pA.

Use a Python 3.11 notebook kernel with AllenSDK 2.16.2 and run the cells in order. AllenSDK downloads the recordings on first use.

The next experiment is to count spikes during positive current steps, plot firing rate against current, and compare the resulting curve with an Izhikevich simulation.
