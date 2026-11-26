# Emotional Mechanism at Autonomous Robot

A collection of emotion-inspired control mechanisms for autonomous rovers.

Each mechanism is developed in its own repository and linked here as a **Git submodule** in the `mechanisms/` folder. This repository is the entry point: it lists the available mechanisms and lets you clone all of them in one step.

## Mechanisms

| Mechanism | Description | Repository |
|-----------|-------------|------------|
| Anxiety | Conditioned-anxiety control mechanism. A rover that experiences a dangerous event learns in a single act to avoid the circumstances of that event. Hex-grid simulation on real terrain maps (Jezero crater on Mars, Atacama Desert on Earth), compared with a plain rover, a fuzzy-rule rover and a radio-linked swarm. Based on Bielecki et al. (2015 and 2017). | [Anxiety_Mechanism_at_Autonomous_Robot](https://github.com/M4rco04/Anxiety_Mechanism_at_Autonomous_Robot) |

More mechanisms will be added over time.

## Repository structure

```
Emotional_Mechanism_at_Autonomous_Robot/
├── README.md
├── .gitmodules
└── mechanisms/
    └── anxiety/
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
