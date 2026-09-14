# ERF-Fire

ERF-Fire is a stand-alone wildfire, smoke and dust hazard code built on the
[Energy Research and Forecasting (ERF)](https://github.com/erf-model/ERF) atmospheric model.
It lives on the `ERF-Fire` branch of [hgopalan/ERF](https://github.com/hgopalan/ERF/tree/ERF-Fire).
Upstream ERF `development` is merged in regularly; ERF-Fire itself is never merged back.

This wiki covers the three hazard modules: the surface fire model, the dust module and
their coupling. The atmosphere underneath is ERF and is documented upstream.

**What lives where**

| Content | Where |
|---|---|
| Theory and inputs of the fire and dust models | Sphinx sources in `Docs/sphinx_doc/theory` (`Fire.rst`, `DustModule.rst` and the pages they link to), maintained with the code |
| Case decks, per-case READMEs and check scripts | `Exec/CanonicalTests/{Fire,Dust,Hazard}` and `Exec/RegTests/Fire*` |
| How-tos, recipes, gotchas, roadmap | this wiki |

**Pages**

- [Getting Started](Getting-Started): build, run a first fire and a first dust case, run the tests
- [Case Directories](Case-Directories): what each fire, dust and fire-dust test directory holds
- [Real-Terrain Workflow](Real-Terrain-Workflow): terrain, fuel maps, winds and map animations for event-scale fires (Marshall, Palisades)
- [Input Gotchas](Input-Gotchas): things that silently go wrong in fire and dust decks
- [Development Workflow](Development-Workflow): branches, PRs, upstream merges, checks before pushing
- [Roadmap](Roadmap): what is done and what is open in the fire and dust models
