# Advanced Measure Theory Notebooks

Self-contained Jupyter notebooks pairing rigorous proofs with exact symbolic checks (SymPy) and numerical experiments (NumPy, Matplotlib, mpmath).

| Notebook | Topic |
|---|---|
| [besicovitch_sets.ipynb](besicovitch_sets.ipynb) | **Besicovitch & Kakeya Sets: Zero Area, Every Direction, Full Dimension** - Kakeya needle problem, Perron tree construction, measure-zero sets via point-line duality and the 4-corner Cantor set, Davies' theorem (Hausdorff dimension 2), the Kakeya conjecture, Dvir's finite-field proof, Fefferman's ball multiplier theorem. |
| [gauss_map_khinchin.ipynb](gauss_map_khinchin.ipynb) | **Ergodic Theory Meets Number Theory: How the Gauss Map Proves Khinchin's Constant** - continued fractions and the Gauss map, Gauss's invariant measure and the Gauss-Kuzmin law, ergodicity and Birkhoff's theorem, Khinchin's theorem, Khinchin-Levy theorem, Lyapunov exponent and metric entropy. |

## Setup

```bash
pip install -r requirements.txt
jupyter notebook
```
