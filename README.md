# HO IOK LAM — Data Science Portfolio

## About Me

I am a student in CISC7204 Data Science and Data Visualization at the University of Macau. I am developing skills in Python, data analysis and visualization. My projects focus on turning research questions into clear, reproducible analyses of official data, with honest reporting of what the evidence can and cannot show.

## Technical Skills

- Python, pandas and NumPy
- Data cleaning, validation and exploratory data analysis
- Descriptive statistics and empirical distributions (ECDF, quantiles, stratified comparisons)
- Linear regression and Ridge with scikit-learn (Pipeline, chronological validation, model evaluation)
- Matplotlib and data visualization
- Jupyter notebooks, GitHub and project documentation

## Featured Project: Macao Tourism Recovery

*Team project: CISC7204 Class C – Team 05 (six members). My role: Liaison and Reporter.*

### My Contribution

- Checked the instructor's requirements against our deliverables and relayed feedback to the team.
- Led the report narrative and the presentation script, and handled the requirements and public forum posts for the presentation.
- Worked with the two analysts to check that every claim matched a result table or figure and stated its period, unit and denominator.
- Coordinated the final submission with the quality reviewer's compliance check.

What I learned most: turning numbers into claims that the evidence actually supports, for example why +1.68% more arrivals does not mean every type of visit recovered.

### Research Question

Did Macao tourism recover in the same way across total visitor arrivals, daily arrival patterns, visitor composition and non-gaming spending between 2019 and 2025?

### Approach

- **Data:** We used official data from the Statistics and Census Service (DSEC) of Macao:
  - 3,287 days of visitor arrivals (2017–2025), broken down by overnight/same-day and 17 source groups
  - 16 quarters of non-gaming visitor spending (2019 and 2023–2025)
- **Data checks:** We confirmed that every date is present and that the source groups sum to the daily totals. Data-quality issues were flagged, not removed.
- **Comparing 2019 with 2025:** We used means, medians, P90, ECDFs, and month and weekday comparisons.
- **Calendar models:** We fitted a baseline, OLS and Ridge models. Models were selected on 2024 data only, then tested on 2025.
- **Spending:** We joined quarterly spending to arrivals and built recovery indices with the same 2019 quarter set to 100.

### Visualization

![Quarterly recovery of arrivals and non-gaming spending](images/11_quarterly_spending_recovery.png)

*Arrivals, nominal non-gaming spending and official spending per visit, each indexed to the same quarter of 2019 (= 100). Source: DSEC.*

### Findings

- **Arrivals:** Total arrivals in 2025 were only **1.68% above 2019**, but the mix changed. The overnight share fell from **47.28% to 41.29%**, while same-day visits grew.
- **Daily patterns:** Typical days did not recover as much as busy days. The daily median fell slightly (104,695 → 103,252), but the 90th percentile rose (138,130 → 148,850).
- **Spending:** Spending recovered faster than arrivals. In 2025 Q1 and Q2, arrivals were still below 2019 (index 95.2 and 94.3), but nominal spending was about 16% above it. For the full year, nominal non-gaming spending was **+25.04%** versus 2019.
- **Overnight visitors:** They made up about 40–43% of 2025 arrivals but **76–82% of non-gaming spending**.
- **Models:** Calendar models explained only part of daily variation. The selected Ridge model had a 2025 test R² of **0.214**. On high-arrival days it underestimated arrivals by about 27,000 per day on average.

### Limitation

The results describe Macao's observed history from 2017 to 2025 and do not identify causes. Spending figures are nominal survey estimates that exclude gaming and are not adjusted for prices. The models use calendar information only, and the 2025 test is not fully blind because those data had already been viewed during exploration.

### Acknowledgment

Data: Statistics and Census Service (DSEC), Macao SAR, used under the Macao SAR Government terms of use. 

### Project Repository

[View the code and README](https://github.com/hoioklam/data-science-final-project)

### Status

Completed: the analysis, 24 result tables, 13 figures and the README are finished. The final team package is submitted for CISC7204 in December 2026.

### Peer Feedback
Add more information regarding your semester project in README.md


### Reflection
My portfolio demonstrates my ability to document a team data science project and communicate evidence-based findings. As liaison and reporter for Team 05, I helped match each claim about Macao's tourism recovery to a result table or figure. I used GitHub for the code and documentation, and GitHub Pages for the website. Peer feedback noted that my repository README was incomplete, so I added the project's findings, limitation and this reflection. The main limitation is that our conclusions describe Macao's 2017–2025 history and do not identify causes. Next, I will test the reproduction steps in a clean environment and add an individual project using different methods.


### Use of AI

AI tools (OpenAI Codex, Claude) assisted with code, charts and editing; the team verified all calculations and interpretations.
