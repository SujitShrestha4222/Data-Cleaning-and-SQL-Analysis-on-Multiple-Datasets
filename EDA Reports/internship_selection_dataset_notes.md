# About Dataset
#### Dataset Name: Internship Selection Prediction Dataset
- This synthetic dataset models how students are evaluated for internship opportunities based on academic performance, technical skills, projects, and behavioral factors.

#### Unlike simple datasets, this one captures realistic hiring patterns:
- Technical skills and coding ability strongly influence selection
- Interview performance plays a critical role
- Projects, GitHub activity, and certifications improve chances
- Behavioral traits like consistency and time management matter
- Backlogs negatively impact selection probability
- Random noise is added to simulate real-world unpredictability
  
#### Features Included:
- Academic metrics (CGPA, backlogs)
- Technical skills (coding, GitHub, certifications)
- Experience (projects, internships, hackathons)
- Behavioral traits (communication, consistency, time management)
- Hiring evaluation (interview score, resume score)

#### Use Cases:
- Classification models (predict internship selection)
- Feature importance analysis
- Student career analytics
- Data visualization and EDA practice
#### Note: This is a synthetic dataset created for educational and research purposes.

## COPIED FROM THE DATASET ITSELF DESCRIPTION FROM KAGGLE.





---





# Understanding the Dataset at the initial phase:
- **Found out that the dataset contains:** 10000 rows and 21 columns.

- **Column names of this dataset:** ['student_id', 'CGPA', 'skills_score', 'projects_count', 'internships_done', 'communication_score', 'aptitude_score', 'coding_test_score', 'resume_score', 'extracurricular', 'college_tier', 'hackathons_participated', 'certifications_count', 'linkedin_activity_score', 'github_score', 'soft_skills_score', 'interview_score', 'consistency_score', 'backlogs', 'placement_training', 'selected']

- **No null values in any columns**

- **Out of 21 columns we got:**
    -  **1** column with float data-type values.
          - Those column names: ['CGPA']
    -  **17** columns with integer data-type values.
          - Those column names: ['student_id', 'skills_score', 'projects_count', 'internships_done',
       'communication_score', 'aptitude_score', 'coding_test_score',
       'resume_score', 'hackathons_participated', 'certifications_count',
       'linkedin_activity_score', 'github_score', 'soft_skills_score',
       'interview_score', 'consistency_score', 'backlogs', 'selected']
    -  **3** columns with object/str data-type values.
          - Those column names: ['extracurricular', 'college_tier', 'placement_training']

- **Statistical Summaries of Numerical Columns Only (excluded Categorical columns):**
    - **COUNT:** Each column have same number of Count i.e. **10000 values/rows**.
    - **MEAN:** Mean/Average of Each column i.e. **Total sum of all values of that column divided by number of values/rows**.
    - **MIN:** Shows the minimum value of Each column.
    - **MAX:** Shows the maximum value of Each column.
    - **STD:** Standard Deviation of Each column i.e **







