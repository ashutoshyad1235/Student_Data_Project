# Student Performance Data Handling and Analysis System

## Project Overview

This project is developed using Python and the Pandas library. The main purpose of this project is to perform data handling and analysis on a student dataset. It includes loading the dataset, cleaning invalid data, transforming the data, analyzing student performance, and generating reports.

The project is divided into different modules so that each task is easy to understand and manage.

## Objectives

* Read data from a CSV file.
* Clean missing, duplicate and invalid records.
* Create new columns such as Grade, Result and Performance Score.
* Filter students based on different conditions.
* Perform statistical analysis on the dataset.
* Generate reports and save the processed data.

## Technologies Used

* Python
* Pandas
* CSV File

## Project Structure

Student_Data_Project/

* data/

  * student_dataset_v2.csv

* output/

  * cleaned_data.csv
  * toppers.csv
  * failed_students.csv
  * low_attendance.csv
  * high_study_hours.csv
  * report.csv

* src/

  * load_data.py
  * clean_data.py
  * transform.py
  * analyze.py
  * report.py

* main.py

* README.md

## Features

* Load student dataset.
* Display dataset information.
* Clean duplicate and invalid records.
* Generate grades and results.
* Calculate performance score.
* Filter top performers and failed students.
* Perform statistical analysis.
* Generate final report.
* Export processed files as CSV.

## How to Run

1. Install Python on your system.

2. Install Pandas using:

   pip install pandas

3. Place the dataset inside the **data** folder.

4. Run the main file:

   python main.py

5. The generated files will be saved inside the **output** folder.

## Learning Outcomes

By completing this project, I learned how to work with CSV files using Pandas, clean and transform data, perform data analysis, generate reports, and organize a Python project using multiple modules.
