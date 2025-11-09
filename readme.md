# Parametric Curve Fitting – Research & Development / AI Assignment  

**Author:** T.V. Sandeep Kumar  
**Program:** B.Tech – Computer Science (AI)  
**Submission:** Company Research & Development / AI Assignment  

---

## Overview

This project estimates the unknown parameters θ, M, and X in a non-linear parametric curve defined by:

```
x(t) = t·cos(θ) - e^(M|t|)·sin(0.3t)·sin(θ) + X
y(t) = 42 + t·sin(θ) + e^(M|t|)·sin(0.3t)·cos(θ)
```

The goal is to fit a predicted curve to the provided dataset (`xy_data.csv`) by minimizing the L1 distance between observed and predicted points.

### Parameter Constraints

- **θ (theta):** 0° < θ < 50° (controls rotation)
- **M:** -0.05 < M < 0.05 (controls exponential modulation)
- **X:** 0 < X < 100 (horizontal translation offset)
- **t:** 6 ≤ t ≤ 60 (time parameter domain)

---

## Project Structure

```
FLAM-ASSIGNMENT/
│
├── xy_data.csv                    # Input dataset
├── main.ipynb                     # Main optimization notebook
├── requirements.txt               # Python dependencies
├── README.md                      # This file
│
└── results/                       # Generated outputs
    ├── fitted_curve.png           # Observed vs fitted curve
    ├── residual_distribution.png  # Error distribution
    ├── desmos-graph.png           # Desmos export
    ├── final_results.csv          # Optimized parameters
    └── final_equations.json       # Formatted equations
```

---

## Methodology

### 1. Data Processing
- Load observational data from `xy_data.csv`
- Generate uniform sampling of parameter t ∈ [6, 60]
- Match each data point to a t value

### 2. Model Definition
The parametric curve combines:
- Linear trajectory components (t·cos(θ), t·sin(θ))
- Exponential modulation (e^(M|t|))
- Periodic oscillation (sin(0.3t))
- Rotation transformations (sin(θ), cos(θ))
- Translation offsets (X, 42)

### 3. Optimization
- **Global Search:** Differential Evolution explores the entire parameter space
- **Local Refinement:** L-BFGS-B fine-tunes the solution
- **Loss Function:** Mean L1 distance = mean(|x_obs - x_pred| + |y_obs - y_pred|)

### 4. Evaluation
- L1 loss quantifies total deviation
- Residual analysis shows error distribution
- Visual validation confirms curve fit quality

---

## Installation

### Prerequisites
- Python 3.8+
- pip package manager
- Jupyter Notebook

### Setup

1. Create a virtual environment (recommended):
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

### Required Packages
```
numpy
pandas
matplotlib
scipy
json5
notebook
```

---

## Usage

1. Start Jupyter Notebook:
```bash
jupyter notebook
```

2. Open `main.ipynb` in your browser

3. Run all cells:
   - Click **Kernel** → **Restart & Run All**, or
   - Run cells individually with Shift + Enter

The notebook will:
- Load and process the input data
- Run optimization algorithms
- Generate visualizations
- Save all results to the `results/` directory

---

## Results

### Fitted Curve
![Fitted Curve](results/fitted_curve.png)

The fitted parametric curve (blue line) overlaid on observed data points (red dots).

### Residual Distribution
![Residual Distribution](results/residual_distribution.png)

Histogram showing the distribution of fitting errors across all data points.

### Desmos Visualization
![Desmos Graph](results/desmos-graph.png)

Interactive graph export for Desmos graphing calculator.

---

## Output Files

After running the notebook, the `results/` folder contains:

- **fitted_curve.png** - Main visualization
- **residual_distribution.png** - Error analysis
- **desmos-graph.png** - Desmos export
- **final_results.csv** - Optimized θ, M, X values
- **final_equations.json** - LaTeX and Desmos formatted equations

---

## Technical Notes

- The absolute value |t| ensures numerical stability for the exponential term
- L1 loss is more robust to outliers than L2 (mean squared error)
- Differential Evolution is ideal for non-convex optimization problems
- Parameter bounds are carefully chosen to balance exploration and constraints

---

## License

Company Research & Development / AI Assignment.

---

## Contact

**T.V. Sandeep Kumar**  
B.Tech – Computer Science (Artificial Intelligence)