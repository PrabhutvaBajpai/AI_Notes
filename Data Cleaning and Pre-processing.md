### EDA
**EDA (Exploratory Data Analysis)** is the process of **understanding your data before building any machine learning model**.
![[Pasted image 20260224222403.png]]

## Why do we need EDA? 🤔

Before training a model, we must answer:

- What does the data look like?
    
- Are there **missing values**?
    
- Are there **outliers**?
    
- How are features **related** to each other?
    
- Is the data **balanced**?
❌ Skipping EDA often leads to **wrong models and wrong predictions**.

## Main Objectives of EDA

1. Understand data structure (rows, columns)
    
2. Detect missing values
    
3. Identify outliers
    
4. Understand feature distributions
    
5. Find relationships between variables
    
6. Check data imbalance
    
7. Decide pre-processing steps

## Types of EDA

### 1️⃣ Univariate Analysis

(Analyze **one variable**)

📊 Examples:

- Mean, median, mode
    
- Histogram
    
- Box plot
    

👉 Example: Distribution of **salary**

---

### 2️⃣ Bivariate Analysis

(Analyze **two variables**)

📈 Examples:

- Scatter plot
    
- Correlation
    
- Bar plot
    

👉 Example: **Experience vs Salary**

---

### 3️⃣ Multivariate Analysis

(Analyze **more than two variables**)

📉 Examples:

- Heatmap
    
- Pair plot
    
- PCA visualization
    

👉 Example: Relationship among **multiple features**

---

## Common EDA Techniques

### 📌 Statistical Analysis

- Mean, median, standard deviation
    
- Min, max, quartiles
    

### 📌 Visual Analysis

- Histogram
    
- Box plot
    
- Scatter plot
    
- Heatmap
    

### 📌 Data Quality Checks

- Missing values
    
- Duplicates
    
- Outliers
    
- Incorrect data types
    

---

## EDA in Machine Learning Pipeline

Raw Data  
   ↓  
EDA  
   ↓  
Data Cleaning  
   ↓  
Feature Engineering  
   ↓  
Model Building

EDA always comes **before** model training.

---

## Simple Real-Life Example 🏠

If you want to predict **house price**:

- EDA helps you see:
    
    - Which features affect price
        
    - If some houses have **unrealistic prices**
        
    - If data needs **scaling or transformation**

## Data Cleaning (in Machine Learning & Data Science)

### 🔹 Simple Definition

**Data Cleaning** is the process of **fixing, removing, or transforming incorrect, incomplete, or irrelevant data** so that it can be used reliably for analysis or machine learning models.

👉 In short: **make data usable and trustworthy**.

---

## Why is Data Cleaning Important? 🤔

- Real-world data is **messy**
    
- Models trained on dirty data give **wrong predictions**
    
- Improves:
    
    - Accuracy
        
    - Reliability
        
    - Performance
        

📌 Rule of thumb:

> **80% of ML work = data preparation (EDA + cleaning)**

---

## Common Data Problems

|Problem|Example|
|---|---|
|Missing values|Age = NULL|
|Duplicate data|Same record repeated|
|Outliers|Salary = 10,00,00,000|
|Inconsistent data|Male / M / man|
|Wrong data types|Date stored as string|
|Noisy data|Random incorrect values|
### Main Steps in Data Cleaning

##### 1️⃣ Handling Missing Values
**Methods:**

- Remove rows or columns
    
- Fill with:
    
    - Mean / Median (numerical)
        
    - Mode (categorical)
        
- Forward fill / backward fill
    
- Predict missing values using ML

### 2️⃣ Removing Duplicate Data

![https://365datascience.com/resources/blog/2018-08-image8-2-1024x645.jpg](https://365datascience.com/resources/blog/2018-08-image8-2-1024x645.jpg)

![https://cdn.ablebits.com/_img-blog/remove-duplicates/remove-duplicates-excel.webp](https://cdn.ablebits.com/_img-blog/remove-duplicates/remove-duplicates-excel.webp)

![https://almablog-media.s3.ap-south-1.amazonaws.com/image004_4019da0dcb.jpg](https://almablog-media.s3.ap-south-1.amazonaws.com/image004_4019da0dcb.jpg)

- Duplicate rows distort analysis
    
- Especially harmful in:
    
    - Counting
        
    - Probability
        
    - Classification
        

👉 Remove duplicates using unique keys.

---

### 3️⃣ Handling Outliers

![https://images.openai.com/static-rsc-3/lAdZc7jGye8xaPX7lHK2ov14rVbeh483C952M_k2OhqiQ4pPn9J7xZGmfCHpMOHuO_YchP1eRjt_kwVJxLF3fz6QxwW_SUPSyn5Kdel8cz0?purpose=fullsize&v=1](https://images.openai.com/static-rsc-3/lAdZc7jGye8xaPX7lHK2ov14rVbeh483C952M_k2OhqiQ4pPn9J7xZGmfCHpMOHuO_YchP1eRjt_kwVJxLF3fz6QxwW_SUPSyn5Kdel8cz0?purpose=fullsize&v=1)

![https://study.com/cimages/multimages/16/scatter1lineoutlier4280584366682584672.png](https://study.com/cimages/multimages/16/scatter1lineoutlier4280584366682584672.png)

![https://miro.medium.com/0%2A_k9tUMfs2P4CGUA3.png](https://miro.medium.com/0%2A_k9tUMfs2P4CGUA3.png)

**Outliers** = extreme values

**Techniques:**

- IQR (Interquartile Range)
    
- Z-score
    
- Capping (winsorization)
    
- Removing if incorrect
    

📌 Example:

Normal salary: 30k–200k  
Outlier: 10 million ❌

---

### 4️⃣ Fixing Inconsistent Data

![https://cdn.prod.website-files.com/638fbebd8e0e6eae1b003afb/6509677e62872f288d9ede2b_Data%20Inconsistencies.png](https://cdn.prod.website-files.com/638fbebd8e0e6eae1b003afb/6509677e62872f288d9ede2b_Data%20Inconsistencies.png)

![https://bookdown.org/gregcox7/ims_psych/04-explore-categorical_files/figure-html/loan-homeownership-app-type-bar-plot-1.png](https://bookdown.org/gregcox7/ims_psych/04-explore-categorical_files/figure-html/loan-homeownership-app-type-bar-plot-1.png)

![https://www.c-sharpcorner.com/UploadFile/nipuntomar/normalization-and-its-types/Images/Norm.gif](https://www.c-sharpcorner.com/UploadFile/nipuntomar/normalization-and-its-types/Images/Norm.gif)

Examples:

- `"M", "Male", "male"` → `"Male"`
    
- `"Yes", "Y", "1"` → `"Yes"`
    

👉 Standardize formats and values.

---

### 5️⃣ Correcting Data Types

![https://pbpython.com/images/pandas_dtypes.png](https://pbpython.com/images/pandas_dtypes.png)

![https://datascientyst.com/content/images/2022/06/convert-string-to-datetime-pandas.png](https://datascientyst.com/content/images/2022/06/convert-string-to-datetime-pandas.png)

![https://d33v4339jhl8k0.cloudfront.net/docs/assets/55192029e4b0221aadf23f55/images/5e7a57ff2c7d3a7e9ae9b243/file-usxnX77Xxk.png](https://d33v4339jhl8k0.cloudfront.net/docs/assets/55192029e4b0221aadf23f55/images/5e7a57ff2c7d3a7e9ae9b243/file-usxnX77Xxk.png)

Examples:

- Age → int
    
- Price → float
    
- Date → datetime
    

Why?

- Models need **correct numeric formats**
    
- Wrong types cause errors
    

---

### 6️⃣ Noise Reduction

![https://rafalab.dfci.harvard.edu/dsbook/book_files/figure-html/signal-plus-noise-example-1.png](https://rafalab.dfci.harvard.edu/dsbook/book_files/figure-html/signal-plus-noise-example-1.png)

![https://cdn.corporatefinanceinstitute.com/assets/data-smoothing1-1024x347.png](https://cdn.corporatefinanceinstitute.com/assets/data-smoothing1-1024x347.png)

![https://sci2s.ugr.es/sites/default/files/files/ComplementaryMaterial/noisydata/noisetypes.png](https://sci2s.ugr.es/sites/default/files/files/ComplementaryMaterial/noisydata/noisetypes.png)

Techniques:

- Binning
    
- Smoothing
    
- Aggregation
    

Used when data has **random fluctuations**.

## Data Preprocessing (Machine Learning)

![https://miro.medium.com/v2/resize%3Afit%3A1400/1%2AgNipjutNOZHcRTXeu9WT_w.png](https://miro.medium.com/v2/resize%3Afit%3A1400/1%2AgNipjutNOZHcRTXeu9WT_w.png)

![https://miro.medium.com/0%2ACKEc4j27kiRRJFJ-.jpg](https://miro.medium.com/0%2ACKEc4j27kiRRJFJ-.jpg)

### 🔹 Simple Definition

**Data Pre-processing** is the process of **converting raw, cleaned data into a format that machine learning models can understand and learn from efficiently**.

👉 Think of it as **preparing data for the model**.

---

## Where Data Preprocessing Fits in ML Pipeline

Raw Data  
   ↓  
EDA  
   ↓  
Data Cleaning  
   ↓  
Data Preprocessing  
   ↓  
Model Training

---

## Main Goals of Data Preprocessing

- Make data **numerical**
    
- Bring features to **same scale**
    
- Improve **model performance**
    
- Reduce **bias and noise**
    
- Speed up **training**
    

---

## Key Steps in Data Preprocessing

---

### 1️⃣ Feature Scaling
**Feature Scaling** is the process of **bringing all numerical features to a similar range or scale** so that no feature dominates the learning process of a machine learning model.

![https://miro.medium.com/1%2ABx8sWhleKvBdSWECm6eeFg.png](https://miro.medium.com/1%2ABx8sWhleKvBdSWECm6eeFg.png)

![https://miro.medium.com/v2/resize%3Afit%3A1200/1%2ArcjnJR18GVM75KxY1SoLIQ.png](https://miro.medium.com/v2/resize%3Afit%3A1200/1%2ArcjnJR18GVM75KxY1SoLIQ.png)

![https://raw.githubusercontent.com/neuropsychology/psycho.R/master/docs/_posts/2018-03-29-standardize_files/figure-markdown_github/unnamed-chunk-2-1.png](https://raw.githubusercontent.com/neuropsychology/psycho.R/master/docs/_posts/2018-03-29-standardize_files/figure-markdown_github/unnamed-chunk-2-1.png)

#### Why needed?

Different features have different ranges:

|Feature|Range|
|---|---|
|Age|0–100|
|Salary|10k–1,000,000|

Models like **KNN, SVM, Gradient Descent** are scale-sensitive.

#### Methods

- **Normalization (Min–Max)**: **Normalization** is a **feature scaling technique** that .
	-transforms numerical values into a **fixed range (usually 0 to 1)**.👉 It ensures that **all features contribute equally** to model training
	![](Pasted%20image%2020260224233858.png)
    
- **Standardization (Z-score)** : Transform data to have mean 0 and standard deviation 1.
	**Standardization** is a feature scaling technique that **centers data around 0** and **scales it to unit variance**.
##### Why Do We Need Standardization? 🤔

Consider this dataset:

|Feature|Range|
|---|---|
|Age|18 – 60|
|Salary|20,000 – 10,00,000|

Without scaling:

- Large-range features dominate
    
- Gradient descent becomes slow
    

Standardization:

- Treats all features **equally**
    
- Makes optimization **faster and stable**

---

### 2️⃣ Encoding Categorical Data
**Encoding categorical data** means **converting non-numeric (text) values into numbers** so that machine learning models can understand them.

![https://miro.medium.com/0%2AT5jaa2othYfXZX9W.](https://miro.medium.com/0%2AT5jaa2othYfXZX9W.)

![https://miro.medium.com/1%2AggtP4a5YaRx6l09KQaYOnw.png](https://miro.medium.com/1%2AggtP4a5YaRx6l09KQaYOnw.png)

![https://miro.medium.com/1%2AJ_GTKle7phrecheHa-sjYQ.png](https://miro.medium.com/1%2AJ_GTKle7phrecheHa-sjYQ.png)

ML models work only with **numbers**.

#### Methods

- Label Encoding
    
- One-Hot Encoding
    
- Ordinal Encoding
    

📌 Example:

City: Delhi, Mumbai → [1,0], [0,1]

---

### 3️⃣ Handling Missing Values (Preprocessing View)

- Mean / Median / Mode
    
- KNN imputation
    
- Model-based imputation
    

📌 Note: Detection is EDA, **filling is preprocessing**.

---

### 4️⃣ Feature Selection
**Feature Selection** is the process of **choosing the most important input features** and **removing irrelevant or redundant ones** before training a machine learning model.

![https://www.stratascratch.com/_next/image?q=75&url=https%3A%2F%2Fcdn.sanity.io%2Fimages%2Foaglaatp%2Fproduction%2F53ceab64089a2dd8a723b56d8420a6e464b8567f-2813x2813.png&w=3840](https://www.stratascratch.com/_next/image?q=75&url=https%3A%2F%2Fcdn.sanity.io%2Fimages%2Foaglaatp%2Fproduction%2F53ceab64089a2dd8a723b56d8420a6e464b8567f-2813x2813.png&w=3840)

![https://miro.medium.com/1%2A-GGDhUQV8ZTzsiSR8iEfWQ.png](https://miro.medium.com/1%2A-GGDhUQV8ZTzsiSR8iEfWQ.png)

Remove **irrelevant features** to:

- Reduce overfitting
    
- Improve accuracy
    
- Reduce training time
    

Methods:

- Correlation
    
- Chi-square
    
- Recursive Feature Elimination (RFE)
    
- Feature Importance
    

---

### 5️⃣ Feature Engineering
**Feature Engineering** is the process of **creating new, meaningful features from existing data** to help a machine learning model learn better patterns.
##### Examples:

- Date → Day, Month, Year
    
- Total price → Price × Quantity
    
- Speed → Distance / Time

![https://substackcdn.com/image/fetch/%24s_%21eWv1%21%2Cf_auto%2Cq_auto%3Agood%2Cfl_progressive%3Asteep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Ff78193e3-0612-464d-b1be-c99c372c34d7_4585x6164.png](https://substackcdn.com/image/fetch/%24s_%21eWv1%21%2Cf_auto%2Cq_auto%3Agood%2Cfl_progressive%3Asteep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Ff78193e3-0612-464d-b1be-c99c372c34d7_4585x6164.png)

![https://miro.medium.com/v2/resize%3Afit%3A1400/1%2AgNipjutNOZHcRTXeu9WT_w.png](https://miro.medium.com/v2/resize%3Afit%3A1400/1%2AgNipjutNOZHcRTXeu9WT_w.png)

![https://miro.medium.com/v2/resize%3Afit%3A1400/1%2A-RqO7cDmtJKWeS35HznxIA.png](https://miro.medium.com/v2/resize%3Afit%3A1400/1%2A-RqO7cDmtJKWeS35HznxIA.png)

Creating **new meaningful features**.

Examples:

- Date → Day, Month, Year
    
- Height & Weight → BMI
    
- Text → word counts
    

---

### 6️⃣ Handling Imbalanced Data
**Imbalanced data** occurs when **one class has many more samples than the other class(es)**.
## What is Class Imbalance? 🤔

Example: **Fraud Detection**

|Class|Samples|
|---|---|
|Not Fraud|99,000|
|Fraud|1,000|

If a model predicts **“Not Fraud” always**:

- Accuracy = **99%**
    
- Model = ❌ useless
## Why Imbalanced Data is a Problem

- Model becomes **biased toward majority class**
    
- Minority class gets ignored
    
- Accuracy becomes misleading
    

👉 Need **special handling**.

![https://assets-global.website-files.com/5ef788f07804fb7d78a4127a/6299d4ca9a8e343df323e340_Imbalanced-dataset.jpg](https://assets-global.website-files.com/5ef788f07804fb7d78a4127a/6299d4ca9a8e343df323e340_Imbalanced-dataset.jpg)

![https://miro.medium.com/0%2A2ZvjINsKRSiZmdrR.jpg](https://miro.medium.com/0%2A2ZvjINsKRSiZmdrR.jpg)

![https://miro.medium.com/1%2A7xf9e1EaoK5n05izIFBouA.png](https://miro.medium.com/1%2A7xf9e1EaoK5n05izIFBouA.png)

Problem: One class dominates.

Solutions:

- Oversampling (SMOTE)
    
- Undersampling
    
- Class weights
    

---

### 7️⃣ Splitting Dataset

![https://builtin.com/sites/www.builtin.com/files/styles/ckeditor_optimize/public/inline-images/1_train-test-split_0.jpg](https://builtin.com/sites/www.builtin.com/files/styles/ckeditor_optimize/public/inline-images/1_train-test-split_0.jpg)

![https://miro.medium.com/1%2AlOZqYqwmuW1lg6fitwqXxA.png](https://miro.medium.com/1%2AlOZqYqwmuW1lg6fitwqXxA.png)

![https://www.datocms-assets.com/42764/1670588976-pareto-principle-80-20-rule-blog.png](https://www.datocms-assets.com/42764/1670588976-pareto-principle-80-20-rule-blog.png)

Typical split:

- 80% Train
    
- 20% Test
    

Also use:

- Cross-validation
    

---

## Data Cleaning vs Preprocessing vs EDA

|Step|Purpose|
|---|---|
|EDA|Understand data|
|Data Cleaning|Fix errors|
|Preprocessing|Prepare for model|

---

## Real-World Example 🏠

House Price Model:

1. Remove missing values (Cleaning)
    
2. Encode city names
    
3. Scale area & price
    
4. Create price per sq ft
    
5. Split train/test
    
6. Train model