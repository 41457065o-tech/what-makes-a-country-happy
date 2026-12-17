# What Makes a Country Happy?

### An Exploratory Data Analysis of Global Happiness and Quality of Life

**DSCP Final Project | 2026**  
**Author:** Victoria Jonlee Chang Hernandez  
**University:** National Taiwan Normal University

## Project Overview

What truly makes a country happy? Is economic prosperity enough, or do social relationships, health, and personal freedom also matter?

This project explores global happiness patterns using data from the World Happiness Report 2026.

## Dataset

- Source: World Happiness Report 2026
- Period: 2011–2025
- Total records: 2,116
- Countries: 168
- Variables: 13
- Happiness scale: 0–10
- Happiness scores represent three-year averages.

## Research Objectives

- Identify the happiest and least happy countries.
- Examine the relationship between economic contributions and happiness.
- Explore social support, health, and personal freedom.
- Analyze historical happiness trends.
- Compare Taiwan, El Salvador, Japan, and South Korea.

## Tools and Technologies

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- GitHub

## Methodology

1. Data collection
2. Data cleaning and preparation
3. Descriptive statistics
4. Exploratory data analysis
5. Data visualization
6. Pearson correlation analysis
7. Country comparison
8. Interpretation and conclusion

## Key Findings

- Finland recorded the highest happiness score (7.764).
- Afghanistan recorded the lowest happiness score (1.446).
- The average country happiness score was 5.650.
- The happiness gap was 6.318 points.
- Social support had the strongest correlation with happiness among the six estimated explanatory contributions.

### Correlation Analysis

| Explanatory Contribution | Pearson Correlation |
|---|---:|
| Social Support | 0.812 |
| GDP | 0.745 |
| Healthy Life Expectancy | 0.679 |
| Freedom | 0.638 |
| Perceptions of Corruption | 0.396 |
| Generosity | 0.038 |

### Selected Country Comparison

| Country | Global Rank | Happiness Score |
|---|---:|---:|
| Taiwan | 26 | 6.714 |
| El Salvador | 37 | 6.578 |
| Japan | 61 | 6.130 |
| South Korea | 67 | 6.040 |

El Salvador recorded higher happiness scores than Japan and South Korea despite having a lower estimated GDP contribution.

## Research Limitations

- Correlation does not establish causation.
- Some historical records contain missing values.
- Happiness scores represent three-year averages.
- Explanatory contributions are model-derived components rather than independent raw socioeconomic measurements.

## Conclusion

Happiness is a multidimensional concept that goes beyond economic prosperity. Social relationships, health, personal freedom, and other aspects of human well-being are also associated with life satisfaction.

Perhaps the true wealth of a nation lies not only in what its economy produces, but also in how well its people live, connect, and thrive.

## View the Full Analysis

[Google Colab Notebook](What_Makes_a_Country_Happy.ipynb)

To reproduce the analysis, obtain the original Excel dataset from the World Happiness Report and upload it when requested by the notebook.

## References

[World Happiness Report](https://worldhappiness.report/)

---

*DSCP Final Project 2026 | National Taiwan Normal University*
