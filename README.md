# Emotional Mechanism at Autonomous Robot

A collection of emotion-inspired control mechanisms for autonomous rovers.

Each mechanism is developed in its own repository and linked here as a **Git submodule** in the `mechanisms/` folder. This repository is the entry point: it lists the available mechanisms and lets you clone all of them in one step.

## Mechanisms

| Mechanism | Description | Repository |
|-----------|-------------|------------|
| Anxiety | Conditioned-anxiety control mechanism. A rover that experiences a dangerous event learns in a single act to avoid the circumstances of that event. Hex-grid simulation on real terrain maps (Jezero crater on Mars, Atacama Desert on Earth), compared with a plain rover, a fuzzy-rule rover and a radio-linked swarm. Based on Bielecki et al. (2017 and 2025). | [Anxiety_Mechanism_at_Autonomous_Robot](https://github.com/M4rco04/Anxiety_Mechanism_at_Autonomous_Robot) |
| Fuzzy Conditioned Fear | Fuzzy logic combined with conditioned fear. Fuzzy rules grade how dangerous the surroundings are, and the fear memory learned from dangerous events feeds back into those rules. Hex-grid simulation on a canyon map with sudden events (rockslides, meteor showers, lightning strikes) on top of all the hazards of the Anxiety mechanism. | [Fuzzy_Conditioned_Fear_Module_at_Autonomous_Robot](https://github.com/M4rco04/Fuzzy_Conditioned_Fear_Module_at_Autonomous_Robot) |

### Fuzzy Conditioned Fear

This mechanism joins the two control approaches that the Anxiety project only compares: the expert fuzzy-rule rover (no learning) and the conditioned-fear rover (one-act learning).

- **Fuzzy logic** turns sensor readings (slope, terrain class, distance to hazards, weather) into a graded level of danger instead of a yes/no decision.
- **Conditioned fear** remembers the circumstances of a dangerous event after a single experience, and that learned fear becomes an extra input to the fuzzy rules, so the rover can weigh what it was taught by its designers against what it learned on its own.

**Canyon map.** The rover drives through a network of narrow canyons. Their steep walls limit the choice of route, so avoiding one danger often means entering another.

**Hazards.**

| Hazard | Description |
|--------|-------------|
| Rockslide | Rocks fall from the canyon walls and can block the route or hit the rover. |
| Meteor shower | Meteorites hit random cells of the map and leave fresh craters. |
| Lightning strike | Lightning hits exposed, high cells and can damage the rover's electronics. |
| Loose sand | The rover can get bogged down and has to dig itself out. |
| Ventifacts | Sharp, wind-eroded rocks, invisible to LIDAR, that damage the wheels. |
| Steep slope | Crater and canyon walls where the rover can overturn. |
| Boulders | Blocks that cannot be driven over. |
| Deep shadow | No solar charging and poor visibility. |
| Dust storm | Weather that blocks solar power. |

## Repository structure

```
Emotional_Mechanism_at_Autonomous_Robot/
├── README.md
├── .gitmodules
├── .github/
│   └── workflows/
│       └── update-submodules.yml
└── mechanisms/
    ├── Anxiety_Mechanism_at_Autonomous_Robot/
    └── Fuzzy_Conditioned_Fear_Module_at_Autonomous_Robot/
```

## Getting started

Clone this repository together with all mechanisms:

```bash
git clone --recurse-submodules https://github.com/M4rco04/Emotional_Mechanism_at_Autonomous_Robot.git
```

If you have already cloned it without submodules:

```bash
git submodule update --init --recursive
```

Each mechanism has its own README with setup instructions, dependencies and usage. See the repository linked in the table above.

## Updating mechanisms

A submodule points to a specific commit of its repository. To pull the latest version of every mechanism:

```bash
git submodule update --remote
git commit -am "Update submodules"
git push
```

## Adding a new mechanism

1. Create a new repository for the mechanism.
2. Add it as a submodule:

   ```bash
   git submodule add -b main https://github.com/M4rco04/Curiosity_Mechanism_at_Autonomous_Robot.git mechanisms/...
   git commit -m "Add ... mechanism"
   git push
   ```
