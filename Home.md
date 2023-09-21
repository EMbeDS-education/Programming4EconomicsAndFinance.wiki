This website collects material for the course **Introduction to Programming and Data Processing in Python** 
- held on A.Y. 2023/2024 by Andrea Vandin
- for the second year of the LM in Economics UNIPI-SSSA, Pisa, Italy

Use the right-sidebar to 
- find instructions on how to configure your machine
- access example datasets, 
- to get the jupyter notebooks used in class.

---

# SYLLABUS INFORMATION

**Course responsibles**: 
- [Andrea Vandin](https://www.santannapisa.it/en/andrea-vandin) (andrea.vandin@santannapisa.it)
 
**Language**: English or Italian, to be decided with students

**Duration**: 21h, September-November 2023 - [Calendar available here](https://calendar.google.com/calendar/u/0/embed?src=t9085fnf0ff4lppr0uolp3ohg8@group.calendar.google.com&ctz=Europe/Rome)

### Brief course description
The course briefly introduces students to programming, and then to data processing and Machine learning in Python. It will include applications to economics and finance:
- __Part 1__: We first briefly cover topics related to _good object-oriented programming_ in Python with applications to economic agent-based models of financial markets
- __Part 2__: Then, it builds the necessary toolset by introducing popular Python libraries for data manipulation/visualization (NumPy, Pandas), applied to concrete applications (Yahoo! Finance stock prices, COVID). 
- __Part 3__: The toolset is then expanded (Scikit-Learn, Seaborn) and applied to a more complex case study about classification.

> __Dates and times are purely indicative to get an idea of the structure pace__

**Part 1:**
- Course opening, introduction to programming
  - When
    - Class 1 08/03/2023, 15:00-17:00
    - Class 2 09/03/2023, 15:00-17:00

  - Topics
    - JupyterLab/Google-Colab, Python, NumPy, Pandas
    - All presented with concrete simple applications on real datasets (e.g. official Italian COVID'19 data by Protezione Civile, Yahoo! Finance stock prices, text from online news...)

**Part 2: _We complete and apply our toolset on a case study_** 
- [Breast Cancer Wisconsin (Diagnostic) Data Set](https://archive.ics.uci.edu/ml/datasets/Breast+Cancer+Wisconsin+(Diagnostic)) 
  - When
    - 13/03/2023, 15:00-17:00
    - 14/03/2023, 15:00-17:00
    - 15/03/2023, 15:00-17:00
  - Topics    
	- Scikit-Learn, Seaborn
	- Exploratory Data Analysis (data pre-processing, outliers detection, ...)
	- Dimensionality Reduction (PCA)
	- Clustering (K-means)
	- Classification (of Benign and Malignant Breast Cancer)
    - Model evaluation and validation
  
**Closing lecture** 
- Advanced research-oriented topics: Process-oriented data science with [Process Mining](https://pm4py.fit.fraunhofer.de/)
  - When
    - 16/03/2023, 15:00-17:00
  - Topics
    - Tutorial of [Disco Fluxicon](https://fluxicon.com/disco/)
    - Tutorial of [PM4Py](https://pm4py.fit.fraunhofer.de/)



### Learning objectives
A student who has met the objectives of the course will be able to: 
- **describe** advanced Python libraries for data processing and machine learning, and **apply** such libraries to medium-complexity problems
- **describe** the pipeline of steps/problems common in data analysis and machine learning tasks
- **describe** and **use** techniques for process-oriented data science, and **combine** them with techniques for data analysis and machine learning
- **communicate** analysis results in a clear and precise manner using popular web-based IDEs

---

## How are we going to evaluate you?

### Oral examination based on a project report
* You will be given a simple _classic_ dataset
  * Would have you survived the Titanic sinking?
  * Or __you can propose a dataset of interest__ if any
* You will be asked to do a data-analysis project using techniques/methodologies from the course
* You can form groups of 2 or 3
* We will do an oral examination based on your project
* We also prepared some simple coding assignments to __boost your learning__ during Part 1
  * During the oral examination we might also take a look at your solutions

### Project description
- Consider the **Titanic** dataset available in our [dataset folder](https://github.com/EMbeDS-education/IPDPP-GSSI-20222023/wiki/Datasets) with a **description**
  - Or contact us if you want to propose a dataset of interest for your research.
  - Or contact us if you want to propose a [data analysis/machine learning/process mining] project of interest for your research.
- It contains information on 1309 passengers
  - 14 properties/attributes
  - 1 target variable on the survival of the passenger
- Your task is to analyze this dataset in the lines of what done during the course
  - The final goal is to **obtain a classifier able to predict the survival probability of a hypotethical passenger**
  - BEWARE: 
    - Try first to understand the data. Read the provided description. 
    - You should prepare and submit a [jupyterLab notebook](https://jupyterlab.readthedocs.io/en/stable/) or a link to a Google Colab ([![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/notebooks/intro.ipynb)) containing your analysis
      - **Properly commenting/motivating each step with suitable comments**
      - Similarly to what we do in the jupyterLab notebooks we use in our classes
    -  You are free to choose part of the techniques/tools seen during the course
      - **Motivate your choices**