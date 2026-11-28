# Structured compilation of control-free controlled time evolution: fusion of sign-flip Paulis as a metric traveling-salesman problem

**Zhiyi Shao**, Department of Physics, University of Michigan

Preprint, November 2026 · [**PDF**](Shao_controlled_evolution_preprint.pdf)

## Abstract

Control-free implementations of controlled time evolution replace the control of every rotation by controlled Pauli strings that anticommute with groups of Hamiltonian terms. The controlled cost then lies in these strings at the group boundaries. For fixed groups and strings, we show that merging the two strings at a boundary costs their Hamming distance in controlled single-qubit Pauli factors. This gives exact boundary counts for first-order and Strang product formulas and turns group ordering into a metric traveling-salesman problem. The resulting compiler, SignFuse, reproduces the chosen product formula exactly. We benchmark it on random and structured Hamiltonians with up to 100 qubits. In all compiled cells, direct synthesis of the controlled evolution by generic compilers is deeper than SignFuse; for up to 30 qubits the median paired depth ratio is 2.79 on full connectivity. We also compare SignFuse with the existing construction, which cancels only identical strings. To reach an exactly certified spectral-norm error of at most 10^-3, for up to 12 qubits on full connectivity with Qiskit level-1 compilation, SignFuse needs a median of 48.9% (random) and 43.3% (structured) less CX depth among the searched formulas and step numbers. In QETU ground-state preparation with up to 8 qubits, we compare the cells where both methods reach the target fidelity. There, one filter attempt has a median of 35.0% lower block-wise CX-depth resource on full connectivity and 31.2% lower whole-circuit CX depth on the grid. In a separate comparison at equal formula and step number, the median reduction that remains when each method uses the better of Qiskit level-3 and TKET optimization is 11.8% on full connectivity and small for structured lattice models. At equal precision, the advantage nearly vanishes for LiH at high accuracy.

## Citation

```bibtex
@misc{shao2026signfuse,
  author       = {Shao, Zhiyi},
  title        = {Structured compilation of control-free controlled time evolution: fusion of sign-flip {Paulis} as a metric traveling-salesman problem},
  year         = {2026},
  howpublished = {\url{https://github.com/ZhiyiShao/signfuse-preprint}},
  note         = {Preprint}
}
```

## Contact

shzhiyi@umich.edu
