# Actuarial Loss Development Dashboard

An interactive actuarial dashboard built in Python
to visualise insurance loss development triangles
and project future claims development using the
Chain Ladder method.

## Overview

This personal project explores how actuarial
reserving techniques can be combined with
interactive data visualisation to make claims
development easier to analyse and interpret.

## Dashboard Preview

### Loss Development Triangle

Colour-coded development triangle displaying observed
and projected claims, development factors and
estimated ultimate losses.

![Dashboard Overview](dashboard_preview.png)

### Origin-Year Development Analysis

Individual development curves illustrating historical
and projected cumulative claims for each origin year.

![Development Curve](development_curve.png)

## Features

- Upload cumulative loss development triangles
  in CSV format.
- Calculate volume-weighted loss development
  factors using the Chain Ladder method.
- Project unobserved future development periods.
- Estimate ultimate losses and remaining
  claims development.
- Distinguish observed and projected values
  in a colour-coded development triangle.
- Explore development curves and summary
  metrics for individual origin years.

## Technologies

- Python
- Pandas
- NumPy
- Streamlit
- Plotly

## Getting Started

Install the required dependencies:

```bash
pip install -r requirements.txt
```

Run the dashboard:

```bash
streamlit run dashboard.py
```

Upload a cumulative loss development triangle
using the CSV uploader. A synthetic sample
dataset is provided in this repository.

## Methodology

The dashboard applies the deterministic Chain
Ladder method using historical development
patterns to estimate future claims development.

Volume-weighted age-to-age development factors
are calculated from observed cumulative claims
and applied to unobserved development periods.

Ultimate losses are estimated at the final
development period available in the triangle.

## Limitations

The current implementation assumes historical
development patterns are representative of
future development.

It does not currently incorporate tail factors,
actuarial selection of development factors or
statistical uncertainty estimates.

The dashboard is an exploratory personal
project and is not intended to replace a
professional actuarial reserving assessment.

## Future Improvements

- Enhanced input validation
- Manual development factor selection
- Paid and incurred claims analysis
- Sensitivity analysis
- Alternative actuarial reserving methods
- Exportable summary reports
