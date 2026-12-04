# OpenBark

Open science for understanding dogs with AI. An open dataset of dog vocalizations with real-world
context, plus open models and tools, built in public with dog owners, researchers, and developers.

This is the umbrella repo. Each component is a git submodule:

| Component | What it is |
|---|---|
| [collect](https://github.com/verdantbloom/openbark-collect) | Web app to record a bark + label the situation |
| [dataset](https://github.com/verdantbloom/openbark-dataset) | Schema, data card, validation; versioned releases |
| [models](https://github.com/verdantbloom/openbark-models) | Baselines (wav2vec2), dog-level splits, training |
| [site](https://github.com/verdantbloom/openbark-site) | Landing page |

    git clone --recurse-submodules https://github.com/verdantbloom/openbark
    # already cloned:  git submodule update --init --recursive
    # pull latest of every component:  git submodule update --remote

## Principles
- Open: code Apache-2.0, data CC-BY-4.0, open weights.
- Honest: we predict likely context; we do not "translate" dogs.
- Welfare first: never provoke or distress a dog for a recording.
- Privacy: no location data, human speech filtered, deletions honored.
- Reproducible: versioned data, splits by dog, published evals.

See [ROADMAP.md](ROADMAP.md), [CONTRIBUTING.md](CONTRIBUTING.md), [GOVERNANCE.md](GOVERNANCE.md).
