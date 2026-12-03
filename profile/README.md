<p align="center"><img src="readme-banner.webp" alt="SimuLancer" width="100%"></p>

**Open-source discrete event simulation.** Models are plain YAML files: you can diff them, review them, test them and run them headless. A self-hosted web app draws and animates them, and compares what-if scenarios in plain words.

| Repository | What it is |
|---|---|
| [**simulancer**](https://github.com/SimuLancer/simulancer) | The app: a Rust simulation engine, a command line, and a web app to model, run, animate and compare scenarios. Releases for Linux, Windows and macOS, and a Docker image. |
| [**simulancer-python**](https://github.com/SimuLancer/simulancer-python) | A Python package to design production lines, machine speeds and the buffers between them, by the V-graph, with SimuLancer as its engine. Being rebuilt from `siamese-optimizer`. |

**Documentation:** [simulancer.github.io/simulancer](https://simulancer.github.io/simulancer/), with a tutorial, the model format, the methods, the HTTP API, and [why it exists](https://simulancer.github.io/simulancer/why/).

SimuLancer is licensed under Apache 2.0 or MIT, at your option; simulancer-python under MIT. Questions, bugs and ideas go to the [issue tracker](https://github.com/SimuLancer/simulancer/issues).
