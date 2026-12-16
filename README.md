# Food Waste Prediction & Analysis Platform (India 28-State Edition)

## Project Overview

The Food Waste Prediction & Analysis Platform is a full-stack machine learning and data analytics web application designed to analyse food wastage patterns, economic losses, regional variations and food management practices in India. The platform integrates data analytics, predictive modelling, interactive visualisation and policy simulation into a single web-based system.

The primary objective of this project is to identify the major factors contributing to food waste, predict potential food wastage, estimate associated financial losses and support sustainable food management through data-driven decision-making.

The application is developed using Python, HTML, CSS, JavaScript, FastAPI and SQLite, providing an interactive, responsive and user-friendly analytical environment.

---

## Project Highlights

- 15,000 original food waste records.
- 13,423 cleaned and processed records.
- 10 original dataset columns.
- Six interactive website pages.
- Machine learning-based food waste prediction.
- State-wise and sector-wise food waste analysis.
- Economic loss estimation.
- Interactive policy intervention simulation.
- Dynamic charts and analytical dashboards.
- Searchable dataset explorer.
- SQLite database integration.
- Prediction history and CSV export.
- Professional responsive website design.

---

## Problem Statement

Food waste is a significant economic, environmental and social challenge in India. Large quantities of food are wasted across households, commercial establishments, food distribution networks and other sectors.

Inefficient food management, improper storage, excessive food preparation and inadequate redistribution practices contribute to unnecessary financial losses and resource consumption.

Traditional food waste monitoring methods often lack predictive capabilities and interactive analytical tools. This project addresses these challenges by developing an integrated platform capable of analysing food waste data, identifying patterns, predicting potential wastage and evaluating possible waste reduction strategies.

---

## Project Objectives

- Analyse food waste generation across different Indian states and sectors.
- Identify major contributors to food wastage.
- Evaluate the relationship between food production, consumption and waste.
- Calculate financial losses associated with food wastage.
- Identify regional and seasonal food waste patterns.
- Develop machine learning models for food waste prediction.
- Compare machine learning model performance.
- Simulate food waste reduction and redistribution strategies.
- Provide interactive visualisations for effective decision-making.
- Promote sustainable food management and resource utilisation.

---

## Dataset Information

The project uses an Indian food waste dataset containing 15,000 original records. The dataset includes geographical, operational and economic information related to food waste generation and disposal.

| Dataset Component | Details |
|---|---|
| Original Dataset | 15,000 Records |
| Cleaned Dataset | 13,423 Records |
| Original Columns | 10 |
| Geographic Scope | India |
| Original File Format | Microsoft Excel (.xlsx) |
| Processed File Format | CSV |
| Primary Analysis | Food Waste and Economic Loss |
| Analytical Approach | Data Analytics and Machine Learning |
| Database | SQLite |
| Application Type | Full-Stack Web Application |

The original project concept is designed for India's 28 states. However, the supplied dataset contains records for 12 named states or territories. The current application performs its analysis using the available geographical coverage without generating artificial state-level observations.

---

## Data Cleaning and Preprocessing

Data preprocessing was performed using Python, Pandas and NumPy to improve the quality, consistency and reliability of the dataset.

The preprocessing process includes:

- Identification and treatment of missing values.
- Removal of duplicate records.
- Correction of inconsistent data formats.
- Standardisation of categorical values.
- Date format conversion.
- Numerical data type conversion.
- Identification of invalid observations.
- Validation of food waste quantities.
- Economic loss data validation.
- Preparation of analytical variables.
- Export of the cleaned dataset.

The original dataset is preserved separately to maintain data transparency and reproducibility.

---

## Key Performance Indicators

The application provides key performance indicators to summarise food waste generation and its economic impact.

| Key Performance Indicator | Recorded Value |
|---|---:|
| Total Raw Records | 15,000 |
| Total Cleaned Records | 13,423 |
| Total Food Waste | 798,005.78 kg |
| Recorded Economic Loss | ₹12.88 Crore |
| Overall Food Wastage Rate | 27.12% |

These metrics provide a high-level understanding of the magnitude of food waste and its associated financial impact within the supplied dataset.

---

## Website Features and Modules

### 1. Executive Overview Dashboard

The Executive Overview Dashboard provides a comprehensive summary of food waste performance across the available dataset.

It presents important key performance indicators, regional comparisons, economic loss analysis and historical food waste trends through interactive visualisations.

Key features:

- Total food waste.
- Total economic loss.
- Overall food wastage percentage.
- State-wise food waste analysis.
- Sector-wise food waste distribution.
- Monthly food waste trends.
- Interactive dashboard filters.
- Machine learning performance overview.

This dashboard helps users quickly understand the overall food waste situation and identify major areas of concern.

### 2. Dataset Explorer

The Dataset Explorer allows users to explore the cleaned food waste dataset through an interactive tabular interface.

Users can search, filter and examine individual records without manually opening the original Excel dataset.

Key features:

- Searchable dataset records.
- State-based filtering.
- Sector-based filtering.
- Dataset pagination.
- Cleaned dataset preview.
- CSV file download.
- Structured data presentation.

This module improves data accessibility, transparency and exploratory analysis.

### 3. Exploratory Data Analysis

The Exploratory Data Analysis module focuses on identifying meaningful relationships, patterns and trends within the food waste dataset.

Interactive charts enable users to compare food waste performance across different geographical locations, sectors and disposal practices.

Key features:

- Regional food waste comparison.
- Sector-wise food waste analysis.
- Historical and monthly trends.
- Food disposal method analysis.
- Economic loss distribution.
- Custom dataset upload and analysis.
- Identification of high-waste categories.

This module helps users understand the underlying characteristics and major contributors to food wastage.

### 4. Machine Learning Predictor

The Machine Learning Predictor enables users to estimate potential food wastage based on selected input parameters.

The application uses regression-based machine learning models to analyse historical relationships and generate predictions.

Key features:

- Interactive prediction input form.
- Food waste quantity prediction.
- Estimated economic loss.
- Estimated food wastage percentage.
- Machine learning model comparison.
- Feature contribution analysis.
- Automatic prediction history storage.

This module demonstrates the practical application of predictive analytics in food waste management.

### 5. Policy Simulator

The Policy Simulator allows users to explore potential food waste reduction strategies through interactive what-if scenarios.

Users can adjust intervention levels to evaluate estimated reductions in food wastage and associated economic losses.

Key features:

- Food waste prevention simulation.
- Surplus food redistribution simulation.
- Adjustable intervention levels.
- Estimated food waste reduction.
- Estimated financial savings.
- Scenario comparison.
- Saved policy simulation records.

The simulation results are illustrative estimates intended for analytical exploration rather than validated policy forecasts.

### 6. Prediction History

The Prediction History module maintains a persistent record of machine learning predictions generated through the application.

Prediction records are stored using SQLite, allowing users to review previous analytical results.

Key features:

- Historical prediction records.
- Searchable prediction history.
- State-based filtering.
- Predicted food waste quantities.
- Estimated economic losses.
- Saved simulation scenarios.
- CSV export functionality.

This module supports analytical traceability and organised record management.

---

## Machine Learning Methodology

Machine learning is used to identify relationships between historical food waste observations and relevant input variables.

The machine learning workflow includes data preprocessing, feature preparation, categorical variable encoding, model training, performance evaluation and prediction generation.

### Machine Learning Algorithms

The standard application supports the following regression algorithms:

**Ridge Regression**

A regularised linear regression algorithm used to establish a baseline prediction model and reduce the risk of overfitting.

**Random Forest Regression**

An ensemble learning algorithm that combines multiple decision trees to capture complex and non-linear relationships within the dataset.

**Histogram Gradient Boosting Regression**

A gradient boosting algorithm designed to efficiently model non-linear relationships and improve predictive performance.

The extended project also evaluates the following optional algorithms:

**XGBoost Regression**

An advanced boosting algorithm that sequentially improves prediction performance by reducing previous model errors.

**LightGBM Regression**

A gradient boosting framework designed for efficient training and high-performance predictive modelling.

XGBoost and LightGBM are optional dependencies in the simplified Windows-compatible application.

---

## Machine Learning Model Evaluation

The models are evaluated using regression performance metrics to compare their predictive capabilities.

### Evaluation Metrics

**R-Squared (R²)**

Measures the proportion of variation in food waste explained by the model. Higher values generally indicate a better fit on the evaluation dataset.

**Root Mean Squared Error (RMSE)**

Measures the magnitude of prediction errors. Lower values indicate smaller prediction errors.

**Mean Absolute Error (MAE)**

Measures the average absolute difference between actual and predicted values when included in model evaluation.

### Extended Model Benchmark

| Machine Learning Model | R² Score | RMSE (kg) |
|---|---:|---:|
| LightGBM | 0.9458 | 18.577 |
| Histogram Gradient Boosting | 0.9451 | 18.696 |
| Random Forest | 0.9446 | 18.776 |
| XGBoost | 0.9402 | 19.520 |
| Ridge Regression | 0.9212 | 22.395 |

LightGBM achieved the lowest RMSE in the extended benchmark. The model available for live prediction in the simplified application depends on the installed dependencies and runtime model evaluation.

These results represent the project's reported experimental benchmark and should not be interpreted as independently validated real-world forecasting accuracy.

---

## System Architecture

The platform follows a full-stack architecture that integrates the frontend interface, backend application, machine learning pipeline and database.

### Frontend Layer

The frontend is responsible for website presentation, user interaction and analytical visualisation.

Technologies used:

- HTML5
- CSS3
- JavaScript
- Interactive chart components
- Responsive user interface design

### Backend Layer

The backend handles data processing, machine learning operations, API requests and business logic.

Technologies used:

- Python
- FastAPI
- Uvicorn
- Pandas
- NumPy
- Scikit-learn

### Machine Learning Layer

The machine learning layer performs model training, performance evaluation and predictive analytics.

It receives processed input variables, applies the selected regression model and generates estimated food waste quantities.

### Database Layer

SQLite is used to store analytical records, prediction history and policy simulation results.

The database is created automatically during application startup.

---

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Backend Development and Data Analytics |
| HTML5 | Website Structure |
| CSS3 | Website Styling and Responsive Design |
| JavaScript | Interactive Website Functionality |
| FastAPI | Backend REST API Development |
| Uvicorn | Application Server |
| Pandas | Data Cleaning and Processing |
| NumPy | Numerical Calculations |
| Scikit-learn | Machine Learning |
| XGBoost | Optional Predictive Modelling |
| LightGBM | Optional Predictive Modelling |
| SQLite | Database Management |
| Microsoft Excel | Original Dataset Format |
| CSV | Processed Dataset Storage |
| VS Code | Application Development |
| GitHub | Version Control and Project Documentation |

---

## Project Folder Structure

```text
food_waste_india/
│
├── app.py
├── run.py
├── requirements.txt
├── START_WINDOWS.bat
├── README.md
│
├── data/
│   ├── raw.xlsx
│   └── cleaned.csv
│
└── static/
    ├── index.html
    ├── style.css
    └── app.js
```

### File Description

| File | Description |
|---|---|
| app.py | Main backend application and analytical logic |
| run.py | Application startup script |
| requirements.txt | Required Python dependencies |
| START_WINDOWS.bat | Windows application launcher |
| README.md | Complete project documentation |
| raw.xlsx | Original unprocessed dataset |
| cleaned.csv | Cleaned and processed dataset |
| index.html | Website structure and dashboard interface |
| style.css | Website styling, layout and animations |
| app.js | Frontend interactions and API communication |

---

## Installation and Setup

### Prerequisites

Before running the application, ensure that the following software is installed:

- Python 3.12 or 3.13 recommended.
- Visual Studio Code or another code editor.
- Modern web browser.
- Internet connection for initial dependency installation.

### Step 1: Download the Repository

Download the project repository as a ZIP file from GitHub.

Alternatively, clone the repository using Git if Git is installed.

### Step 2: Extract the Project

Right-click the downloaded ZIP file and select **Extract All**.

Open the extracted `food_waste_india` folder.

Do not execute Python files directly from inside the compressed ZIP archive. The application requires access to the complete dataset and supporting files.

### Step 3: Open the Project in VS Code

Launch Visual Studio Code.

Select File → Open Folder and choose the extracted `food_waste_india` folder.

### Step 4: Create a Virtual Environment

Open the VS Code terminal and execute:

```bash
python -m venv .venv
```

### Step 5: Install Dependencies

For Windows, execute:

```bash
.venv\Scripts\python.exe -m pip install -r requirements.txt
```

### Step 6: Start the Application

```bash
.venv\Scripts\python.exe run.py
```

### Step 7: Access the Website

Open a web browser and navigate to:

http://127.0.0.1:8000

The Food Waste Prediction & Analysis Platform will be accessible through the local application server.

---

## Quick Start for Windows

The application includes a Windows startup file for simplified execution.

1. Download the complete project ZIP file.
2. Extract all project files.
3. Open the extracted project folder.
4. Double-click `START_WINDOWS.bat`.
5. Allow the required dependencies to install.
6. Open http://127.0.0.1:8000.

Keep the terminal window running while using the website.

---

## Troubleshooting

### FileNotFoundError: cleaned.csv

Ensure that the project has been completely extracted and that `data/cleaned.csv` exists inside the project folder.

Do not move `app.py` separately from the supporting files.

### Requirements File Not Found

Open the terminal inside the extracted project folder and check whether `requirements.txt` is available.

```bash
dir
```

Then execute:

```bash
python -m pip install -r requirements.txt
```

### ModuleNotFoundError

Install the project dependencies using the Python interpreter that will execute the application.

### Website Not Opening

Ensure that the application server is running and that the correct browser address is used.

```text
http://127.0.0.1:8000
```

---

## Business Applications

The Food Waste Prediction & Analysis Platform demonstrates potential applications across several industries and organisations.

### Government and Public Administration

The platform can demonstrate how regional food waste trends may be monitored to support resource planning and sustainability initiatives.

### Food Retail and Supermarkets

Retail organisations can use similar analytical approaches to identify excessive food wastage, improve inventory planning and minimise financial losses.

### Restaurants and Hospitality

Food service establishments can analyse historical waste patterns to improve food preparation, demand estimation and surplus food management.

### Food Distribution and Supply Chain

Analytical insights can support more efficient distribution planning and identification of potential waste-related inefficiencies.

### Non-Governmental Organisations

Food redistribution organisations can explore potential surplus food management and redistribution strategies.

### Sustainability Research

Researchers and students can use the platform to explore food waste trends, predictive modelling and sustainable resource management.

---

## Sustainable Development Goals

The project aligns conceptually with the United Nations Sustainable Development Goals.

**SDG 2 – Zero Hunger**

Promotes efficient food resource management and surplus food redistribution.

**SDG 12 – Responsible Consumption and Production**

Encourages sustainable consumption practices and reduction of unnecessary food waste.

**SDG 13 – Climate Action**

Supports awareness of the environmental implications of food waste and the importance of sustainable resource management.

---

## Project Outcomes

The completed project demonstrates the integration of data analytics, machine learning, database management and full-stack web development into a practical analytical application.

Major project outcomes include:

- Transformation of raw data into an analysis-ready dataset.
- Identification of food waste patterns.
- Regional and sector-wise food waste analysis.
- Estimation of economic losses.
- Development of regression-based predictive models.
- Creation of interactive analytical dashboards.
- Implementation of illustrative policy simulations.
- Integration of persistent prediction records.
- Development of a complete local web application.

---

## Future Enhancements

The platform can be further enhanced through the following developments:

- Expanded dataset coverage across all 28 Indian states.
- Integration of verified government food waste datasets.
- Real-time food waste monitoring.
- Interactive geographical heatmaps.
- Advanced time-series forecasting.
- SHAP-based machine learning explainability.
- Carbon emission and environmental impact analysis.
- Cold-storage and transportation efficiency analysis.
- Festival and seasonal demand prediction.
- User authentication and role-based access.
- Automated PDF report generation.
- Cloud deployment.
- Mobile application integration.
- Integration with food donation organisations.

---

## Skills Demonstrated

This project demonstrates practical knowledge and technical skills in:

- Data Analytics
- Exploratory Data Analysis
- Data Cleaning and Transformation
- Data Visualisation
- Statistical Analysis
- Predictive Analytics
- Machine Learning
- Regression Analysis
- Model Performance Evaluation
- Python Programming
- REST API Development
- SQL and Database Management
- Full-Stack Web Development
- Dashboard Development
- Business Intelligence
- Policy Scenario Analysis
- Problem Solving
- Technical Documentation
- Version Control

---

## Limitations

This project is developed for educational, analytical and portfolio demonstration purposes.

The analytical conclusions depend on the quality, accuracy and representativeness of the supplied dataset. The application currently uses the available geographical coverage rather than complete observations from all 28 Indian states.

Machine learning predictions are estimates based on historical data patterns. Policy simulation results represent hypothetical scenarios and should not be treated as guaranteed outcomes or official government recommendations.

---

## Conclusion

The Food Waste Prediction & Analysis Platform demonstrates how data analytics, machine learning and modern web technologies can be combined to address an important sustainability challenge.

By integrating interactive dashboards, predictive modelling, economic loss analysis, dataset exploration and policy simulation, the platform provides a structured approach to understanding food waste patterns and exploring potential waste reduction strategies.

This project highlights the practical application of analytical thinking, predictive intelligence, software development and data-driven decision-making in solving real-world business and sustainability problems.

---

## Project Category

Data Analytics | Machine Learning | Artificial Intelligence | Full-Stack Web Development | Business Intelligence | Sustainability Analytics

---

## Keywords

Food Waste Analysis, Food Waste Prediction, Indian Food Waste, Python, Machine Learning, Data Analytics, FastAPI, SQLite, Random Forest, LightGBM, XGBoost, Predictive Analytics, Economic Loss Analysis, Policy Simulation, Interactive Dashboard, Sustainability, Business Intelligence, Full-Stack Development.

---

**Transforming food waste data into actionable insights for a more sustainable future.**
:::
