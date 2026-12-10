# Apple Financial Document Analysis Agent
![Financial Document Analysis Agent Architecture](agent_architecture.png)

## Project Overview

The **Financial Document Analysis Agent** is an AI-powered system developed to analyze Apple's annual financial reports (10-K) for the fiscal years 2023, 2024, and 2025.

The agent processes financial documents, retrieves relevant information, performs financial calculations, and generates structured financial analysis reports.

This project was developed as part of the CSC3173 – Artificial Intelligence Programming Assignment 02 at the University of Peradeniya.

## Objectives

- Analyze Apple's financial performance using annual reports.
- Retrieve relevant financial information from PDF documents.
- Perform accurate financial calculations using Python tools.
- Identify important revenue trends and product contributions.
- Analyze regional financial performance.
- Generate structured financial reports with visualizations.

## Agent Architecture

The Financial Document Analysis Agent follows an iterative agent workflow.

1. **Document Processing** – Process financial PDF documents.
2. **Semantic Retrieval** – Retrieve relevant information based on user questions.
3. **Financial Retrieval Tool** – Extract financial information.
4. **Financial Calculation Tool** – Perform financial calculations using Python.
5. **Report Generation Tool** – Generate structured reports and visualizations.

The planner determines the next action and controls the agent workflow until the task is completed.

## Key Features

- Financial document analysis.
- Semantic information retrieval.
- Revenue comparison across financial years.
- Percentage and absolute revenue change calculations.
- Product category revenue contribution analysis.
- Regional revenue growth analysis.
- Automated financial report generation.
- Data visualization.

## Analysis Questions

The agent supports financial questions such as:

1. How did Apple's total net sales revenue change between 2023 and 2025?
2. Which product category contributed the most revenue in the latest year?
3. Which geographic region experienced the highest net sales growth from 2024 to 2025?

## Technologies

- Python
- Jupyter Notebook
- Artificial Intelligence
- Natural Language Processing
- Semantic Retrieval
- Financial Data Analysis
- Data Visualization

See the notebook for the actual implementation and required Python packages.

## Project Files

| File | Description |
|---|---|
| `Financial_Analysis_Agent.ipynb` | Complete Financial Document Analysis Agent |
| `apple_financial_report.pdf` | Generated financial analysis report |

## Generated Output

The system generates a financial analysis report containing:

- Financial analysis summaries.
- Revenue comparison tables.
- Product category contribution charts.
- Regional revenue growth charts.
- Supporting financial evidence.

## How to Run

1. Clone or download this repository.
2. Open the Jupyter Notebook in Jupyter Notebook or Google Colab.
3. Install the required dependencies specified in the notebook.
4. Provide the required Apple annual report PDF documents.
5. Execute the notebook cells.
6. Ask financial questions and generate analysis reports.

## Data Sources

Apple Inc. Annual Reports (Form 10-K):

- Fiscal Year 2023
- Fiscal Year 2024
- Fiscal Year 2025

These documents serve as the primary knowledge sources for the agent.

## Author

**E.A.T. Buddhi Dhananjana** |
Undergraduate |B.Sc.(Hons) Data Science |
Department of Statistics & Computer Science  
Faculty of Science  
University of Peradeniya



*Academic Project – CSC3173: Artificial Intelligence (2024/25)*
