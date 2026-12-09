# Ecommerce-Consumer-Behavior-Analysis
Python-based exploratory data analysis of e-commerce consumer behaviour, purchasing patterns, customer loyalty and marketing influence.

## Project Overview

This project focuses on analyzing **e-commerce consumer behavior** to understand customer **purchasing patterns, spending habits, product preferences, shopping behavior, and marketing influence**.

The analysis uses **Python** for data cleaning and **Exploratory Data Analysis (EDA)**, followed by **Microsoft Power BI** for interactive dashboard development and business insights.

The project aims to identify meaningful patterns in customer behavior and translate data-driven findings into **actionable business recommendations** that can support better marketing strategies, customer engagement, and business decision-making.

- **Domain:** E-Commerce | Retail | Consumer Behavior Analytics
- **Tools & Technologies:** Python, Pandas, NumPy, Matplotlib, Seaborn, Microsoft Power BI

## Business Problem

In the competitive **e-commerce industry**, understanding customer behavior is essential for improving **sales performance, customer satisfaction, and marketing effectiveness**.

Businesses generate valuable customer data through online shopping activities, but identifying meaningful patterns from this data can be challenging.

This project addresses the following **business questions**:

- **Purchasing Patterns:** What are the purchasing patterns and spending behaviors of customers?
- **Demographic Analysis:** How do factors such as age, gender, and income relate to purchasing behavior?
- **Time-Based Trends:** Are there any monthly, quarterly, or day-wise purchasing trends?
- **Shopping Preferences:** How do shopping channels, devices, and payment methods influence customer preferences?
- **Customer Satisfaction:** How does customer satisfaction vary across product categories?
- **Purchase Decision Behavior:** How do product research time, purchase decision speed, discount sensitivity, and marketing influence relate to purchase behavior?

The analysis aims to uncover meaningful patterns and provide **actionable business insights** to support data-driven decision-making.

## Project Objectives

1. **Evaluate overall customer purchasing patterns** by analyzing purchase amounts, purchase frequency, and product category preferences to understand customer spending behaviour.

2. **Examine demographic differences in consumer spending** to identify how age, gender, income level, and occupation influence purchasing patterns.

3. **Identify seasonal and time-based purchasing patterns** by analyzing purchase dates to understand monthly, quarterly, and day-wise variations in consumer purchases.

4. **Compare customer purchasing preferences across sales channels** to evaluate Online, In-Store, and Mixed shopping behaviour, including device usage and payment preferences.

5. **Assess customer experience and product return patterns** by examining product ratings, customer satisfaction, brand loyalty, and return behaviour across product categories.

6. **Analyze customer purchase decision-making behaviour** by examining product research time, decision-making time, discount sensitivity, and marketing influence to understand factors associated with purchase intent.
## Dataset Description

The dataset used in this project contains information about **e-commerce customer demographics, purchasing behaviour, shopping preferences, customer experience, and marketing influence**.

It provides insights into consumer purchasing patterns and decision-making behaviour, supporting exploratory data analysis and business intelligence reporting.

### Dataset Details

| Attribute | Description |
|---|---|
| **Dataset Name** | E-Commerce Consumer Behavior Analysis Dataset |
| **Data Source** | [Mendeley Data](https://data.mendeley.com/datasets/5p26b3dmd9/) |
| **File Format** | CSV |
| **Number of Records** | 1,000 |
| **Number of Columns** | 28 |
| **Time Period** | 2024 |
| **Geographical Coverage** | India |
| **Domain** | E-Commerce and Retail Analytics |

### Key Data Categories

The dataset includes the following information:

- **Customer Demographics:** Age, gender, income level, and occupation.
- **Purchasing Behaviour:** Purchase amount, purchase frequency, and product category.
- **Shopping Preferences:** Shopping channel, device usage, and payment methods.
- **Customer Experience:** Product ratings, customer satisfaction, and brand loyalty.
- **Marketing Influence:** Social media influence, engagement with advertisements, and discount sensitivity.
- **Purchase Decision Behaviour:** Product research time and time taken to make purchase decisions.

## Tools & Technologies

The following tools and technologies were used for data preparation, exploratory data analysis, visualization, and business intelligence reporting.

| Tool / Technology | Purpose |
|---|---|
| **Python** | Data cleaning, transformation, and exploratory data analysis |
| **Pandas** | Data manipulation, handling missing values, and data preparation |
| **NumPy** | Numerical operations and statistical calculations |
| **Matplotlib** | Data visualization and graphical representation |
| **Seaborn** | Statistical data visualization and pattern analysis |
| **Jupyter Notebook** | Python development and execution of analytical workflows |
| **Microsoft Power BI** | Interactive dashboard development and business insights |

### Key Skills Demonstrated

- **Data Cleaning & Preprocessing**
- **Exploratory Data Analysis (EDA)**
- **Data Transformation & Feature Engineering**
- **Statistical Analysis**
- **Data Visualization**
- **Business Intelligence & Dashboard Development**
- **Data-Driven Business Recommendations**

## Data Cleaning & Preparation

Data cleaning and preprocessing were performed using **Python and Pandas** to improve data quality and prepare the dataset for exploratory data analysis and Power BI reporting.

### Data Cleaning Steps

1. **Data Inspection**
   - Examined dataset structure, dimensions, and column data types.
   - Identified missing values and duplicate records.
   - Reviewed data distributions and unique categorical values.

2. **Missing Value Treatment**
   - Replaced all Identified **247 missing values** in `Social_Media_Influence` with **"Unknown"** instead of mode imputation to avoid introducing bias.
   - Replaced all **256 missing values** in `Engagement_with_Ads` with **"Unknown"** to preserve customer records without making assumptions about advertising engagement.

   **Result:** All identified missing values were handled without removing customer records.

3. **Column Renaming**
   - Renamed `Time_Spent_on_Product_Research(hours)` to `Research_Time_Hours` for improved readability.

4. **Data Type & Date Formatting**
   - Converted `Time_of_Purchase` into an appropriate date format.
   - Extracted relevant date components for time-based analysis.

5. **Feature Engineering**
   - Created additional analytical columns to support customer segmentation and purchasing behaviour analysis:
     - `Age_Group`
     - `Income_Category`
     - `Purchase_Amount_Category`
     - `Purchase_Frequency_Group`
     - `Purchase_Month`
     - `Purchase_Quarter`
     - `Purchase_Weekday`
     - `Satisfaction_Group`
     - `Return_Category`
     - `Discount_Sensitivity_Group`
     - `Shopping_Device_Category`
     - `Purchase_Decision_Speed`

6. **Categorical Data Transformation**
   - Grouped customer age, income, purchase amount, and purchase frequency into meaningful categories.
   - Standardized discount sensitivity into **Low, Medium, and High** categories.
   - Categorized shopping devices into **Smartphone, Tablet, and Laptop**.
   - Classified purchase decision speed based on `Time_to_Decision`.

The cleaned dataset was used for further exploratory analysis and Power BI dashboard development.

## Exploratory Data Analysis (EDA)

Exploratory Data Analysis was performed using **Python, Pandas, Matplotlib, and Seaborn** to understand customer behaviour, identify patterns, and explore relationships between different variables.

The analysis covered the following areas:

### 1. Customer Purchasing Patterns
- Analyzed purchase amounts and purchase frequency.
- Examined customer preferences across product categories.
- Explored overall customer spending behaviour.

### 2. Demographic Analysis
- Examined purchasing behaviour across different age groups and genders.
- Analyzed spending patterns based on income levels and occupation.
- Explored demographic differences in customer purchasing behaviour.

### 3. Time-Based Purchasing Trends
- Analyzed purchasing patterns across months and quarters.
- Examined day-wise variations in customer purchases.
- Explored time-based trends in purchasing activity.

### 4. Shopping Channel & Payment Preferences
- Compared Online, In-Store, and Mixed shopping behaviour.
- Examined device usage across shopping preferences.
- Analyzed customer payment method preferences.

### 5. Customer Experience & Return Behaviour
- Examined product ratings and customer satisfaction.
- Compared customer satisfaction across product categories.
- Explored brand loyalty and return-related patterns.

### 6. Purchase Decision-Making Behaviour
- Analyzed product research time and time taken to make purchase decisions.
- Explored discount sensitivity and marketing influence.
- Examined factors associated with customer purchase intent.

## Data Modeling & Power BI Dashboard

### 8.1 Data Modeling & Preparation

The cleaned dataset was imported into **Microsoft Power BI** for further data preparation, modeling, and visualization.

The following activities were performed:

- Imported the cleaned CSV dataset into Power BI.
- Reviewed column names and data types to ensure consistency.
- Organized numerical and categorical fields for analytical reporting.
- Used the prepared dataset and engineered features to support customer segmentation and business analysis.
- Created the data structure required for interactive dashboard development.

The following image illustrates the data model used for the Power BI analysis.

![Power BI Data Model](images/Data%20modelling.PNG)

### 8.2 Power BI Dashboard Development

Developed an interactive **Power BI dashboard** to present customer purchasing patterns, demographic insights, shopping preferences, customer experience, and purchase decision-making behaviour.

#### Key Performance Indicators (KPIs)

The dashboard includes the following key metrics:

- **Total Customers**
- **Total Purchase Amount**
- **Average Purchase Amount**
- **Average Purchase Frequency**
- **Average Customer Satisfaction**
- **Average Product Rating**

#### Interactive Filters (Slicers)

Implemented interactive slicers to enable users to explore customer purchasing behaviour across different segments:

- Gender
- Age Group
- Income Category
- Product Category
- Shopping Channel

#### Dashboard Visualizations

The dashboard presents key analytical findings through visualizations covering:

- Customer purchasing patterns and spending behaviour.
- Demographic differences in customer spending.
- Monthly, quarterly, and day-wise purchasing trends.
- Shopping channel, device, and payment preferences.
- Customer satisfaction and product return patterns.
- Product research time, purchase decision speed, discount sensitivity, and marketing influence.

The interactive dashboard enables users to filter customer segments, compare purchasing patterns, and derive meaningful business insights.

### Power BI Dashboard

The following image presents the interactive E-Commerce Consumer Behavior Analysis dashboard.

![E-Commerce Consumer Behavior Dashboard](images/Dashboard.PNG)

## Key Insights & Findings

The analysis revealed meaningful patterns in customer purchasing behaviour, demographic spending, shopping preferences, customer experience, and purchase decision-making.

### 1. Customer Purchasing Patterns
- Analyzed customer spending behaviour based on purchase amount and purchase frequency.
- Identified purchasing preferences across different product categories.

### 2. Demographic Analysis
- Examined differences in purchasing behaviour across age groups, gender, income levels, and occupation.
- Identified variations in customer spending patterns across demographic segments.

### 3. Time-Based Purchasing Trends
- Evaluated monthly, quarterly, and day-wise purchasing patterns.
- Identified variations in customer purchasing activity over time.

### 4. Shopping Channel & Payment Preferences
- Compared customer preferences across Online, In-Store, and Mixed shopping channels.
- Examined device usage and payment method preferences.

### 5. Customer Experience & Return Behaviour
- Compared average customer satisfaction across product categories.
- Examined product ratings, brand loyalty, and return-related patterns.

### 6. Purchase Decision-Making Behaviour
- Analyzed the relationship between product research time and purchase decision-making time.
- Explored discount sensitivity and marketing influence in relation to purchase intent.

## Business Recommendations

Based on the customer behavior analysis, the following recommendations can help e-commerce businesses improve customer engagement, shopping experience, and business performance.

1. **Optimize Product Category Strategies**
   - Use purchasing patterns and category preferences to identify products that require greater marketing focus.
   - Develop targeted promotional strategies based on customer demand.

2. **Implement Customer Segmentation**
   - Use demographic insights such as age, gender, income, and occupation to develop relevant customer segments.
   - Tailor marketing campaigns to different customer groups.

3. **Improve Marketing Campaign Timing**
   - Use monthly, quarterly, and day-wise purchasing trends to plan promotional campaigns.
   - Align marketing activities with observed customer purchasing patterns.

4. **Enhance Shopping Channel Experience**
   - Optimize the shopping experience across Online, In-Store, and Mixed channels.
   - Consider device usage and payment preferences when improving customer convenience.

5. **Improve Customer Satisfaction and Loyalty**
   - Monitor customer ratings and satisfaction across product categories.
   - Identify areas for improvement in customer experience and strengthen customer retention strategies.

6. **Strengthen Purchase Decision Engagement**
   - Provide relevant product information to support customers during product research.
   - Explore targeted discounts and marketing engagement strategies based on customer preferences and purchase decision behaviour.

## Conclusion

This project demonstrates an end-to-end data analytics workflow, covering **data cleaning, feature engineering, descriptive statistical analysis, exploratory data analysis, and interactive dashboard development**.

Using **Python and Microsoft Power BI**, the project explored customer purchasing patterns, demographic differences, shopping preferences, customer experience, and purchase decision-making behaviour.

The analysis helped transform raw customer data into meaningful insights and business recommendations that can support data-driven decision-making in the e-commerce industry.

This project strengthened practical skills in **data preparation, statistical analysis, data visualization, and business intelligence reporting**.

## Repository Structure

```text
Ecommerce-Consumer-Behavior-Analysis/
│
├── images/
│   ├── Data modelling.PNG
│   └── Dashboard.PNG
│
├── data/
│   ├── Ecommerce_Consumer_Behavior_Analysis_Data.csv
│   └── ecommerce_cleaned.csv
│
├── notebooks/
│   └── Ecommerce_Consumer_Behavior_Analysis.ipynb
│
├── README.md
└── .gitignore
