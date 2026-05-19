### Summary: Handling Missing Data in Feature Engineering

This video provides an in-depth introduction to **handling missing data** during feature engineering, emphasizing the critical need to address missing values before training machine learning models. The presenter outlines the challenges, techniques, and best practices for managing missing data in datasets.

---

### Key Concepts and Definitions

- **Missing Data Problem:** Machine learning algorithms generally cannot handle missing values directly, which hampers model training and accuracy. It is the data scientist’s responsibility to preprocess data by properly handling missing data before model training.

- **Complete Case Analysis (CCA):** Also called **listwise deletion**, this technique removes any observation (row) containing missing values in any feature column. Only rows with no missing data across all columns are retained.

- **Types of Missingness:**
  - **Missing Completely At Random (MCAR):** Missing values are randomly distributed across the dataset.
  - **Missing At Random (MAR):** Missingness depends on observed data but not on the missing data itself.
  - **Not Missing At Random (NMAR):** Missingness depends on the missing data itself.

- **Imputation:** Techniques to fill missing values rather than removing them, including univariate and multivariate methods.

---

### Overview of Techniques to Handle Missing Data

| Technique                     | Description                                                                 | Usage Conditions & Notes                              |
|-------------------------------|-----------------------------------------------------------------------------|-----------------------------------------------------|
| **Removing Rows (Complete Case Analysis)** | Drop rows containing any missing value.                                   | Best when missingness is MCAR and percentage of missing data is low (e.g., <5%). Easy but may discard a lot of data. |
| **Univariate Imputation**      | Fill missing values in a single column using statistics like mean, median, mode, or random draws from distribution. | Suitable for numerical or categorical data separately. Simple but ignores relationships between features. |
| **Multivariate Imputation**    | Use machine learning algorithms (like Iterative Imputer or KNN Imputer) to fill missing values based on other features. | More sophisticated, captures inter-feature relations, used in later steps. |
| **Dropping Columns**            | Remove columns with very high missing data percentages (e.g., 95% missing). | Applied when a column is mostly missing and thus not informative. |

---

### Advantages and Disadvantages of Complete Case Analysis (Removing Rows)

- **Advantages:**
  - Very simple to implement.
  - No need for complex data manipulation.
  - Maintains original data distribution if missing data is MCAR.
  
- **Disadvantages:**
  - Can discard a large fraction of data, reducing statistical power.
  - Not suitable if missingness is systematic (MAR or NMAR).
  - Model trained on reduced data may fail to handle missing values in production, leading to poor performance.

---

### When to Use Complete Case Analysis

- Applicable when:
  - Missing data is **Missing Completely At Random** (MCAR).
  - The percentage of missing data per column is low (commonly below 5%).
- Not recommended if missing data is systematic or large portions of data are missing.
- If columns have extremely high missing rates (e.g., 95%), consider dropping the entire column instead.

---

### Practical Example: Real-World Dataset Analysis

- Dataset: Job applicant data with various features such as enrollment ID, city, development index, gender, experience, education, company size/type, training hours, and hiring target.
  
- Missing data analysis revealed:
  - Some columns like **gender** had ~23% missing values.
  - Others like **company size** and **company type** had ~30% missing.
  - Columns such as **city development index** and **education level** had ~2% missing.
  
- Decision: Apply Complete Case Analysis only on columns with missing data below 5% (city development index, enrollment university, education level, experience, training hours) to retain maximum data.

- For categorical features (e.g., enrollment university, education level), it is important that the distribution of categories remains stable before and after imputation or deletion.

- Visualizations (histograms and density plots) were used to verify that the data distribution remains consistent after removing missing data, validating the MCAR assumption.

---

### Important Technical Notes on Applying CCA:

- Always check whether missingness is random (MCAR) before applying CCA.
- Evaluate the percentage of missing values per column; avoid CCA if missingness exceeds 5-10% per column.
- After removing missing data, compare distributions of key features before and after to ensure data integrity.
- For numerical data, histograms and KDE plots are useful for distribution comparison.
- For categorical data, maintain category proportions to prevent bias.

---

### Planned Follow-Up Topics (Upcoming Videos)

- Univariate imputation techniques (mean, median, mode replacement).
- Multivariate imputation using machine learning algorithms.
- Advanced imputation methods and tools (e.g., Iterative Imputer, KNN).
- Handling missing data in categorical features.
- Limitations and performance considerations for different imputation strategies.

---

### Summary of Best Practices for Handling Missing Data

- **Understand your data:** Analyze missingness pattern and type (MCAR, MAR, NMAR).
- **Choose appropriate technique:** Use CCA only if missing values are random and minimal.
- **Validate post-processing:** Check whether data distribution remains consistent after missing data handling.
- **Avoid blind deletion:** Do not drop rows or columns arbitrarily; high missingness columns may need to be dropped.
- **Imputation preferred for production models:** Since models need to handle future missing data, imputation is often better than deletion.
  
---

### Keywords

- **Missing Data / Missing Values**
- **Complete Case Analysis (CCA) / Listwise Deletion**
- **Missing Completely At Random (MCAR)**
- **Imputation (Univariate and Multivariate)**
- **Feature Engineering**
- **Data Distribution**
- **Machine Learning Preprocessing**

---

**This video serves as a foundation for data scientists to effectively manage missing data, ensuring robust and reliable machine learning models by applying appropriate preprocessing methodologies grounded in data characteristics.**