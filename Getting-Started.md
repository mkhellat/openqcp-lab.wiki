# Getting Started with openqcp-lab

Welcome to **openqcp-lab**! This guide will help you set up your environment and get started with your first quantum computing tutorial.

---

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [Environment Setup](#environment-setup)
3. [Framework Selection](#framework-selection)
4. [Verification](#verification)
5. [Choosing Your First Tutorial](#choosing-your-first-tutorial)
6. [Common Issues](#common-issues)
7. [Next Steps](#next-steps)

---

## Prerequisites

### Mathematical Background

Before starting, you should be familiar with:

- **Linear Algebra**: Vectors, matrices, eigenvalues/eigenvectors, inner products
- **Complex Numbers**: Basic operations, complex exponentials
- **Probability Theory**: Basic probability distributions, expectation values
- **Calculus**: Derivatives (for optimization tutorials)

**Recommended Resources:**
- [Linear Algebra for Quantum Computing](https://qiskit.org/textbook/ch-appendix/linear_algebra.html) (Qiskit Textbook)
- [Mathematics for Quantum Computing](https://learn.microsoft.com/en-us/azure/quantum/concepts-math-for-quantum-computing) (Microsoft Learn)

### Programming Background

- **Python**: Basic syntax, data structures, functions, classes
- **Jupyter Notebooks**: How to run cells, view outputs
- **NumPy**: Array operations (helpful but not strictly required)

**Recommended Resources:**
- [Python Tutorial](https://docs.python.org/3/tutorial/) (Official Python docs)
- [NumPy Quickstart](https://numpy.org/doc/stable/user/quickstart.html)

### Quantum Computing Background

**For Beginners:**
- Basic understanding of qubits, superposition, and measurement
- Familiarity with quantum gates (Pauli gates, Hadamard, CNOT)

**For Intermediate/Advanced:**
- Quantum circuits and algorithms
- Variational methods
- Hamiltonian simulation

**Recommended Resources:**
- [Qiskit Textbook](https://qiskit.org/textbook/) - Comprehensive quantum computing introduction
- [Quantum Computing for the Very Curious](https://quantum.country/qcvc) - Interactive introduction

---

## Environment Setup

### Step 1: Clone the Repository

```bash
git clone https://codeberg.org/mkhellat/openqcp-lab.git
cd openqcp-lab
```

Or if you prefer GitHub:

```bash
git clone https://github.com/mkhellat/openqcp-lab.git
cd openqcp-lab
```

### Step 2: Set Up Python Environment

We recommend using Python 3.9 or later. Check your Python version:

```bash
python3 --version
```

#### Option A: Using the Setup Script (Recommended)

```bash
./setup_env.sh
```

This script will:
- Create a virtual environment in `venv/`
- Install all required dependencies
- Print activation instructions

#### Option B: Using Makefile

If you have `make` installed:

```bash
make env
```

#### Option C: Manual Setup

```bash
# Create virtual environment
python3 -m venv venv

# Activate virtual environment
# On Linux/macOS:
source venv/bin/activate
# On Windows:
venv\Scripts\activate

# Upgrade pip
pip install --upgrade pip

# Install dependencies
pip install -r requirements.txt
```

### Step 3: Activate the Environment

**Linux/macOS:**
```bash
source venv/bin/activate
```

**Windows:**
```bash
venv\Scripts\activate
```

You should see `(venv)` in your terminal prompt.

### Step 4: Start Jupyter

```bash
jupyter notebook
```

Or if you prefer JupyterLab:

```bash
jupyter lab
```

This will open a web browser with the Jupyter interface. Navigate to any tutorial directory to open the notebooks.

---

## Framework Selection

This project uses multiple quantum computing frameworks. Each tutorial specifies which framework it uses. Here's a quick guide:

### Classiq

**Used in:** Tutorials 00, 02, 03, 05

**When to use:**
- High-level quantum algorithm design
- Automatic circuit synthesis and optimization
- Research and educational purposes

**Installation:** Included in `requirements.txt` (installed automatically)

**Authentication:** Some Classiq features may require API authentication. See the [Classiq documentation](https://docs.classiq.io/) for details.

### PennyLane

**Used in:** Tutorial 01

**When to use:**
- Variational quantum algorithms
- Quantum machine learning
- Gradient-based optimization

**Installation:** Included in `requirements.txt` (installed automatically)

### Qiskit

**Used in:** Tutorial 04

**When to use:**
- IBM Quantum hardware access
- Variational Quantum Eigensolvers (VQE)
- QUBO problem solving

**Installation:** Optional dependency. The notebook will install it automatically if needed, or you can install manually:

```bash
pip install qiskit qiskit-optimization
```

### Framework Comparison

| Framework | Best For | Hardware Access | Learning Curve |
|-----------|----------|-----------------|----------------|
| **Classiq** | Algorithm design, synthesis | Limited | Moderate |
| **PennyLane** | Optimization, ML | Multiple backends | Moderate |
| **Qiskit** | IBM Quantum, VQE | IBM Quantum | Moderate |

For detailed comparison, see the [Framework Guide](Framework-Guide).

---

## Verification

After setup, verify your installation:

### 1. Check Python Packages

```bash
python3 -c "import numpy, scipy, matplotlib, classiq, pennylane; print('Core packages OK')"
```

### 2. Test Jupyter

Open a new notebook and run:

```python
import numpy as np
import matplotlib.pyplot as plt
print("NumPy version:", np.__version__)
print("Setup verified!")
```

### 3. Test Quantum Framework (Optional)

**Classiq:**
```python
from classiq import *
print("Classiq imported successfully")
```

**PennyLane:**
```python
import pennylane as qml
print("PennyLane version:", qml.__version__)
```

**Qiskit (if installed):**
```python
import qiskit
print("Qiskit version:", qiskit.__version__)
```

---

## Choosing Your First Tutorial

### 🟢 I'm New to Quantum Computing

**Start with:** [Tutorial 00 - Quantum Fourier Transform](Tutorial-00-Quantum-Fourier-Transform)

**Why:** Builds fundamental understanding of quantum algorithms and mathematical foundations.

**Time:** ~2 hours

**Next:** [Tutorial 01 - Minimize Expectation Value](Tutorial-01-Minimize-Expectation-Value)

### 🟡 I Have Basic Quantum Knowledge

**Start with:** [Tutorial 02 - Quantum Walk](Tutorial-02-Quantum-Walk)

**Why:** Introduces graph-based quantum algorithms with practical implementations.

**Time:** ~2-3 hours

**Next:** [Tutorial 03 - Non-Unitary Computing](Tutorial-03-Non-Unitary-Computing)

### 🔴 I'm Experienced

**Start with:** [Tutorial 04 - Quantum Variational Algorithms](Tutorial-04-Quantum-Variational-Algorithms)

**Why:** Covers advanced optimization techniques (VQE, QUBO).

**Time:** ~3-4 hours

**Next:** [Tutorial 05 - Coupled Harmonic Oscillators](Tutorial-05-Coupled-Harmonic-Oscillators)

### 📚 I'm a Researcher

**Start with:** [Tutorial 05 - Coupled Harmonic Oscillators](Tutorial-05-Coupled-Harmonic-Oscillators)

**Why:** Cutting-edge research application with exponential speedup.

**Time:** ~4-5 hours

See [Learning Paths](Learning-Paths) for detailed guidance and prerequisite chains.

---

## Common Issues

### Issue: `command not found: python3`

**Solution:** 
- On Windows, try `python` instead of `python3`
- Ensure Python 3.9+ is installed
- Add Python to your system PATH

### Issue: `Permission denied` when running `setup_env.sh`

**Solution:**
```bash
chmod +x setup_env.sh
./setup_env.sh
```

### Issue: `ModuleNotFoundError` for specific packages

**Solution:**
1. Ensure virtual environment is activated
2. Reinstall dependencies: `pip install -r requirements.txt`
3. For Qiskit (optional): `pip install qiskit qiskit-optimization`

### Issue: Jupyter doesn't open in browser

**Solution:**
1. Check the terminal for a URL (usually `http://localhost:8888`)
2. Copy the URL and paste it in your browser
3. Or use: `jupyter notebook --no-browser` and manually open the URL

### Issue: LaTeX errors in plots (Tutorial 05)

**Solution:**
- Install LaTeX distribution (TeX Live, MiKTeX, or MacTeX)
- Install `cm-super` package for your LaTeX distribution
- Or disable LaTeX in the notebook: `plt.rcParams['text.usetex'] = False`

### Issue: Classiq authentication errors

**Solution:**
- Some Classiq features require API authentication
- See [Classiq documentation](https://docs.classiq.io/) for authentication setup
- Most tutorials work without authentication for basic usage

### Issue: Notebooks run slowly

**Solution:**
- Reduce the number of shots in quantum simulations
- Use smaller problem sizes for initial testing
- Check if you're using a quantum simulator (expected to be slower than classical)

For more troubleshooting, see the [FAQ](FAQ).

---

## Next Steps

1. ✅ **Environment set up** - You're here!
2. 📖 **Choose a tutorial** - See [Tutorial Catalog](Tutorial-Catalog) for details
3. 🚀 **Start learning** - Open your first notebook
4. 📚 **Explore resources** - Check [Academic Resources](Academic-Resources) for papers
5. 🔄 **Reproduce results** - See [Reproducing Results](Reproducing-Results) guide

### Recommended Reading

- [Tutorial Catalog](Tutorial-Catalog) - Complete reference for all tutorials
- [Learning Paths](Learning-Paths) - Recommended sequences
- [Framework Guide](Framework-Guide) - Detailed framework comparison
- [Project Structure](Project-Structure) - Understand repository organization

---

## Getting Help

- **Documentation Issues**: Open an issue on [Codeberg](https://codeberg.org/mkhellat/openqcp-lab/issues)
- **Code Issues**: Check the main repository's [CONTRIBUTING.md](https://codeberg.org/mkhellat/openqcp-lab/src/branch/master/CONTRIBUTING.md)
- **Questions**: See [FAQ](FAQ) for common questions

---

**Ready to start?** Head to the [Tutorial Catalog](Tutorial-Catalog) to choose your first tutorial!
