# Project-1
This repository includes the files for Project 1.

Project Goals: The goal of this project is to analyze AirPurple quality monitoring data collected across Nebraska from February 2024 through March 2025 to evaluate pollutant concentrations, identify locations with elevated pollution, assess compliance with EPA NAAQS and AQI health standards, and determine how temperature, humidity, elevation, and geographic location influence air quality. 

Project Tasks:

To achieve the project goals, our group has identified the following key tasks to be completed:

Task 1: Data Extraction and Organization
AirPurple sensor data and supporting EPA AQI reference tables will be obtained and imported into Python using Pandas. Raw CSV files will be compiled and organized for analysis including verification of timestamps, sensor names, and pollutant fields. As a deliverable, our team will include raw data files and the compiled dataset. 

Task 2: Data Cleaning and Preparation
Data will be cleaned to remove incomplete or erroneous entries. Pollutant values will be converted to numeric types, Temperature and humidity will be categorized into client-specified bins. All steps will be completed using filtering, type conversion, and formatting in Python. A deliverable our team will submit will be the cleaned CSV and preprocessing code. 

Task 3: Statistical Summary by Sensor
Mean, median, maximum, and standard deviation of VOC, PM2.5, and PM10 will be computed and grouped by sensor using groupby aggregation and descriptive statistics. The five locations with the highest mean and median concentrations will be identified. Deliverables that will be submitted are the summary tables and ranked hotspot list. 

Task 4: Maximum Event Identification
Dates and locations of maximum pollutant concentrations will be determined for each pollutant using sorting and filtering time-series data with extraction of timestamps. Deliverable will be a table of peak values with corresponding dates and sensors. 

Task 5: Environmental Effects Analysis
Pollutant concentrations will be compared across temperature and humidity categories to assess relationships between meteorological conditions and air quality using grouped averages, comparative statistics, and visualizations. Deliverable will be plots and summary interpretation. 

Task 6: AQI Health Risk Evaluation
PM2.5 and PM10 values will be compared with EPA AQI thresholds to identify periods classified as "Unhealthy for Sensitive Groups" or worse. Dates and locations of exceedances will be reported. Both will be completed utilizing AQI conversion and threshold filtering. Deliverables will be AQI exceedance table and timeline. 

Task 7: Exploratory Cause Assessment
Potential causes for extreme pollution events will be investigated using publicly available weather, wildfire smoke, and emissions information. Tasks will be completed using literature and external data review. Deliverable is a written discussion with references. 

Task 8: Altitude Analysis
Sensor elevation will be evaluated to determine whether altitude correlates with pollutant concentrations. Tasks will be completed using correlation and grouped statistical analysis. Deliverable will be a correlation summary. 
## Repo Structure
The repository includes the following files:
- [Raw Data](AirQuality_Daily_StudentVersion.csv)
- [Notebook](Project_1_Lab_3.ipynb)
