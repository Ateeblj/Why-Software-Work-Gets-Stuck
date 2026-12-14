Portfolio Project 2: Why Software Work Gets Stuck
Name: Ateeb
Cohort: 33
Course: Data Analytics

WHAT THIS IS
An analysis of a Jira issue-tracking dataset (itemlet_dataset.csv): 727,282 tickets from 204 software projects, 108 columns.

QUESTIONS ANSWERED
1. Why does some work take so long, and why is it so unpredictable?
2. Where does effort end with no result (duplicates, won't fix, old open tasks)?
3. Which tasks are likely to get stuck?

FILES
Presentation/jira_class_presentation.pptx   Class presentation (9 slides)
Code/jira_insights.ipynb                    Jupyter notebook with the full analysis and saved outputs and charts
Code/requirements.txt                       Libraries needed: pip install -r requirements.txt

HOW TO RUN THE CODE
1. Put itemlet_dataset.csv in the same folder as the notebook (the file is about 438 MB, so it is not included in this zip).
2. Install the libraries: pip install -r requirements.txt
3. Open jira_insights.ipynb and run the cells from top to bottom. The notebook already contains the outputs from a full run, so the results can be read without re-running it.

METHOD
Python (pandas) for the analysis and charts. A gradient boosting model (scikit-learn) trained on 75% of finished tickets and tested on the other 25%.

LIMITS
The results show patterns, not causes. Time to finish exists only for finished tickets (83% of all tickets). The dataset has no cost figures.
