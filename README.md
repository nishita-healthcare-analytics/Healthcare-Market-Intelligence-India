# Healthcare Market Intelligence – India

### Analysis of Healthcare Expenditure and Government Hospital Infrastructure

An independent healthcare analytics project integrating Excel, SQL, Python, Power BI, and Generative AI to explore healthcare expenditure growth and government hospital infrastructure across Indian States and Union Territories.

## 1. Project Overview

This project examines regional variations in healthcare expenditure growth and government hospital infrastructure across India. It combines data preparation, statistical analysis, interactive visualisation, and AI-assisted interpretation to generate meaningful insights from healthcare datasets.

## 2. Project Objectives

- Analyse healthcare expenditure growth across Indian States and Union Territories.
- Examine the distribution of government hospitals and hospital beds.
- Compare rural and urban healthcare infrastructure.
- Explore the relationship between expenditure growth and hospital infrastructure.
- Develop interactive Power BI dashboards.
- Integrate Generative AI for analytical summaries and natural-language question answering.

## 3. Tools and Technologies

- **Microsoft Excel:** Data inspection, cleaning, and preliminary analysis.
- **SQL Server:** Data querying and integration.
- **Python:** Data processing, statistical analysis, and chart generation.
- **Pandas:** Data manipulation and analysis.
- **Power BI:** Interactive dashboard development.
- **Google Gemini API:** AI-assisted summaries and interactive Q&A.
- **Jupyter Notebook:** Python development environment.

## 4. Data Sources

1. **Reserve Bank of India (RBI):** State-wise expenditure on Medical and Public Health, Family Welfare, and related expenditure categories.
2. **RBI Handbook of Statistics on Indian States 2024–25:** Table 17, State-wise Number of Government Hospitals and Beds.
3. **Central Bureau of Health Intelligence (CBHI):** National Health Profile, the underlying source for the hospital infrastructure data.

The hospital infrastructure figures refer to 31 December 2022. The expenditure dataset covers 2022–23, 2023–24 (Revised Estimates), and 2024–25 (Budget Estimates).

## 5. Methodology

The project followed an end-to-end analytics workflow:

1. Data collection and inspection.
2. Data cleaning and preparation using Excel.
3. Dataset integration and querying using SQL.
4. Data processing and statistical analysis using Python.
5. Correlation and R-squared analysis.
6. Chart generation and analytical summaries.
7. Interactive dashboard development using Power BI.
8. Gemini API integration for AI-assisted analysis and question answering.

## 6. Key Findings

The integrated analytical dataset contained 31 matched State/UT records.

| Indicator | Finding |
|---|---|
| Highest healthcare expenditure growth | Rajasthan |
| Highest total government hospital beds | Tamil Nadu |
| Highest average beds per government hospital | NCT Delhi |
| Total government hospital beds in matched dataset | 880,307 |
| Correlation coefficient | -0.180 |
| R-squared | 0.032 |

The correlation indicates a weak negative association. The R-squared value suggests that the linear relationship explains approximately 3.2% of the variation in the analysed outcome. These results do not establish causation.

## 7. Power BI Dashboards

The project includes two dashboard pages:

**Dashboard 1: Healthcare Infrastructure Overview – India**

Presents key indicators for government hospitals and hospital beds across 36 States and Union Territories.

**Dashboard 2: Rural vs Urban Healthcare Infrastructure – India**

Compares rural and urban government hospitals and hospital beds across States and Union Territories.

Dashboard files and screenshots are available in the `dashboard` and `visuals` folders.

## 8. Generative AI Integration

Google Gemini API was integrated into the Python notebook to provide:

- AI-assisted executive summary generation.
- An interactive healthcare question-and-answer assistant.
- Data-grounded responses based on the project's analytical findings.

The assistant uses supplied project data and instructions designed to reduce unsupported claims and avoid misleading causal interpretations.

## 9. Project Limitations

- The integrated analysis covers 31 matched State/UT records, while the original infrastructure dataset contains 36 records.
- The expenditure and infrastructure datasets represent different reporting periods.
- The observed correlation is weak and has limited explanatory power.
- The analysis focuses on government hospitals and beds, not the entire healthcare system.
- AI-generated responses may require verification and depend on API availability.

## 10. Repository Structure

```text
Healthcare-Market-Intelligence-India/
│
├── dashboard/
├── report/
├── visuals/
├── Healthcare_Market_Intelligence_Python.ipynb
├── Healthcare_Market_Intelligence_Key_Findings.csv
└── Healthcare_Market_Intelligence_Python_Output.csv
```

## 11. Project Report

The detailed project report is available in the `report` folder in PDF and Word formats.

## 12. Author

**Nishita Hazarika**  
M.Sc. Biochemistry  
Independent Healthcare Analytics Portfolio Project
