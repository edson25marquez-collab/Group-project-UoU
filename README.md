UofU Admin Costs

What drives administrative costs at universities? A case study of the University of Utah

IS 4487 Final Project

Team: Edson Marquez, Aaron Iverson, Dakota Meier, Rj Mryzglod, Gerson Perez

Video presentation: 

Main notebook: UofU_admin_costs.ipynb

Business problem

The University of Utah is a public research university and health system with about 47,000 employees and a projected budget of $10.6 billion for fiscal 2027. Leaders say expenses are outpacing revenue and that enrollment is expected to decline by 2032. In response, the university plans to eliminate 285 to 855 operational staff positions, has cut retirement benefits for new hires, and is closing its Sandy campus.

Our project uses public data on U.S. public four-year universities to model what drives spending on administration, then checks where the University of Utah falls compared with what the model expects. The goal is to help leaders decide where consolidation is sustainable.

What we did
Combined federal IPEDS finance, enrollment, and directory data for public four-year schools, 2022 to 2024 (799 schools, 2,394 school-years before cleaning).
Cleaned the data and kept 2,356 school-years for modeling.
Measured administrative cost as institutional support spending per full-time-equivalent (FTE) student.
Trained and tuned three regression models on seven features: school size, graduate share, research spending, tuition, state funding, hospital, and medical school. The data was split by school (1,880 training rows, 473 test rows), and the University of Utah was held out.
Compared the models, explained what drives spending, and checked where the University of Utah stands.
Key results
Model	R-squared (test)
K-Nearest Neighbors (k = 25)	0.54
Linear Regression	0.45
Decision Tree	0.41
The best model's typical miss is about $1,472 per student.
State funding per student, tuition per student, and school size are the biggest drivers in the Decision Tree. Larger schools spend less per student.
The University of Utah spent $12,006 per student in 2024 (up from $9,318 in 2022), higher than about 95% of public four-year schools.
Among the 45 schools that also have a hospital and a medical school, the University of Utah is at about the 73rd percentile.
The University of Utah's institutional support grew about 37% from 2022 to 2024 ($291 million to $398 million).
Data sources

All data is from the National Center for Education Statistics, IPEDS: https://nces.ed.gov/ipeds/use-the-data

Dataset	Years	Used for
Finance (F1A)	2021-22, 2022-23, 2023-24	Spending and revenue by school
Institutional Characteristics (HD)	2024	School type, control, hospital, and medical school flags
12-Month Enrollment (EFIA)	2022, 2023, 2024	FTE enrollment

Business context references:

Salt Lake Tribune: https://www.sltrib.com/news/education/2026/09/15/university-utah-plans-lay-off/
Fox 13: https://www.fox13now.com/news/local-news/salt-lake-city/university-of-utah-to-cut-hundreds-of-job-positions-in-modernization-effort
Utah State Auditor, University of Utah FY2025 Annual Financial Report
Files in this repository
File	Description
UofU_admin_costs.ipynb	The full analysis notebook
data.zip	The data files the notebook uses (finance, directory, and enrollment CSVs). The notebook downloads this automatically
F2122_F1A.zip, F2223_F1A.zip, F2324_F1A.zip	Original IPEDS finance downloads (used)
HD2024.zip	Original IPEDS directory download (used)
HD2023.zip, HD2025.zip	Directory files from other years, downloaded for reference and not used in the model
SAL2022_IS.zip, SAL2023_IS.zip, SAL2024_IS.zip	Instructional staff salary files, downloaded while exploring the problem and not used in the model
How to run

In Google Colab (recommended):

Open UofU_admin_costs.ipynb in Colab.
Run all cells (Runtime, then Run all). The first cell downloads and unzips data.zip from this repository, so no uploads are needed.

On your own computer:

Download data.zip and unzip it so a data folder sits next to the notebook.
Open the notebook in Jupyter or VS Code and run all cells.

The notebook uses Python with pandas, NumPy, matplotlib, seaborn, and scikit-learn.

Limits
IPEDS data is self-reported, and schools classify spending differently.
We measured spending as a proxy for administrative cost, not staffing itself.
The University of Utah is much larger than most schools in the data and its finance data includes a hospital system, so the model's expected value for it is a rough guide, not a verdict.
The model shows patterns, not cause and effect. It is not a list of who should lose a job.
