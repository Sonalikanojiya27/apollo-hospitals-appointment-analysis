# apollo-hospitals-appointment-analysis
# Apollo Hospitals – Appointment No-Show and Patient Engagement Analysis

## Project Overview

Apollo Hospitals operates across 15 cities in India, offering in-clinic consultations, video consultations, and home visits. Patients can book appointments through multiple channels, including the Apollo App, website, call centre, walk-ins, and partner applications.

Appointment no-shows pose a significant operational challenge, affecting doctor utilisation, hospital revenue, and patient health outcomes.

This project focuses on performing Exploratory Data Analysis (EDA) using Python to understand appointment booking behaviour, identify patterns behind patient no-shows, evaluate patient engagement, and analyse financial performance.

The objective is to generate actionable business insights that can help improve appointment attendance, optimise doctor utilisation, strengthen patient engagement, and support better operational decision-making.

## Dataset Overview

The project uses two datasets:

- **apollo_appointments_fact.csv:** 75,000 records and 52 columns, with each row representing an individual patient appointment.
- **apollo_doctors_dim.csv:** 320 records and 15 columns, containing doctor-level information.

The datasets are connected using `doctor_id` to incorporate doctor-related attributes such as experience and ratings into the analysis.

## Tools & Technologies

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn

## Key Analytical Areas

- Appointment booking behaviour and trends
- Patient no-show patterns
- Patient engagement and booking channels
- Doctor-level appointment analysis
- Financial and revenue performance
- Actionable business recommendations
