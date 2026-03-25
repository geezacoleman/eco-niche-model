# Weed Niche Convergence Simulator

An interactive teaching tool that demonstrates how weed control practices drive weed populations toward the ecological niche of the crop through selection pressure, and how integrated weed management (IWM) can disrupt that convergence.

**[Live demo](https://geezacoleman.github.io/eco-niche-model/)**

<img width="1467" height="1007" alt="image" src="https://github.com/user-attachments/assets/3f28144b-01e2-4033-a00f-51cbdeeec550" />

## Background

Weed control acts as an evolutionary filter. Whether through herbicides, tillage, mowing, or computer vision-based detection, any control method that removes weeds while preserving the crop creates selection pressure toward the crop's phenotype. Over generations, surviving weed populations can shift their trait distributions to more closely resemble the crop - a process related to [Vavilovian mimicry](https://en.wikipedia.org/wiki/Vavilovian_mimicry).

This simulator models that process as two opposing forces:

- **Weed control selection**: probabilistic removal where distance from the crop niche increases kill probability
- **Weed fitness (stabilising selection)**: reproductive penalty for deviating from the weed's own ecological optimum

The balance between these forces determines whether convergence is complete, partial, or minimal.

## Features

- **Species presets** with ecologically grounded parameters for *Lolium rigidum* (resistant and susceptible), *Amaranthus palmeri*, *Avena fatua*, and *Raphanus raphanistrum*
- **Adjustable parameters**: niche separation, selection pressure, weed fitness cost, mutation rate, population size
- **IWM toggle**: switch mid-simulation to see how rotating the selection ellipse (golden angle) disrupts directional convergence
- **Real-time tracking**: niche overlap %, centroid distance, survival rate, and a convergence-over-time chart
- **Probabilistic selection**: sigmoid survival function (not a hard threshold) so some distant weeds survive by chance
- **Fitness-weighted reproduction**: roulette wheel parent selection penalises individuals that deviate from the weed optimum

## How to use

1. Pick a species preset or set custom parameters
2. Click **Run** to watch the simulation, or **Step** to advance one generation at a time
3. Toggle **IWM** on or off at any point during the simulation
4. Try different combinations:
   - Resistant ryegrass with low fitness cost: rapid convergence
   - Wild radish with high fitness cost: population barely shifts
   - Palmer amaranth with high mutation: fast exploration of trait space
   - Any preset + IWM mid-run: convergence disrupted

## Deployment

Single static HTML file. No build step, no dependencies beyond D3.js (loaded from CDN).

```bash
git clone https://github.com/geezacoleman/weed-niche-simulator.git
cd weed-niche-simulator
# open index.html in a browser, or deploy to GitHub Pages
```

For GitHub Pages: Settings > Pages > Source: Deploy from branch > `main` / `root`.

## Technical details

- Pure HTML/CSS/JS, single file
- [D3.js v7](https://d3js.org/) for all visualisation
- Multivariate normal sampling via Cholesky decomposition
- 95% confidence ellipses from eigendecomposition of sample covariance
- Mahalanobis distance for selection probability
- Golden angle (2.399 rad) rotation for IWM ellipse diversity

## Related work

- [OpenWeedLocator (OWL)](https://github.com/geezacoleman/OpenWeedLocator) - open-source weed detection for site-specific control
- Coleman et al. (2023) - AI-driven crop mimicry hypothesis

## License

MIT
