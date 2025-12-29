# Wikipedia Traffic Analysis

A parallel computing project using Dask to analyze large-scale Wikipedia page view data.

## Overview

This project demonstrates:
- Parallel data processing with Dask
- Analysis of Wikipedia traffic patterns
- Processing large datasets on HPC clusters
- Time series analysis of page views

## Features

- Parallel processing of Wikipedia page view data using Dask
- Analysis of specific topics (e.g., Obama Wikipedia page during election period)
- Hourly and daily traffic pattern visualization
- Efficient handling of large datasets (2017 Wikipedia statistics)

## Requirements

- Python 3.x
- Dask
- Required packages listed in `requirements.txt`

## Usage

This project was designed to run on an HPC cluster (SCF) with:
- Interactive session allocation
- Local data storage for faster access
- Parallel processing with 4 CPU cores

Example workflow:
```python
import dask
from dask import delayed, compute

# Process Wikipedia data files in parallel
results = []
for file in data_files:
    result = delayed(process_file)(file)
    results.append(result)

# Compute all results in parallel
final_results = compute(*results)
```

## Data

- Wikipedia page view statistics from 2017
- Focus on specific pages and time periods (e.g., Obama during Oct-Nov 2008)

## Output

- `obama_wikipedia_oct_nov_2008.png` - Daily page views visualization
- `obama_hits_by_hour.png` - Hourly traffic patterns

## Files

- `ps5.qmd` - Complete analysis document
- Visualization outputs in PNG format

## Author

AtuOlivia

## License

This project was created for STAT243 Statistical Computing course.

