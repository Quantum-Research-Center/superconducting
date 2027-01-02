# Superconductivity — a frontier map

An interactive map of what is known, partly known and still open about **superconductivity**: the
theories that explain it, the material families that show it, the limits on its critical temperature,
the methods used to discover new superconductors, and the pairing states and phases still being argued over.

Live site: https://quantumresearch.center/superconducting/

It follows the format of the sibling map
[quantumexperiments](https://github.com/Quantum-Research-Center/quantumexperiments). `index.html` has
two maps of the same nodes: a round map that places each one by branch and by the year of its earliest
source, and a status map that shows what is settled and what is open. Each node also has a generated
page with the problem, what is known, what is open, how the question got where it is, and research
directions to take next.

## Branches

| Branch | What it covers |
| --- | --- |
| **Frameworks** | London electrodynamics, Ginzburg–Landau, BCS and Eliashberg theory, the Anderson–Higgs mechanism, the Josephson effect, spin-fluctuation pairing, the doped Mott insulator and Hubbard model, superconducting DFT, quantum geometry, topological superconductor models |
| **Material families** | Cuprates, iron-based superconductors, single-layer FeSe, MgB₂, high-pressure hydrides, nickelates, magic-angle graphene and twisted WSe₂, UTe₂, Sr₂RuO₄, kagome metals |
| **Limits & no-gos** | Bounds on the critical temperature, the search for room temperature at ambient pressure, the Pauli limit, long-range order in two dimensions, phase stiffness, Anderson's theorem, retracted and contested claims such as LK-99 |
| **Discovery methods** | Prediction before synthesis, crystal-structure search, first-principles electron–phonon methods, machine-learned critical temperatures, closed-loop and generative design, AI agents, pressure quenching, cold-atom and quantum-computer simulation |
| **Pairing & phases** | d-wave pairing and the cuprate mechanism, the pseudogap and strange metal, stripes and pair density waves, chiral and charge-4e superconductivity, Majorana modes, the superconducting diode effect, light-induced superconductivity, the Higgs mode, Ising and finite-momentum pairing |

## Statuses

| Mark | Status | Meaning |
| --- | --- | --- |
| ● | Established | Proved, derived or demonstrated, with a source |
| ◐ | Partial | Settled in some cases only |
| ◌ | Conjectured | Stated as a conjecture, not proved in general |
| ○ | Open | Posed as an unresolved question |
| ◇ | Claimed | A proposal or recent result, not yet independently confirmed (or contested) |
| ✕ | No-go | Shown impossible, or the naive statement is false |

Marks in colour (conjectured, open, claimed) are the frontier.

## Repository layout

```
index.html            the two maps, no libraries; its inline DATA holds the contents of claims.json
claims.json           papers and nodes: id, title, label, status, category, known, unknown, papers, evidence, related
trajectories.json     per node: overview, dated steps (precursor → origin → … → where it stands), outlook
directions.json       per node: summary and research directions
build_problems.py     validates the data and generates problems/
problems/             generated pages — do not edit by hand
animations/           optional "How it works" fragments, one per node id, placed on that node's page
build_branches.py     lists the active git branches and their pages in branches/index.html
branches/             branches/index.html is generated; the pages of branch X go in branches/X/
assets/               the center's logo, icon and logo font
project.json          what this project says about itself on the center's research pages
questions.md          scratch list of questions not yet on the map
.github/workflows/    GitHub Pages deployment
```

## Building

Python 3 only, no dependencies:

```bash
python3 build_problems.py
```

It checks the data, then rebuilds `problems/` from scratch. Open `index.html` in a browser, or serve
the folder (for example `python3 -m http.server`).

`python3 build_branches.py` refreshes the list of active branches from `origin`. The deployment runs it too.

## Adding or changing a node

1. Add any new sources to `papers` in `claims.json` (key, title, authors, year, venue, url, summary, short).
2. Add the node to `claims` with an `id` that is unique, one of the five branch keys in `category`
   (`frameworks`, `materials`, `limits`, `discovery`, `phases`) and one of the six statuses.
3. Add its trajectory to `trajectories.json` and its research directions to `directions.json`, keyed by the node id.
   Every node needs at least one paper, because the round map places it by year.
4. To explain a node with an animation, put an HTML fragment in `animations/<node-id>.html`.
5. Run `python3 build_problems.py` and commit the data together with the regenerated files.

Statuses are judged from each source's abstract, results and outlook and from later work; nothing here
re-derives proofs or re-runs experiments. Research directions are suggestions, not results.

## Maths

Formulas and variables in the JSON files are TeX between `\\(` and `\\)` (the backslash is doubled in JSON),
with `\\ce{...}` for chemical formulas. MathJax sets them on every page.

## Licence

See [LICENSE](LICENSE).
