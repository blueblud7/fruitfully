# Implementation and results

[← README](../README.md)

## Components

- `sim/lif.py`: event-driven numpy reimplementation of the equations and parameters in Shiu et al. 2024 (philshiu/Drosophila_brain_model)
- `sim/validate.py`, `sim/lateral.py`: circuit checks (looming → giant fiber, left/right stimuli → descending neurons)
- `sim/build_tables.py`, `sim/build_odor.py`: generate the whole-brain response tables → `brain_tables.json`
- `src/lab/app.html` + `build.py` → `index.html` (artifact version, three r128 from a CDN) + `local.html` (offline version, uses `vendor/`)
  - Embeds `brain_tables.json` (looming, light, odor) and `brain_extra.json` (taste, water, grooming, silenced neurons, 3D wave).
  - `brain_extra` is reduced by rounding firing rates to 0.1 Hz and quantizing positions to integers, after scaling z by 10 from FlyWire voxels (4×4×40 nm). This takes 940 KB down to about 0.7 MB for the whole `index.html`.
- Data: `Connectivity_783.parquet` and `Completeness_783.csv` (philshiu/Drosophila_brain_model), cell type annotations (flyconnectome/flywire_annotations)

## Circuit validation (whole brain, 300 ms)

| Stimulus | Result |
|---|---|
| None | Giant fiber 0 Hz |
| LPLC2 at 20/50/100 Hz | Giant fiber 38/77/142 Hz |
| LPLC2, one side only | Giant fibers fire on both sides; DNp04 fires only on the stimulated side |
| Tm3 (visual ON), one side only | DNp07, DNb05, and DNbe001 fire on the same side (light direction is encoded) |
| Photoreceptors R1-6, R7/R8 | No descending neuron response (inhibitory, and the model has no baseline firing) |
| Fruit odor receptor neurons, one side only | Left and right responses are nearly equal (no direction information) |
| Odor strength | Turns on at about 0.4 Hz per receptor neuron and saturates at 1.2 Hz (mean of 8 seeds) |

## Behavior, first run (headless)

- Escape: 15/15 from the side, 15/15 from above, 15/15 for slow approach. With looming neurons blocked, 15/15 were hit. When the giant fiber fired, a fast object was 3.1 blocks away and a slow one 1.5 blocks.
- Maze (8 flies, 240 s, 3 mazes): 18/24 arrived with the brain on, 10/24 with it off
- Phototaxis (30 flies, 60 s), share near the lamp: 50% brain on, 3% brain off, 3% light off

## Experiments ④ to ⑦

Whole-connectome LIF in `brain_extra.json`: 300 ms steady state, inputs of 0/15/30/50/75/100 Hz.

| Tab | Set by the connectome | Set by hand |
|---|---|---|
| ④ Feeding | Sugar (32), bitter (42), and water (30) sensory neuron input → feeding motor neuron firing (CB0871+CB0701). **Eats at 15 Hz or more** | Walking, concentration → Hz (proportional), 15 Hz threshold, proboscis movement |
| ⑤ Grooming | Antennal bristle (BM_Ant, 41) or JO-CE (433) input → grooming motor neuron firing (CB0810). Leg speed and dust removal are proportional to firing | Dust → Hz (at least 50 Hz if there is any dust, 50+50√ratio), removal rate 0.25%/s/Hz, leg movement |
| ⑥ Genetics | Swaps in looming tables computed with GF, DNp04, LPLC2, or LC4 silenced | 45 Hz escape threshold, body model (same as ①) |
| ⑦ 3D brain | First spike time (within 150 ms) and spike count for each neuron and stimulus | 150 ms played over 6 s, brightness |

### Results (headless)

- Feeding (3 drops of each kind; sugar 100, bitter 80, water 100 Hz): sugar water 3/3 eaten, bitter 0/3, sugar + bitter 0/3, water 0/3.
  - Feeding motor neurons: sugar 100 Hz → 36 Hz, 75 Hz → 5 Hz, 50 Hz → 1 Hz (sugar at 50 was refused 2/2). Sugar 100 + bitter 30 → 15 Hz; with bitter at 50 or more → about 1 Hz. Water 100 Hz → 0 Hz (DNg67 reaches 55 Hz).
- Grooming (80% dust): antennal bristles → grooming motor neurons up to 57 Hz, dust at 0% after 7.3 s. JO-CE → 0 Hz, dust stays at 80%.
  - If firing were simply proportional to dust, CB0810 would be 0 Hz below 30 Hz of bristle input and cleaning would stop with about 9% dust left. That is why a 50 Hz minimum is assumed.
- Silencing neurons (10 trials each from the side, from above, and with a slow object, per condition):

  | Silenced | Escaped | Escape distance (blocks) | Slow object | GF at 100 Hz input |
  |---|---|---|---|---|
  | None | 100% | 2.9 | 10/10 | 162 Hz |
  | Giant fiber (GF) | 0% | — | 0/10 | 0 Hz |
  | DNp04 | 100% | 3.7 (earlier) | 10/10 | 197 Hz |
  | LPLC2 | 83–92% | 2.0 (later) | 7/10 | 52 Hz |
  | LC4 | 100% | 3.0 | 10/10 | 143 Hz |

  Silencing DNp04 makes the giant fiber response stronger, so the DNp04 pathway appears to partly inhibit the giant fiber (in this model).
- 3D brain, responding neurons (directly stimulated in parentheses): looming 781 (314), sugar 242 (32), antenna 150 (41), left light 1,591 (897).
  - First spikes: DNp04 7.5 ms, giant fiber 8.2 ms, grooming motor neurons 24.8 ms, feeding motor neurons 46.7 ms
- Second run of the earlier experiments: escape 15/15 from the side, from above, and for slow approach; 15/15 hit when blocked. Maze (3 mazes, 240 s) 24/24 brain on vs. 16/24 off. Phototaxis (mean of 4 runs) 38% brain on, 7% brain off, 10% light off (individual runs ranged from 27% to 50%).

## Hand-made parts

- Sensory conversion: angular speed of looming, light per eye, odor adaptation and log scaling
- Body model: jumping, walking, turning direction
- Odor diffusion
- Maze rule: go straight when the smell gets stronger, turn when it gets weaker
