# Hamilton Depression Rating Scale (HAM) data cleaning project

As part of an interview for a position at UPMC, I was given a data table of patients and their HAM scores. My task was to pull, score, and clean the data for all the patients in the dataset.
For each patient, I calculated the total HAM score from each of their assessments. Additionally, I determined each patient's mean HAM score, latest HAM score, and HAM score attained one year after their first recorded assessment.
Some rows of data had missing data for all 17 questions on the HAM assessment. Those rows were omitted from the final cleaned dataset (final_df.csv).
Other rows of data were missing the date of the assessment. Those rows were not omitted from the final cleaned dataset, as long as the individual question scores were present.
I also created a summary data table that condenses the data for each individual patient (Hamilton_depression_score_summary.csv).