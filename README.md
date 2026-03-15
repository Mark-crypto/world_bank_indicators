# Analysis of World Bank Development Indicators

## Overview
This project analyzes key World Bank development indicators to uncover patterns and relationships that influence population health and development across countries. The analysis focuses on government expenditure on health and education, life expectancy, birth rate and death rate.

## Objectives
- Explore the relationships between government spending on health/education and population outcomes.
- Visualize distributions and relationships using plots and regression lines.
- Quantify associations using correlation coefficients.
- Provide actionable conclusions and recommendations for policymakers.

## Dataset
- **File:** world_bank_development_indicators.csv
- **Source:** World Bank (public dataset)
- **Key columns:**
  - government_expenditure_on_education%
  - government_health_expenditure%
  - life_expectancy_at_birth
  - birth_rate
  - death_rate

## How to Use
1. Open the `indicators.ipynb` notebook in Jupyter or VS Code.
2. Run the cells sequentially to reproduce the analysis and visualizations.
3. Review the markdown cells for interpretations, conclusions and recommendations.

## Key Findings
- No significant linear relationship between government health expenditure and death rate or birth rate.
- Weak positive association between government health expenditure and life expectancy.
- Strong negative relationship between birth rate and life expectancy: higher birth rates are linked to lower life expectancy.
- Outliers suggest some countries differ significantly from the majority.

## Recommendations
- Focus on broader factors beyond health spending to improve population outcomes.
- Address high birth rates through family planning, education and maternal health initiatives.
- Investigate outlier countries for unique policies or circumstances.
- Consider additional variables (income, access to care, education) for deeper analysis.

## Requirements
- Python 3.x
- pandas
- numpy
- matplotlib
- seaborn

Install dependencies with:
```
pip install pandas numpy matplotlib seaborn
```

## License
This project is for educational and research purposes. Data is sourced from the World Bank and is publicly available.
