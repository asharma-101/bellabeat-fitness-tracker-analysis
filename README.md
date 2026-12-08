# bellabeat-fitness-tracker-analysis
# Bellabeat Case Study: How Can A Wellness Technology Company Play It Smart?

## Project Overview
In this case study, I am taking on the role of a junior data analyst on the marketing analyst team at Bellabeat, a high-tech manufacturer of health-focused products designed for women. 

Bellabeat’s mission is to empower women with knowledge to live longer,  healthier lives. My objective is to gain insights that will help guide the marketing team’s strategy for the company. 

The dataset I will be using is FitBit Fitness Tracker Data, made available through Mobius on Kaggle.

## Business Task
Identify patterns in users' activity levels, daily routines, and other health metrics to develop data-driven recommendations for Bellabeat's marketing strategy.

## Data Sources
The dataset contains data from thirty-three FitBit users, rather than thirty as the dataset description originally states, who consented to sharing their personal tracker data. The analysis focuses on approximately one month of data, from April 12, 2016, through May 12, 2016.

Two datasets were selected for this project:

- `dailyActivity_merged.csv`

- `sleepDay_merged.csv`

## Tools Used
- Google Docs - documentation of process, findings, and recommendations

- Google Sheets - data exploration, preparation, calculations, pivot tables, XLOOKUP, and visualizations

## Analysis
The analysis examined:

- daily activity patterns across the week

- sedentary time compared with active time

- relationships between active minutes and daily step counts

- relationships between sleep durations and daily step counts

- relationships between sleep durations and active minutes

- sleep duration patterns across the week 

- relationships between time spent in bed and time asleep

Daily activity and sleep records were matched by Id and date to explore relationships between the two datasets.

## Key Findings
1. **Daily activity levels were relatively consistent throughout the week.** Average step counts showed only a small difference between weekdays and weekends.

2. **Users averaged substantially more sedentary time than active time.** This suggests an opportunity to encourage greater awareness among users about daily movement habits.

3. **Users with higher active minutes generally recorded higher daily steps.** The correlation coefficient was 0.7.

4. **Users with higher sedentary minutes generally recorded lower daily steps.** The correlation coefficient was -0.39.

5. **Sleep duration shows little relationship with daily steps and active minutes.**

6. **Sleep duration varies by day of the week.** Sunday averaged the highest sleep duration while Thursday averaged the lowest.

7. **Time spent in bed has a strong positive relationship with sleep duration.** The correlation coefficient was 0.94.

## Recommendations
Bellabeat should market the Time watch as an everyday wellness companion that helps users monitor both their physical activity and sleep patterns. Marketing efforts should emphasize not only the ability to track these metrics, but also how users can use the information to better understand their habits and make informed decisions about their health.

Bellabeat could reinforce this message through educational social media content and its mobile app. Social media campaigns could share wellness tips and explain the benefits of monitoring activity and sleep, while the app could provide daily summaries and progress tracking to help users recognize patterns and monitor their habits over time.

## Limitations
- The dataset is from 2016, so it may not represent current wearable-device usage.

- The sample is relatively small, with 33 unique users in the activity dataset and 24 in the sleep dataset.

- The data represents FitBit users, not necessarily Bellabeat customers or its target audience.

- The observation period selected was approximately one month.

- Differences in device wear time and missing sleep records may affect the results.

- Correlations do not establish causation.

## Project Materials
- [View the Google Sheets analysis workbook.] (https://docs.google.com/spreadsheets/d/17jbvhQDGGG8ynV1ROJDE4dbZVKyjLdbNOVb8x4zPpEI/edit?usp=sharing) 

- The completed case study report is available as a PDF in this repository. 
