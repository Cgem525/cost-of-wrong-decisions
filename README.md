# The Cost of Wrong Decisions — companion code

Code for *The Cost of Wrong Decisions: Exploring Error Tolerance in Constructive Selection
Hyper-Heuristics for the 0/1 Knapsack Problem*.

`cost_of_selection_errors.ipynb` generates the instances, enumerates the reachable states of
each one, measures what a selector loses by erring at a controlled rate, and produces every
number, table and figure of the article.

## Running it

Requires Python 3.13 and the libraries in `requirements.txt`.

```
pip install -r requirements.txt
jupyter notebook cost_of_selection_errors.ipynb    # run the cells in order
```

It also runs in Google Colab. A full run takes about 25 minutes; Cells 4 and 9 take almost
all of it. Setting `SMOKE = True` in Cell 1 runs a short test of a few minutes whose numbers
are not the published ones.

There is no dataset to download: the instances are generated in Cell 1 from fixed seeds.

## Files

| File | Content |
| --- | --- |
| `cost_of_selection_errors.ipynb` | The notebook, with the outputs of the run reported in the article |
| `frozen_results.json` | Every per-instance result of that run, with its settings and library versions |
| `tables.tex` | The tables in LaTeX: the four of the article and two more (`tab:depth`, `tab:lambda`) |
| `fig01`, `fig02`, `fig03` | The three figures of the article, as PDF and PNG |

## Where each result comes from

| Notebook cell | Article |
| --- | --- |
| 1. Settings, instance generators, exact solver, the four heuristics | Sections 2.1 and 3.6, Table 1 |
| 2. State graph, oracle, cost of a wrong decision, imperfect selector, error budget | Sections 3.1 to 3.3 |
| 3. Checks against independent implementations | Section 3.4 |
| 4. Error tolerance | Section 4.1, Table 2, Figure 1 |
| 5. Size of the state space and V* against the integer optimum | Sections 3.1 and 3.2 |
| 6. Fixed heuristics | Section 4.2, Table 3 |
| 7. Cost of a wrong decision by depth | Section 4.3, Figure 2 |
| 8. Paired control | Section 4.4, Table 4 |
| 9. Continuum between subset sum and uncorrelated | Section 4.5, Figure 3 |
| 10. Instance descriptors | Section 4.6, Table 5 |
| 11. Saves the results and compares the run with the published values | — |

## Figures

**Figure 1.** Loss with respect to the perfect selector against the error rate, by instance
family.

![Figure 1](fig01.png)

**Figure 2.** Cost of a wrong decision against the fraction of the construction completed.

![Figure 2](fig02.png)

**Figure 3.** Loss at a 10% error rate and cost of a wrong decision along the continuum
between subset sum and uncorrelated instances, at both capacities.

![Figure 3](fig03.png)

## Reproducing the article

Use the library versions in `requirements.txt`: NumPy's random number generator may give
different instances under other versions. The last cell compares the run with the values
published in the article and says whether they reproduce. It also prints a fingerprint
(SHA-256) of the results; two runs that produce identical results print the same
fingerprint.

## How this code was written

The code in this repository was written by Claude (Opus and Fable models, Anthropic) from
the author's specifications. The design decisions are the author's, who reviewed and ran
the code and takes full responsibility for its correctness.

## License

MIT. See `LICENSE`.
