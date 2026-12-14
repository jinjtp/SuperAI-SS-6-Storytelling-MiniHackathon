# SuperAI-SS-6-Storytelling-MiniHackathon
This repository contains a data storytelling and analysis project focused on domestic violence incidents, originally developed for the SuperAI-SS-6-Storytelling-MiniHackathon

## Project Overview
| Section | Title |
| --- | --- |
| 1 | Setup & Load Data |
| 2 | Data Quality & Data Cleaning |
| 3 | Basic Exploratory Data Analysis (EDA) |
| 4 | Advanced EDA & Insights |
| 5 | Dashboard preparation |

## Data Sources
The project utilizes data provided by the Department of Women's Affairs and Family Development. 
The analysis is built on three main datasets:   
- Domestic violence incident reports (ข้อมูลการแจ้งเหตุความรุนแรงในครอบครัว).
- Information on perpetrators (ข้อมูลผู้กระทำความรุนแรงในครอบครัว).
- Information on victims (ข้อมูลผู้ถูกกระทำความรุนแรงในครอบครัว).

## Key Insights
- **At-Risk Groups**: **Middle-aged females** face the highest risk of being victims, while the perpetrators are predominantly middle-aged males.
- **Time and Location**: Violence most frequently occurs from the **afternoon until 6:00 PM**, primarily in personal or **private locations**.
- **Risk Factors**: The top three triggers for domestic violence are **drug use**, **alcohol consumption**, and **aggressive behavior**.
- **Relationships**: The majority of reported cases occur between **spouses or life partners**.
- **Reporting Channels**: Most incidents are reported via **phone calls** to the 1300 Social Assistance Center hotline.

## Tools and Technologies
- The project was developed using `Python` within `Google Colab`.
- Data manipulation and mathematical calculations were handled using `pandas` and `numpy`.
- Visualizations were created with `matplotlib` and `seaborn`.
- The `TH Sarabun New` font was implemented to properly support Thai language rendering in all generated graphs.

## What I learned
- **Data Wrangling & Quality Assurance**: Gained hands-on experience cleaning real-world datasets, handling missing values, dropping duplicates, and translating categorical text features (like specific risk factors) into computable binary values for analysis.

- **Advanced Visualization Customization**: Learned how to configure `matplotlib` and `seaborn` to properly render Thai characters using the `TH Sarabun New` font. Also practiced organizing multiple visualizations into clean, side-by-side comparative layouts.

- **Insight Extraction & Storytelling**: Developed the ability to translate raw statistics into a cohesive narrative, such as identifying highly vulnerable demographics and mapping the primary behavioral triggers of violence.
