# Video Game Sales Analysis

**Market Research | Sales Analytics | Statistical Analysis**

![Python](https://img.shields.io/badge/Python-0B2948?style=flat-square&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-0B2948?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-0B2948?style=flat-square&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-0B2948?style=flat-square)
![SciPy](https://img.shields.io/badge/SciPy-0B2948?style=flat-square)
![Market & Sales Analytics](https://img.shields.io/badge/Market_%26_Sales_Analytics-CB942F?style=flat-square)

---

## ✦ Project Overview

This project explores historical video game sales to identify market trends, consumer preferences and business opportunities.

The main goal is to support marketing campaign planning for 2017 for Ice, a fictional online video game retailer.

The analysis focuses on gaming platforms, genres, regional sales, critic scores and user ratings.

## ✦ Business Objectives

- Identify platforms with strong sales performance.
- Understand platform life cycles and market trends.
- Compare consumer preferences across regions.
- Analyse the relationship between ratings and sales.
- Perform statistical hypothesis testing.
- Develop recommendations for marketing campaigns.

## ✦ Dataset

The dataset used in this project is `games.csv`, provided during the TripleTen Data Analytics Bootcamp.

| Indicator | Result |
|---|---:|
| Original records | 16,715 |
| Original variables | 11 |
| Historical period | 1980–2016 |
| Main analysis period | 2013–2016 |
| Records in the selected period | 2,233 |
| Statistical hypothesis tests | 2 |

The dataset includes game titles, platforms, release years, genres, regional sales, critic scores, user scores and ESRB ratings.

Sales are measured in millions of units, not revenue or profit.

## ✦ Tools & Technologies

| Tool | Purpose |
|---|---|
| Python | Data analysis |
| Pandas | Data cleaning and manipulation |
| NumPy | Numerical operations |
| Matplotlib | Data visualisation |
| SciPy | Statistical hypothesis testing |
| Jupyter Notebook | Analysis and documentation |

## ✦ Analysis Process

1. Data inspection and preprocessing.
2. Missing value and duplicate analysis.
3. Data type conversion.
4. Total sales calculation.
5. Exploratory data analysis.
6. Platform and genre comparison.
7. Regional market analysis.
8. Correlation analysis.
9. Statistical hypothesis testing.
10. Business recommendations.

## ✦ Key Findings

### Platform Performance

Between 2013 and 2016, PlayStation 4 recorded the highest total sales among the platforms analysed, with 314.14 million units.

| Platform | Total sales (million units) |
|---|---:|
| PlayStation 4 | 314.14 |
| PlayStation 3 | 181.43 |
| Xbox One | 159.32 |
| Nintendo 3DS | 143.25 |
| Xbox 360 | 136.80 |

### Regional Market Analysis

| Platform | North America | Europe | Japan |
|---|---:|---:|---:|
| PS4 | 24.84% | 35.97% | 11.34% |
| 3DS | 8.73% | 7.89% | 48.17% |
| PS3 | 14.51% | 17.29% | 16.59% |

North America and Europe showed similar market preferences, with strong sales for PlayStation and Xbox platforms.

Japan showed a different market profile, with Nintendo 3DS and Role-Playing games leading their respective categories.

### Genre Performance

Action was the most common genre in the selected period.

However, Shooter games had the highest average and median sales, showing that the number of releases does not necessarily reflect sales performance.

### Correlation Analysis

| PS4 score type | Correlation with sales |
|---|---:|
| Critic scores | 0.407 |
| User scores | -0.032 |

Critic scores showed a moderate positive correlation with PS4 sales, while user scores showed almost no correlation.

Correlation does not imply causation.

## ✦ Statistical Hypothesis Testing

Two Welch's t-tests were performed using a significance level of 5%.

| Comparison | P-value | Result |
|---|---:|---|
| Xbox One vs. PC | 0.1476 | Fail to reject H0 |
| Action vs. Sports | 1.45 × 10^-20 | Reject H0 |

The analysis did not find sufficient statistical evidence of a difference between the average user scores of Xbox One and PC.

However, a statistically significant difference was found between the average user scores of Action and Sports games.

## ✦ Business Recommendations

- Consider PlayStation 4 for marketing campaigns in North America and Europe.
- Explore Xbox One as an additional campaign opportunity.
- Focus on Nintendo 3DS and Role-Playing games for the Japanese market.
- Adapt marketing strategies to regional consumer preferences.
- Consider critic scores as an additional indicator when analysing PS4 sales.

These recommendations were developed for the historical business scenario of 2017.

## ✦ Skills Developed

- Data cleaning and preprocessing
- Exploratory data analysis (EDA)
- Market research
- Sales analysis
- Regional market segmentation
- Correlation analysis
- Statistical hypothesis testing
- Data-driven business recommendations

## ✦ Limitations

- The dataset contains historical information up to 2016.
- Data from 2016 may be incomplete.
- Some critic scores, user scores and release years are missing.
- Sales volume does not provide information about revenue or profitability.
- The results do not represent the current video game market.

## ✦ Future Improvements

- Include more recent video game sales data.
- Explore additional regional markets.
- Develop an interactive dashboard for sales monitoring.
- Analyse revenue and profitability if financial data becomes available.

## ✦ Project Files

- [Jupyter Notebook — Complete Analysis](analise_vendas_videojogos.ipynb)
- [Dataset — Video Game Sales](games.csv)
- [Python Dependencies](requirements.txt)

## ✦ How to Run the Project

Clone the repository:

```bash
git clone https://github.com/ramalhoisa/video-game-sales-analysis.git
```

Open the project folder:

```bash
cd video-game-sales-analysis
```

Install the required libraries:

```bash
python -m pip install -r requirements.txt
```

Open Jupyter Notebook:

```bash
jupyter notebook
```

Open `analise_vendas_videojogos.ipynb` and run all cells in order.

The notebook and `games.csv` must be in the same folder.

## ✦ About the Author

**Isabella Ramalho Daniel | Junior Data Analyst**

This academic project was developed during the TripleTen Data Analytics Bootcamp, with a focus on market research, sales analysis and statistical hypothesis testing.

[![GitHub](https://img.shields.io/badge/GitHub-0B2948?style=flat-square&logo=github&logoColor=white)](https://github.com/ramalhoisa)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0B2948?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/ramalhoisa)

---

<p align="center">
  ⭐ <i>Keep moving forward.</i>
</p>

