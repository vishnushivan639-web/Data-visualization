# Week 13: Hotel Booking Demand Understanding, Cleaning & Reservation Analytics

## Project Overview
This project focuses on understanding hotel booking demand using Python and data analysis techniques. The Hotel Booking Demand Dataset is used to analyze reservation patterns, cancellation behavior, lead time, guest details, and hotel pricing.

## Objectives
- Understand reservation status and cancellation patterns.
- Identify and handle missing values.
- Remove duplicate records.
- Perform feature engineering.
- Analyze reservation and cancellation percentages.
- Detect outliers using the IQR method.
- Generate a cleaned dataset and summarize findings.

## Tools & Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Tasks Performed

### Task 1: Dataset Exploration
- Loaded the Hotel Booking Demand Dataset using Pandas.
- Displayed the first and last five records.
- Identified the number of rows and columns.
- Examined column names and data types.
- Generated descriptive statistics.
- Analyzed reservation status attributes such as `is_canceled` and `is_repeated_guest`.
- Visualized the `lead_time` distribution.

### Task 2: Data Cleaning
- Identified missing values across all columns.
- Handled missing values in `country`, `agent`, and `company`.
- Replaced missing categorical values with `"Unknown"`.
- Handled missing values in `children`.
- Checked and removed duplicate records.
- Identified invalid values in relevant numerical columns.
- Verified the cleaned dataset.

### Task 3: Feature Engineering
Created two new features:

- **total_stay_duration:** Calculated using weekend nights and week nights.
- **total_guests:** Calculated using adults, children, and babies.

Verified the newly created columns in the updated dataset.

### Task 4: Reservation Analytics
- Calculated total reservations.
- Identified canceled and non-canceled reservations.
- Calculated the overall cancellation percentage.
- Compared cancellation percentages between City Hotel and Resort Hotel.
- Analyzed booking patterns based on hotel type.
- Studied the relationship between lead time and reservation cancellations.

### Task 5: Outlier Detection
- Detected outliers in `lead_time` using the Interquartile Range (IQR) method.
- Detected outliers in `adr` (Average Daily Rate) using the IQR method.
- Calculated lower and upper bounds.
- Counted the identified outliers.
- Evaluated whether outliers should be retained, capped, or removed.

## Key Features
- Missing value handling
- Duplicate record removal
- Feature engineering
- Reservation analytics
- Cancellation percentage analysis
- Hotel type comparison
- IQR-based outlier detection
- Data visualization

## Deliverables
- Cleaned Hotel Booking Demand Dataset (`hotel_bookings_cleaned.csv`)
- Python notebook containing all analysis steps
- Newly engineered features
- Cancellation percentage analysis for City Hotel and Resort Hotel
- Outlier detection results for lead time and ADR
- Brief summary of findings

## Conclusion
This project provides insights into hotel reservation patterns, customer booking behavior, and cancellation trends. Data cleaning and feature engineering improve dataset quality, while reservation analytics and outlier detection help understand hotel demand and support better revenue and operational planning.

## Author
**Vishnu Lakshmi.A**
