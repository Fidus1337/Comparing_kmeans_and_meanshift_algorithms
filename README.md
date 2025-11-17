# Lab 1: Clustering Methods

## Overview
This notebook implements and compares two clustering algorithms:
- **Mean Shift**: Density-based clustering
- **K-Means**: Centroid-based clustering

## Structure

### 1. Setup (Cells 1-2)
- Library imports and configuration
- Data loading from CSV

### 2. Mean Shift Implementation (Cells 3-5)
- Utility functions (Euclidean distance, centroid calculation)
- Core algorithm (find_cluster_center)
- Cluster gathering and merging
- Execution and visualization

### 3. K-Means Implementation (Cells 6-8)
- K-Means++ initialization
- Core algorithm
- Execution and visualization

### 4. Evaluation (Cells 9-10)
- Silhouette Score analysis
- Optimal k determination
- Comparison visualizations

## Key Features

### Code Quality Improvements
✅ **English documentation**: All comments and docstrings in English
✅ **Clear structure**: Logical separation with markdown headers
✅ **Type hints**: Function signatures include type annotations
✅ **Docstrings**: Comprehensive function documentation
✅ **Better naming**: Descriptive variable and function names

### Organization
- **Markdown cells**: Explain each section
- **Logical blocks**: Related code grouped together
- **Progressive complexity**: From simple to advanced
- **Visual separation**: Clear headers and sections

## Running the Notebook

### Prerequisites
```bash
pip install pandas numpy matplotlib scikit-learn scipy
```

### Data Requirements
- File: `lab01.csv`
- Format: Semicolon-separated values
- Columns: x, y coordinates
- No headers

### Execution Order
Run cells sequentially from top to bottom. Each section builds on previous results.

## Key Parameters

### Mean Shift
- `BANDWIDTH`: Search window radius (default: 25)
- `CONVERGENCE_THRESHOLD`: Stopping criterion (default: 0.5)
- `MAX_ITERATIONS`: Maximum iterations (default: 500)

### K-Means
- `N_CLUSTERS`: Number of clusters (default: 6)
- `max_iterations`: Maximum iterations (default: 100)
- `tolerance`: Convergence threshold (default: 1e-4)

## Output

### Visualizations
1. Mean Shift clustering results
2. K-Means clustering results
3. Silhouette Score bar chart
4. Optimal clustering visualization

### Statistics
- Cluster counts and sizes
- Silhouette Scores for different k values
- Optimal k recommendation

## GitHub Best Practices

### Before Committing
```bash
# Clear all outputs
jupyter nbconvert --clear-output --inplace Lab1_ML_Structured.ipynb

# Or use nbstripout
nbstripout Lab1_ML_Structured.ipynb
```

### Using nbstripout (Recommended)
```bash
# Install
pip install nbstripout

# Setup for repository
nbstripout --install

# Now outputs are automatically cleared on commit
```

### .gitignore
```gitignore
# Jupyter Notebook
.ipynb_checkpoints/
*-checkpoint.ipynb

# Data files (optional)
*.csv
lab01.csv

# Python
__pycache__/
*.pyc
```

## Tips for Further Development

### Modularization
Consider extracting core algorithms to separate `.py` files:
```
project/
├── notebooks/
│   └── Lab1_ML_Structured.ipynb
├── src/
│   ├── mean_shift.py
│   └── kmeans.py
├── data/
│   └── lab01.csv
└── requirements.txt
```

### Testing
Add unit tests for core functions:
- `find_cluster_center()`
- `merge_clusters()`
- `kmeans_clustering()`

### Performance
For large datasets, consider:
- Using scikit-learn implementations
- Parallel processing
- Dimensionality reduction (PCA)

## References
- Mean Shift: Comaniciu & Meer (2002)
- K-Means++: Arthur & Vassilvitskii (2007)
- Silhouette Score: Rousseeuw (1987)

## License
Educational use only.
