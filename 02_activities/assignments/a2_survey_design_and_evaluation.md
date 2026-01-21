# Assignment: Questionnaire Design and Sample Evaluation

## Requirements

The goal of this assignment is to practice developing and evaluating sampling materials.

### Part A - Survey Design:

Select one of the scenarios below and design a survey to meet the need(s) outlined in the prompt.

1.	In two to three sentences, describe the purpose of your survey
2.	Describe your target population, sampling frame, sampling units, and overall sampling strategy.
3.	Write a 5-10 question survey to address your chosen scenario below.

##### Scenarios
1.	You work in the Human Resources Department at a large tech company. Over the past few months, the company has been experiencing a high turnover rate across many of its departments, specifically within the entry- and lower-level positions. The company wishes to understand why this turnover is happening, and what changes need to occur to improve employee satisfaction.
2.	You work for a Canadian national political party during a federal election. Throughout the campaign period, your party has seen relatively high approval ratings, but an opposing party is also polling favorably and may still have a chance to win the election. You are one month away from the election and you want to understand what voters want from your party and its leader in order to maintain your lead and eventually win the election.
3.	You are a student researcher in the sociology department at the University of Toronto. You are working on a research project that concerns the relationship between music taste and age. This involves both comparisons between different people of different ages and comparisons of the same individual at different ages during their lifetime. You wish to understand to what extent age influences music taste, specifically as it relates to perceptions of popular music. Your results will be written into an academic paper that you hope to publish.

### Part B - Survey Evaluation:

For the **Canadian General Social Survey on Giving, Volunteering, and Participating, 2018 (cycle 33)**, conducted by Statistics Canada find any and all available documentation for the data gathered and identify and describe the survey features indicated below.

1. Sample type
2. Sample size
3. Target population
4. Sampling frame
5. Survey mode(s) 
6. Timeline
7. Response rate
8. Weights
9. Data processing
10. Cleaning, imputation, etc
11. Sources of error
12. Limitations, known biases, etc
13. Link to documentation and any additional sources used


# Your Changes

## Part A - Survey Design: 

The number of your chosen topic: `#`

Describe the purpose of your survey:
```
The survey aims to identify the main causes of high turnover in entry- and lower-level positions at the tech company. It will collect employee feedback on job satisfaction, compensation, career opportunities, work-life balance, and management support to understand what factors are driving voluntary exits and what changes could improve retention.
```

Describe your target population, sampling frame, sampling units, and observational units:
```
Target population: All current entry-level and lower-level employees across all departments.
Sampling frame: The company's internal HR employee database (list of all eligible employees with email addresses or employee IDs).
Sampling units: Individual employees 
Overall sampling strategy: Stratified random sampling. Stratify by department (e.g., engineering, sales, support, operations) to ensure representation across teams where turnover varies. Within each stratum, use simple random sampling to select participants proportionally to department size.
```

Your 5-10 question survey:
```
1. On a scale of 1 to 5, how satisfied are you with your current role overall? (1 = Very Dissatisfied, 5 = Very Satisfied)
2. How likely are you to leave the company in the next 12 months? (1 = Very Unlikely, 5 = Very Likely)
3. What is the primary reason you might consider leaving? (Select one: Compensation/pay, Lack of career growth, Work-life balance, Management issues, Company culture, Workload, Other - please specify)
4. On a scale of 1 to 5, how satisfied are you with your current compensation and benefits? (1 = Very Dissatisfied, 5 = Very Satisfied)
5. On a scale of 1 to 5, how would you rate the opportunities for career advancement in your role? (1 = Very Poor, 5 = Excellent)
6. How often do you feel overwhelmed by your workload? (Never, Rarely, Sometimes, Often, Always)
7. On a scale of 1 to 5, how supported do you feel by your direct manager? (1 = Not at all supported, 5 = Very supported)
8. What one change would most improve your job satisfaction and make you more likely to stay? (Open-ended)
9. Would you recommend this company as a place to work to a friend or colleague? (Yes / No / Maybe + optional why)
```

## Part B - Survey Evaluation:

Identify and describe survey features:

```
1. Sample type: Stratified multi-stage cluster sampling (area frame + telephone frame).
2. Sample size: Approximately 20,000 respondents
3. Target population: Canadian residents aged 15 and over living in private dwellings in the 10 provinces (excluding territories, institutions, and Indigenous reserves).
4. Sampling frame: Combined landline and cell telephone frame (updated from previous cycles) + area frame for better coverage.
5. Survey mode(s): Computer-assisted telephone interviewing (CATI) or electronic questionnaire (EQ). Respondents interviewed in the official language of their choice.
6. Timeline: Data collection from September 2018 to December 2018.
7. Response rate: 41.9% overall.
8. Weights: Final person weights calibrated to population totals using census data, adjusted for rejective sampling (non-volunteers), and calibrated to match 2017 Canadian Income Survey income distribution by province. Bootstrap weights for variance estimation.
9. Data processing: Editing for consistency, coding of open-ended responses, imputation for partial non-response.
10. Cleaning, imputation, etc: Imputation using donor records (score function + random selection from donors) or mean imputation when donor not possible. Imputation for income (linked to 2017 T1FF for consenting respondents), donations, formal/informal volunteering variables. Editing for logical inconsistencies, suppression for confidentiality.
11. Sources of error: Non-response bias (younger and urban residents less likely to respond), coverage error (under-coverage of households without good contact info), measurement error (recall bias in volunteering hours), sampling error (cluster design increases variance).
12. Limitations, known biases, etc: Telephone mode excludes some groups (e.g., no landline/cell), non-response bias (demographic differences), self-reported data (social desirability bias in giving/volunteering), recall bias (long reference periods for volunteering hours), limited coverage in rural/remote areas, linkage objections (some respondents objected to tax data linkage).
13. Link to documentation and any additional sources used: 
https://www23.statcan.gc.ca/imdb/p2SV.pl?Function=getSurvey&Id=796234
```

## Rubric

-	All required components are present and complete **Complete / Incomplete**
-	Choice of sampling strategy for Part A is justified and related to survey purpose **Complete / Incomplete**
-	Information for Part B is complete and correct **Complete / Incomplete**

## Submission Information

🚨 **Please review our [Assignment Submission Guide](https://github.com/UofT-DSI/onboarding/blob/main/onboarding_documents/submissions.md)** 🚨 for detailed instructions on how to format, branch, and submit your work. Following these guidelines is crucial for your submissions to be evaluated correctly.

### Submission Parameters:
* Submission Due Date: `23:59 - 14 January 2026`
* The branch name for your repo should be: `assignment-2`
* What to submit for this assignment:
    * This markdown file (a2_survey_design_and_evaluation.md) should be populated and should be the only change in your pull request.
* What the pull request link should look like for this assignment: `https://github.com/<your_github_username>/sampling/pull/<pr_id>`
    * Open a private window in your browser. Copy and paste the link to your pull request into the address bar. Make sure you can see your pull request properly. This helps the technical facilitator and learning support staff review your submission easily.

Checklist:
- [ ] Create a branch called `assignment-2`.
- [ ] Ensure that the repository is public.
- [ ] Review [the PR description guidelines](https://github.com/UofT-DSI/onboarding/blob/main/onboarding_documents/submissions.md#guidelines-for-pull-request-descriptions) and adhere to them.
- [ ] Verify that the link is accessible in a private browser window.

If you encounter any difficulties or have questions, please don't hesitate to reach out to our team via the help channel in Slack. Our Technical Facilitators and Learning Support staff are here to help you navigate any challenges.
