# 🪰 Fruit Fly Brain Lab

**Experiment and play with fruit flies driven by the wiring of a real fly brain, right in your browser.**

👉 **Try it: [fruitfly.blueming.net](https://fruitfly.blueming.net)** (nothing to install; the interface is in Korean)

![3D brain with neurons lighting up in response to a stimulus](docs/images/brain-3d.png)

This project simulates the whole fruit fly brain, 138,639 neurons and 15,091,983 connected pairs from the FlyWire connectome (version 783), and records how it responds to each stimulus. Those recorded responses then drive flies in a block world. Whether a fly escapes an approaching object or eats a drop of food depends on the firing rates of specific neurons in the simulation.

## Seven experiments

| Experiment | What you can see |
|---|---|
| ① Escape | Throw an object: the giant fiber neurons fire and the fly jumps |
| ② Maze | Flies find their way by smell; turn the brain off to compare |
| ③ Phototaxis | Flies gather near the light |
| ④ Feeding | Flies drink sugar water and refuse bitter food |
| ⑤ Grooming | Dust on the antennae makes a fly clean itself |
| ⑥ Genetics | Silence specific neurons and watch behavior change |
| ⑦ 3D brain | A stimulus spreading through the whole brain |

## Five games

| | |
|---|---|
| ![Fly swatter game](docs/images/swatter.png)<br>**[Connectome Swatter](https://fruitfly.blueming.net/swatter/)**: approach slowly or the fly escapes | ![Spider game](docs/images/spider.png)<br>**[Spider vs. Fly](https://fruitfly.blueming.net/spider/)**: hunt from the blind spot as a jumping spider |
| ![Pet fly game](docs/images/pet.png)<br>**[Raise a Fly](https://fruitfly.blueming.net/pet/)**: feed it, care for it, and observe its responses | ![Neuron puzzle game](docs/images/hacker.png)<br>**[Neuro Hacker](https://fruitfly.blueming.net/hacker/)**: silence or activate neurons to change behavior |

**[Fly Herding](https://fruitfly.blueming.net/herd/)**: guide a swarm into a bottle with lamps and bait.

## Is the brain really doing this?

These tests compare flies with the brain on and off.

| Test | Brain on | Brain off or blocked |
|---|---|---|
| Avoiding an object (side, top, and slow approach, 15 trials each) | 45/45 escaped | 15/15 hit when looming neurons were blocked |
| Reaching the maze exit (24 flies, measured twice) | 18, then 24 | 10, then 16 |
| Share of flies near the light (measured twice) | 50%, then 38% | 3%, then 7% |

**Some parts are hand-made.** These do not come from brain data:

- converting what the fly sees and smells into neural input
- walking and jumping movements
- how odors spread
- the firing thresholds for escape and feeding
- the maze rule "go straight when the smell gets stronger, turn when it gets weaker"

The browser also doesn't simulate the brain live. It reads response tables computed in advance.

See [the details](docs/DETAILS.md) for all measurements and assumptions.

## Run it locally

```bash
git clone https://github.com/blueblud7/fruitfully.git
cd fruitfully
python3 -m http.server 8000
```

Open `http://localhost:8000`. No build step is needed.

## Code layout

| Path | Contents |
|---|---|
| `index.html`, `swatter/`, `pet/`, `spider/`, `herd/`, `hacker/` | Finished pages, as deployed |
| `src/` | Source and build script for each page ([notes in Korean](src/README.md)) |
| `sim/` | Whole-brain simulator (`lif.py`) and the scripts that validate it and build the response tables |

The scripts in `sim/` and `src/` contain paths from the original work environment. To rerun them, change those paths and download the data below.

## Credits

- Simulation model: Shiu et al. 2024, *Nature* · [philshiu/Drosophila_brain_model](https://github.com/philshiu/Drosophila_brain_model)
- Connectome: FlyWire · Dorkenwald et al. 2024 and Schlegel et al. 2024, *Nature*
- Cell type annotations: [flyconnectome/flywire_annotations](https://github.com/flyconnectome/flywire_annotations)
