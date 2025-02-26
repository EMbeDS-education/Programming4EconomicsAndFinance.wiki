This website collects material for the course **Programming for economics and finance** 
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

**Duration**: 21h, September-November 2023 - [Official calendar available here](https://calendar.google.com/calendar/u/0/embed?src=t9085fnf0ff4lppr0uolp3ohg8@group.calendar.google.com&ctz=Europe/Rome)

| Class| Day  | Date   | Time  | Topic (may change according to pace of classes)   |   Location |
|---|---|---|---|---|---|
| 1 | WED | 27/09/23  | 14:00-15:30  | Introduction to course <br> Introduction to programming 1  |      Sede centrale, Aula 10 |
| 2 | MON | 02/10/23  | 16:00-17:30  | Introduction to programming 2   |  Sede centrale, Aula 10 |
| 3 | WED | 04/10/23  | 14:00-15:30  | Introduction to programming 3 <br> Application to economic ABM  | Sede centrale, Aula 10 |
| 4 | WED | 11/10/23  | 14:00-15:30  | Numpy   |  Palazzo Toscanelli, Aula 1 |
| 5 | WED | 18/10/23  | 14:00-15:30  | Pandas 1 <br> Application to Financial data and COVID-19 |  Sede centrale, Aula 10 |
| 6 | WED | 25/10/23  | 14:00-15:30  | Pandas 2 <br> Application to Financial data and COVID-19  |  Sede centrale, Aula 10 |
| 7 | ~~WED~~<br/>THU | ~~08/11/23~~ <br/>09/11/23  | 14:00-15:30  | Exploratory data analysis  |  ~~Sede centrale, Aula 10~~<br/>Palazzo Toscanelli, Aula 1 |
| 8 | ~~WED~~<br/>THU | ~~15/11/23~~<br/>16/11/23  | 14:00-15:30  | Unsupervised learning  |  ~~Sede centrale, Aula 10~~<br/>Sede centrale, Aula magna storica |
| 9 | WED | 22/11/23  | 14:00-15:30  | Supervised learning  |  Sede centrale, Aula 10 |
| 10 | WED | 29/11/23  | 14:00-16:15  | Supervised learning 2<br> Course closing  |  Sede centrale, Aula 10 |
> Note: we created this table using Markdown. <br/>
> [There are also online table generators](https://www.tablesgenerator.com/markdown_tables)




### Brief course description
The course briefly introduces students to programming, and then to data processing and Machine learning in Python. It will include applications to economics and finance:
- __Part 1__: We first briefly cover topics related to _good object-oriented programming_ in Python with applications to economic agent-based models of financial markets
- __Part 2__: Then, it builds the necessary toolset by introducing popular Python libraries for data manipulation/visualization (NumPy, Pandas), applied to concrete applications (Yahoo! Finance stock prices, COVID). 
- __Part 3__: The toolset is then expanded (Scikit-Learn, Seaborn) and applied to a more complex case study about classification.


**Part 1: We get introduced to programming and Python**
- Course opening, introduction to programming
  - When
    - Classes 1-2
  - Topics
    - JupyterLab/Google-Colab, Python, _good_ programming

**Part 2: _We build our toolset_**
- Advanced Libraries for data manipulation/visualization
  - When
    - Classes 3-5
  - Topics
    - NumPy, Pandas, all presented with concrete simple applications on real datasets (e.g. Yahoo! Finance stock prices, official Italian COVID'19 data by Protezione Civile, text from online news...)


**Part 3: _We complete and apply our toolset on a case study_** 
- [Breast Cancer Wisconsin (Diagnostic) Data Set](https://archive.ics.uci.edu/ml/datasets/Breast+Cancer+Wisconsin+(Diagnostic)) 
  - When
    - Classes 6-10
  - Topics    
	- Scikit-Learn, Seaborn
	- Exploratory Data Analysis (data pre-processing, outliers detection, ...)
	- Dimensionality Reduction (PCA)
	- Clustering (K-means)
	- Classification (of Benign and Malignant Breast Cancer)
    - Model evaluation and validation
  

---

---

## How are we going to evaluate you?

### Oral examination based on coding assignments and a group project report
* You will be given some simple coding assignments to be solved online
  * with automatic testing and feedback
* You will be given a simple _classic_ dataset
  * Would have you survived the Titanic sinking?
  * But it is better if you __propose an economic/finance dataset of interest__
* You will be asked to do a data-analysis project using techniques/methodologies from the course
* You can form groups of 2 or 3
* We will do an individual oral examination based on your project and your assignments

> __Both the assignments and the project are mandatory to do the exam__

### Project description
- Consider the **Titanic** dataset available in our [dataset folder](https://github.com/EMbeDS-education/Programming4EconomicsAndFinance/wiki/Datasets) with a **description**
  - Or contact us if you want to propose a dataset of interest for your research.
- It contains information on 1309 passengers
  - 14 properties/attributes
  - 1 target variable on the survival of the passenger
- Your task is to analyze this dataset in the lines of what done during the course
  - The final goal is to **obtain a classifier able to predict the survival probability of a hypothetical passenger**
  - BEWARE: 
    - Try first to understand the data. Read the provided description. 
    - You should prepare and submit a [jupyterLab notebook](https://jupyterlab.readthedocs.io/en/stable/) or a link to a Google Colab ([![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/notebooks/intro.ipynb)) containing your analysis
      - **Properly commenting/motivating each step with suitable comments**
      - Similarly to what we do in the jupyterLab notebooks we use in our classes
    -  You are free to choose part of the techniques/tools seen during the course
      - **Motivate your choices**



---

# How are we going to evaluate you?

##Oral examination based on coding assignments and a group project report

- You will be given some simple coding assignments to be solved online
  - with automatic testing and feedback
You will be given a simple classic dataset
Would have you survived the Titanic sinking?
But it is better if you propose an economic/finance dataset of interest
You will be asked to do a data-analysis project using techniques/methodologies from the course
You can form groups of 2 or 3
We will do an individual oral examination based on your project and your assignments
Both the assignments and the project are mandatory to do the exam

Project description
Consider the Titanic dataset available in our [dataset folder](https://github.com/EMbeDS-education/Programming4EconomicsAndFinance/wiki/Datasets) with a description
Or contact us if you want to propose a dataset of interest for your research.
It contains information on 1309 passengers
14 properties/attributes
1 target variable on the survival of the passenger
Your task is to analyze this dataset in the lines of what done during the course
The final goal is to obtain a classifier able to predict the survival probability of a hypothetical passenger
BEWARE:
Try first to understand the data. Read the provided description.
You should prepare and submit a [jupyterLab notebook](https://jupyterlab.readthedocs.io/en/stable/) or a link to a Google Colab (Colab) containing your analysis
Properly commenting/motivating each step with suitable comments
Similarly to what we do in the jupyterLab notebooks we use in our classes
You are free to choose part of the techniques/tools seen during the course
Motivate your choices

