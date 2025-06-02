## Overview  
This dataset looks at over 1300 colleges and universities. The goal is to detect insightful patterns that can lead to better decision making for both students and schools  

---

# The data  
The dataset includes information such as:  
- Graduation rates  
- Tuition and fees (in-state and out-of-state)  
- Room, board, and personal expenses  
- Number of applicants, accepted students, and enrolled students  
- Student selectivity (% from top 10% and 25% of high school classes)  
- Faculty qualifications  
- Student-to-faculty ratios  

---

# Questions  
- How do graduation rates compare between public and private schools?  
- Which schools provide the best value in terms of graduating per dollar?  
- What is the relationship between cost and graduating?  
- Are there any regional trends?  
- Are there any outliers worth further investigation?  

---

# Summary of analysis  
- Private schools have higher average graduation rates  
- Public schools are more cost-effective, especially in-state  
- Public institutions dominate among low-cost, high-performing schools  
- Private schools are more tied to student selectivity and faculty credentials  
- Schools with lower costs and solid outcomes could position themselves more competitively if they emphasize value  
- Graduation rate is moderately correlated with student quality and investment—but private schools rely on that link more than public ones  
- Public schools challenge the stereotype that private schools are more selective  
- Although both have similar admit rates, public schools are more successful with following through  
- On average, private schools maintain a student-to-faculty ratio that is 30% lower than public schools  
- High graduation rates don’t always correlate with high selectivity or yield

---

# T-Test
- T-test confirms that public and private school graduation rates differ significantly. Private schools have higher raw graduation rates. 

---

# Limitations

- School type imbalance: Private schools made up ~64% of the dataset, potentially influencing overall trends

- Comparisons were grouped by type to reduce bias, but unequal group sizes remain a factor

- Findings reflect correlations, not causation—institutional context and external factors weren’t included

- No institution size (enrollment, budget)

- No demographics of the student body (race, income, first-gen status)

- No info on academic programs or majors

- All percentages (e.g. top 10%) are self-reported by colleges

- Tuition/cost data may not reflect financial aid or actual cost to student

- No data on post-graduate outcomes (employment, earnings, debt, etc.)

---

# Final Thoughts  
- Public schools should highlight their return on investment  
- Some schools with near-perfect graduation rates had low yield and low academic selectivity, while others had elite outcomes driven by high-caliber incoming students. 
- Colleges should pair graduation rates with yield rate, acceptance rate, and student profile quality to give a clearer picture of institutional effectiveness.  
- Private institutions should focus on yield rates  
- East coast showed strong graduation rates across multiple states often with fair costs  

---

# Tools  
- Python  
  * Matplotlib, Seaborn, Numpy, Pandas  
- Jupyter Notebook  

---

# How to use  
- Open `Universities_EDA.ipynb` to view data exploration and visualizations. A cleaned csv titled `universities_cleaned_final.csv` is also available for use.
