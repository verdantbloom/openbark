# OpenBark

> *"Getting friends for your neighbor's chihuahua with separation anxiety."*
>
> — Nikola Hristow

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
- Open: code 0BSD OR MIT OR Apache-2.0; data and weights CC0-1.0.
- Honest: we predict likely context; we do not "translate" dogs.
- Welfare first: never provoke or distress a dog for a recording.
- Privacy: no location data, human speech filtered, deletions honored.
- Reproducible: versioned data, splits by dog, published evals.

See [ROADMAP.md](ROADMAP.md), [CONTRIBUTING.md](CONTRIBUTING.md), [GOVERNANCE.md](GOVERNANCE.md).

## License

Code is triple-licensed: **0BSD OR MIT OR Apache-2.0**. Pick whichever you like.
See `LICENSE-0BSD`, `LICENSE-MIT`, `LICENSE-APACHE`.
Data and model weights: **CC0-1.0** (public domain). Citation appreciated, not required.
