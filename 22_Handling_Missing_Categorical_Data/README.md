### Summary

This video tutorial focuses on **handling missing values in technical and categorical data**, particularly within datasets like medical or housing data, and demonstrates practical imputation techniques for use in machine learning workflows. The presenter explains two primary strategies for imputing missing data:  

1. **Replacing missing values with the most frequent category (mode)**  
2. **Creating a new category explicitly named "missing" for missing values**

The video emphasizes the limitations of using mean or median imputation for technical categorical data and highlights when and why mode imputation is preferable. It also discusses the impact of these imputation methods on data distribution and model performance.

---

### Key Concepts and Techniques

- **Mode Imputation for Technical Categorical Data:**  
  When numerical mean or median imputation is not applicable to categorical columns (e.g., city names like Mumbai, Delhi, Kolkata), replacing missing values with the **most frequent category (mode)** is recommended.  
  - Example: If Mumbai appears most frequently, all missing city values get replaced with "Mumbai."

- **New Category Imputation for High Missingness:**  
  If a column has a high percentage of missing values (greater than 5%), creating a **new category named "missing"** is suggested. This explicitly informs machine learning algorithms about missingness as a separate class.  
  - This method helps when missing values are **not random** and are significant in volume.

- **Limitations of Mode Imputation:**  
  - Changes the original data distribution by over-representing the mode class.  
  - Works best when missing values are random and limited in percentage.

- **Usage in Machine Learning:**  
  - Explicitly marking missing data helps algorithms learn better patterns.  
  - Assigning special values like -99 or "missing" as categories signals missingness during training.

---

### Practical Example: Housing Dataset Case Study

The video uses a **housing dataset** with approximately 85 columns but focuses on three for demonstration:

| Column             | Type           | Description                                 |
|--------------------|----------------|---------------------------------------------|
| Fireplace Quality  | Categorical    | Quality rating of the fireplace             |
| Garage Quality     | Categorical    | Quality rating of the garage                 |
| Sale Price         | Numerical      | Target variable representing house price   |

- **Observations:**  
  - Fireplace Quality had about 5% missing values. Mode imputation (filling with the most frequent category) was applied here.  
  - Garage Quality had about 60% missing values, making mode imputation less effective; hence a new "missing" category was created for this attribute.

- **Impact on Distribution:**  
  - After mode imputation, some categories dominated disproportionately, which is a cautionary aspect to consider.  
  - Creating a missing category preserved data distribution and provided better insights for the model.

- **Validation:**  
  - Frequency validation and probability density function (PDF) plots were used to compare distributions before and after imputation.  
  - This confirmed that mode imputation minimally affected sale price distribution when missing values were low.  
  - For columns with high missingness, category creation resulted in more balanced and meaningful data.

---

### Technical Details & Recommendations

- **When to Use Mode Imputation:**  
  - When missing values are less than or around 5%.  
  - Suitable for columns with clearly defined categorical values and limited missing data.

- **When to Create a Missing Category:**  
  - When missing values exceed a threshold (e.g., >10%).  
  - When missingness is not random or might carry meaningful information.  
  - Helps machine learning algorithms to handle missing data explicitly.

- **Avoid Using Mean/Median for Categorical Data:**  
  - These measures are not applicable for categorical variables.  
  - Mode is the better statistic for imputation in such cases.

- **Data Distribution Considerations:**  
  - Imputation methods can distort data distribution; thus, visual validation (e.g., histograms, PDFs) is critical.

---

### Summary Table of Imputation Techniques

| Technique                  | When to Use                      | Description                                       | Pros                                    | Cons                                             |
|----------------------------|---------------------------------|-------------------------------------------------|-----------------------------------------|--------------------------------------------------|
| Mode Imputation             | Low missing percentage (<5%)    | Replace missing values with most frequent value | Simple, fast, preserves categorical nature | Can bias distribution towards mode category      |
| New Category Imputation     | High missing percentage (>10%)  | Create a "missing" category for missing values  | Explicitly signals missingness           | May add noise if missingness is random            |
| Mean/Median Imputation      | Numerical data only              | Replace with mean or median values               | Effective for numerical data             | Not suitable for categorical data                 |

---

### Key Insights

- **Imputation is context-dependent:** The choice depends on data type, missing value percentage, and missingness pattern.  
- **Mode imputation is the default for categorical data with limited missing values.**  
- **Creating a missing category is essential when missing data is significant or non-random.**  
- **Imputation affects data distribution and model behavior, so always validate results visually and statistically.**

---

### Conclusion

The video provides a clear framework for handling missing values in categorical and technical datasets, combining theoretical understanding with practical examples. It highlights the importance of choosing the right imputation method to maintain data integrity and improve machine learning model performance. The presenter also promises to explore more advanced techniques like random value imputation and multivariate imputation in future videos.

---

### Keywords

- Missing Values  
- Mode Imputation  
- New Category Imputation  
- Technical Data  
- Categorical Data  
- Data Distribution  
- Machine Learning Preprocessing  
- Housing Dataset  
- Imputation Techniques  
- Data Validation