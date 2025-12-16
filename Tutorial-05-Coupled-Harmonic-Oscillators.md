# Tutorial 05: Coupled Harmonic Oscillators

**Hamiltonian simulation of N coupled classical oscillators with exponential quantum speedup.**

---

## Overview

This tutorial demonstrates a quantum algorithm that delivers the dynamics of a 1-dimensional system of $N$ coupled classical oscillators through Hamiltonian simulation over time. You'll learn how quantum algorithms can achieve exponential speedup in simulating classical systems, implementing the approach from the PRX paper on exponential quantum speedup.

**Location:** `coupled_harmonic_oscillators/`  
**Notebook:** `N_coupled_harmonic_oscillators_1_D_N_2.ipynb`  
**Framework:** Classiq  
**Difficulty:** 🔴 Advanced  
**Estimated Time:** 4-5 hours

---

## Learning Objectives

By completing this tutorial, you will be able to:

1. **Understand Hamiltonian simulation** for classical systems
2. **Implement amplitude encoding** of dynamical variables
3. **Decompose Hamiltonians** into Pauli terms
4. **Apply Suzuki-Trotter decomposition** for time evolution
5. **Recognize exponential speedup** in quantum simulation

---

## Prerequisites

### Required Knowledge

- **Hamiltonian Simulation:**
  - Quantum simulation theory
  - Time evolution operators
  - Trotterization methods

- **Physics Background:**
  - Classical mechanics
  - Harmonic oscillators
  - Normal modes and eigenfrequencies
  - Coupled systems

- **Advanced Linear Algebra:**
  - Matrix exponentiation
  - Eigenvalue decomposition
  - Vector space operations

- **Quantum Computing:**
  - Advanced quantum algorithms
  - Quantum circuit design
  - Measurement and expectation values

### Recommended Background

- **Tutorials 00, 02, 03:** Quantum circuit design experience
- **Classiq Framework:** Familiarity with Classiq
- **Trotterization:** Understanding of Suzuki-Trotter decomposition
- **Research Papers:** Familiarity with quantum simulation literature

### Prior Tutorials

- **Strongly Recommended:** Tutorials 00, 02, 03 (quantum circuit design)
- **Most Advanced:** Builds on all previous tutorials
- **Research Application:** Cutting-edge quantum simulation

---

## Theory

### Classical Coupled Harmonic Oscillators

The dynamics of a 1-dimensional classical system of $N$ coupled harmonic oscillators can be described in terms of:

- **Eigenfrequencies:** Characteristic frequencies of oscillation
- **Normal Modes:** Independent oscillation patterns
- **Dynamical Variables:** Positions and momenta of oscillators

### Quantum Algorithm for Classical Simulation

The quantum algorithm achieves exponential speedup by:

1. **Amplitude Encoding:** Encoding the system's dynamical variables in a normalized quantum state $| \psi(t) \rangle$
2. **Hamiltonian Evolution:** Finding a proper Hamiltonian $H$ such that evolution from $| \psi(t_0) \rangle$ to $| \psi(t_0 + \Delta t) \rangle$ gives the system behavior
3. **Quantum Speedup:** Exponential improvement over classical methods

**Reference:** [Exponential Quantum Speedup in Simulating Coupled Classical Oscillators](https://journals.aps.org/prx/abstract/10.1103/PhysRevX.13.041041) (PRX)

### Hamiltonian Simulation Strategy

Our approach for Hamiltonian simulation:

1. **Pauli Decomposition:** Decompose the Hamiltonian operator into Pauli terms of integral qubit size
2. **Suzuki-Trotter Decomposition:** Evolve the decomposed Hamiltonian using the generalized [Suzuki-Trotter decomposition](https://arxiv.org/abs/math-ph/0506007v1)

**Trotterization Formula:**
$$e^{-iHt} \approx \left(e^{-iH_1t/n} \cdots e^{-iH_kt/n}\right)^n$$

where $H = \sum_i H_i$ is decomposed into summands.

### Physical Parameters

For the $N=2$ example:
- **Masses:** $\{ m_0 = 1.0, m_1 = 2.0 \}$
- **Spring Constants:** $k_{00} = 1.0$, $k_{01} = 2.0$, $k_{11} = 3.0$
- **Initial Conditions:** $\{ \dot{y}_0(0) = 1.0, \dot{y}_1(0) = -1.0, y_0(0) = 0.0, y_1(0) = 0.0 \}$

---

## Implementation

### High-Level Approach

The implementation consists of:

1. **System Setup:** Define physical parameters and initial conditions
2. **Hamiltonian Construction:** Build quantum Hamiltonian from classical system
3. **Pauli Decomposition:** Decompose Hamiltonian into Pauli terms
4. **State Preparation:** Encode initial state using amplitude encoding
5. **Time Evolution:** Apply Suzuki-Trotter decomposition for evolution
6. **Measurement:** Extract dynamics and compare with analytical results

### Key Components

#### Amplitude Encoding

- Encode classical dynamical variables in quantum state amplitudes
- Normalize the quantum state
- Map classical system to quantum representation

#### Hamiltonian Decomposition

- Express Hamiltonian as sum of Pauli operators
- Each term acts on integral number of qubits
- Enables efficient quantum implementation

#### Suzuki-Trotter Evolution

- Approximate time evolution using Trotter steps
- Apply Pauli terms sequentially
- Control approximation error through step size

#### Result Extraction

- Measure quantum state to extract dynamics
- Compare with analytical classical solution
- Verify quantum speedup

### Software Architecture

The notebook uses Classiq along with:
- **NumPy/SciPy:** Numerical computations and classical analysis
- **SymPy:** Symbolic mathematics
- **Matplotlib:** Visualization of results
- **Classiq:** Quantum circuit synthesis and execution

---

## Software Requirements

The following Python packages are required:

- `numpy` - Numerical operations
- `scipy` - Scientific computing
- `sympy` - Symbolic mathematics
- `matplotlib` - Plotting and visualization
- `classiq` - Quantum circuit design and synthesis

**Additional Requirements:**
- **LaTeX:** For proper mathematical notation in plots
- **cm-super package:** For LaTeX font rendering

**Installation:**

All Python packages are included in the top-level `requirements.txt`. If you have set up the base environment as described in the main README, no additional installation is needed.

**LaTeX Installation:**
- **Linux:** `sudo apt-get install texlive-latex-base cm-super` (or equivalent)
- **macOS:** Install MacTeX and cm-super package
- **Windows:** Install MiKTeX and cm-super package

**Note:** LaTeX is optional. You can disable LaTeX rendering by setting `plt.rcParams['text.usetex'] = False` in the notebook.

---

## Running the Tutorial

### Step 1: Navigate to the Tutorial Directory

```bash
cd coupled_harmonic_oscillators
```

### Step 2: Open the Notebook

```bash
jupyter notebook N_coupled_harmonic_oscillators_1_D_N_2.ipynb
```

Or in JupyterLab:

```bash
jupyter lab N_coupled_harmonic_oscillators_1_D_N_2.ipynb
```

### Step 3: Execute the Notebook

1. **Review the theory** - Understand Hamiltonian simulation approach
2. **Examine system setup** - See physical parameters and initial conditions
3. **Study Hamiltonian construction** - Understand quantum representation
4. **Run the simulation** - Execute quantum algorithm
5. **Analyze results** - Compare with analytical solution

### Step 4: Generate Figures (Optional)

The notebook generates figures in specific cells:

- **Cell 49:** Generates Hamiltonian simulation plot (`hs_n_2.png`)
- **Cell 59:** Generates analytical solution plot (`ar_n_2.png`)

To save figures, add `plt.savefig('figures/filename.png')` before `plt.show()` in the respective cells.

### Step 5: Generate Quantum Model Files (Optional)

The notebook may generate quantum model files:
- `N-2-dt-*.qmod` and `N-2-dt-*.qprog` files (where `*` is the time step)

These are generated when the `write_qmod` cell is executed.

---

## Expected Results

### Outputs

1. **Quantum Model Files (Optional):**
   - `N-2-dt-*.qmod` - Quantum model files
   - `N-2-dt-*.qprog` - Quantum program files

2. **Figures:**
   - `figures/hs_n_2.png` - Hamiltonian simulation results (Cell 49)
   - `figures/ar_n_2.png` - Analytical solution comparison (Cell 59)

3. **Simulation Results:**
   - Quantum simulation of oscillator dynamics
   - Comparison with analytical classical solution
   - Demonstration of quantum speedup

### Key Results

For $N=2$ with the specified parameters, the simulation should show:

- **Hamiltonian Simulation:** Quantum algorithm results matching classical dynamics
- **Analytical Comparison:** Excellent agreement between quantum simulation and analytical solution
- **Quantum Speedup:** Exponential improvement over classical methods for larger $N$

### Key Takeaways

- Quantum algorithms can simulate classical systems efficiently
- Amplitude encoding enables quantum representation of classical dynamics
- Suzuki-Trotter decomposition enables Hamiltonian simulation
- Exponential speedup is achievable for certain simulation problems

---

## Troubleshooting

### Issue: LaTeX Errors in Plots

**Solution:**
- Install LaTeX distribution (TeX Live, MiKTeX, or MacTeX)
- Install `cm-super` package for your LaTeX distribution
- Or disable LaTeX: `plt.rcParams['text.usetex'] = False` in the notebook

### Issue: Classiq Import Errors

**Solution:**
- Ensure Classiq is installed: `pip install classiq`
- Check Classiq version compatibility
- Some features may require API authentication

### Issue: Slow Execution

**Solution:**
- Reduce number of time steps
- Use smaller problem sizes for initial testing
- Reduce number of shots in quantum measurements
- Check if using quantum hardware vs simulator

### Issue: Understanding Hamiltonian Construction

**Solution:**
- Review classical mechanics (coupled oscillators)
- Study normal modes and eigenfrequencies
- Understand amplitude encoding technique
- See [Theory and Background](Theory-and-Background) for mathematical foundations

### Issue: Trotterization Errors

**Solution:**
- Review Suzuki-Trotter decomposition theory
- Adjust Trotter step size
- Check Hamiltonian decomposition
- Verify Pauli term implementation

### Issue: Results Don't Match Analytical Solution

**Solution:**
- Check physical parameters match
- Verify initial conditions
- Increase Trotter steps for better approximation
- Check measurement statistics (may need more shots)

---

## Further Reading

### Related Papers

- **[PRX Paper](https://journals.aps.org/prx/abstract/10.1103/PhysRevX.13.041041):** Exponential Quantum Speedup in Simulating Coupled Classical Oscillators
- **[Suzuki-Trotter](https://arxiv.org/abs/math-ph/0506007v1):** Generalized Trotter's formula and systematic approximants
- **Hamiltonian Simulation:** Various papers on quantum simulation techniques
- See [Academic Resources](Academic-Resources) for more references

### Related Tutorials

- **Tutorial 00 - Quantum Fourier Transform:** Mathematical foundations
- **Tutorial 02 - Quantum Walk:** Quantum algorithm design
- **Tutorial 03 - Non-Unitary Computing:** Advanced quantum operations

### External Resources

- [Classiq Documentation](https://docs.classiq.io/) - Framework reference
- [Quantum Simulation](https://qiskit.org/textbook/ch-quantum-hardware/quantum-simulation.html) - Qiskit textbook
- [Hamiltonian Simulation](https://en.wikipedia.org/wiki/Hamiltonian_simulation) - General overview

### Advanced Topics

- Larger systems ($N > 2$)
- Different coupling configurations
- Error analysis and mitigation
- Hardware-specific optimizations

---

## Contributors

- **Mohammadreza Khellat** - Primary author and maintainer
- **Omid Abbasi** - Contributor

For questions or contributions, see the [Contributing Guide](Contributing).

---

## Summary

This tutorial demonstrates quantum simulation of classical systems. You've learned:

✅ How to encode classical dynamics in quantum states  
✅ How to construct quantum Hamiltonians from classical systems  
✅ How to implement Hamiltonian simulation using Trotterization  
✅ How quantum algorithms achieve exponential speedup  

**Next Steps:**
- Explore larger systems ($N > 2$)
- Experiment with different physical parameters
- Study error analysis and optimization
- Review [Academic Resources](Academic-Resources) for related research
- Consider contributing to the project

---

**Return to:** [Tutorial Catalog](Tutorial-Catalog) | [Home](Home)

