# Bank-Marketing-Dataset-Analysis-Boosting-Models

**📄 Dataset Overview**

The Bank Marketing (Portuguese) dataset was sourced from the UCI Machine Learning Repository
.

It contains information from a Portuguese bank’s telemarketing campaign to sell term deposits. Each row represents a single call to a customer, along with their profile, financial situation, and past campaign behavior. The main goal is to predict whether a client will subscribe to a term deposit.

-------

**🧾 Column Description**

| Column        | Type        | Description                        | Business Meaning                                      |
|---------------|------------|------------------------------------|------------------------------------------------------|
| age           | numeric    | Customer age                        | Helps segment marketing messaging by age group      |
| job           | categorical| Type of job                         | Proxy for income stability                           |
| marital       | categorical| Marital status                      | Household financial responsibility indicator        |
| education     | categorical| Education level                     | Proxy for financial literacy                         |
| default       | binary     | Has credit in default?              | High credit risk indicator                           |
| balance       | numeric    | Average yearly balance              | Customer liquidity and investment potential         |
| housing       | binary     | Has housing loan?                   | Cash flow and credit exposure                        |
| loan          | binary     | Has personal loan?                  | Existing financial obligations                       |
| contact       | categorical| Communication type                  | Channel effectiveness for campaign                  |
| month         | categorical| Last contact month                  | Seasonal variation in campaign response             |
| day_of_week   | categorical| Day of last contact                 | Operational scheduling effectiveness                 |
| duration      | numeric    | Last contact duration (seconds)     | Post-call info; removed for realistic prediction    |
| campaign      | numeric    | Contacts during this campaign       | Customer engagement frequency                        |
| pdays         | numeric    | Days since last contact             | Recency of previous campaign                         |
| previous      | numeric    | Number of past contacts             | Historical marketing exposure                        |
| poutcome      | categorical| Outcome of previous campaign        | Past customer responsiveness                          |
| emp.var.rate  | numeric    | Employment variation rate           | Macro-economic factor                                |
| cons.price.idx| numeric    | Consumer price index                | Macro-economic factor                                |
| cons.conf.idx | numeric    | Consumer confidence index           | Macro-economic factor                                |
| euribor3m     | numeric    | 3-month Euribor rate                | Interest rate sensitivity                             |
| nr.employed   | numeric    | Number of employees                 | Employment climate indicator                          |
| y             | binary     | Term deposit subscription           | Target variable                                      |

-----

**⚡ Analysis & Data Preparation**
Key Steps:

**Exploratory Analysis**

Checked distributions of demographics, financial, and campaign variables.

Identified highly predictive variables (e.g., duration, balance, poutcome).

**Data Cleaning**

Duration Column Removal

duration represents the length of a call, which is unknown before calling.

Including it causes data leakage, artificially inflating model performance.

Therefore, it was removed for all pre-call predictive models.

**Categorical Variables Encoding**

Converted y to binary: yes = 1, no = 0.

-------

**🏗️ Modeling: Why Boosting Models?**

Boosting models are used because:

They handle mixed numeric and categorical data efficiently.

They capture non-linear relationships between customer features and subscription likelihood.

They provide feature importance and interpretable insights for business decisions.

They are robust against imbalanced datasets (few subscribers vs many non-subscribers).

The three models chosen:

Model	Reason for Use
Gradient Boosting	Classic boosting baseline, interpretable, strong on structured data
XGBoost	Efficient, handles large datasets, widely used in industry
CatBoost	Excels with categorical variables, reduces manual preprocessing

**📊 Model Results**

| Model             | Accuracy | Precision (Yes) | Recall (Yes) | F1-Score (Yes) | ROC-AUC | Business Insight                                              |
|------------------|---------|-----------------|--------------|----------------|---------|----------------------------------------------------------------|
| Gradient Boosting | 0.899   | 0.64            | 0.24         | 0.35           | 0.79    | Moderate ranking power; cost-efficient but many missed opportunities |
| XGBoost           | 0.900   | 0.64            | 0.24         | 0.35           | 0.79    | Best balance for cost vs revenue; suitable for pre-call targeting |
| CatBoost          | 0.900   | 0.64            | 0.24         | 0.35           | 0.61    | Weak ranking power; not recommended for deployment            |

-----

**📈 Business Interpretation**
Precision = 64%

When the model recommends a call, 64% of customers subscribe.

Calls are highly efficient; low wasted cost.

Recall = 24%

Only 24% of potential subscribers are captured.

Many revenue opportunities are missed.

Model is risk-averse, favoring precision over recall.

ROC-AUC

Measures ability to rank high-potential customers.

Gradient Boosting and XGBoost (~0.79) have moderate ranking power.

CatBoost (~0.61) is weak — poor pre-call decision tool.


**💡 Key Takeaways**

The dataset represents direct marketing optimization for term deposits.

Duration must be removed to avoid unrealistic predictions.

Boosting models provide actionable insights into which customers to call.

XGBoost and Gradient Boosting are preferred for realistic deployment.

Pre-call targeting relies heavily on customer history and macroeconomic context, rather than demographics alone.

**References**

UCI Machine Learning Repository: Bank Marketing Dataset
https://archive.ics.uci.edu/ml/datasets/Bank+Marketing

Chen, T., & Guestrin, C. (2016). XGBoost: A Scalable Tree Boosting System.

Prokhorenkova, L., et al. (2018). CatBoost: Unbiased Boosting with Categorical Features.
