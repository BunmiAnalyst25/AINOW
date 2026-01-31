# CAPSTONE PROJECT

## About The Project

 This analysis was carried out to estimate the probability that a building will experience at least one insurance claim during its insured period, using building characteristics. The goal is to support risk-based underwriting, pricing, and inspection decisions.

 ### Tools Used
__Primary Tool__:  Python(Jupyter Notebook for Data Cleaning, Analysing and reporting)

## Exploratory Data Analysis 
### Data Cleaning and Preprocessing

    - Handling Missing Values
    - Data cleaning and formating 
    - Data engineering

## Modeling
### Feature Engineering
#### Three models were implemented and evaluated which are:
      - Logistic REgression
      - Random Forest
      - XGBoost
      

[The Detailed Analysis](<AI BOOTCAMP CAPSTONE PROJECT .ipynb>)


### Insights
**1.	Recall–precision trade-off is dominant**

         o	All models struggle with precision due to class imbalance.
         o	Improving recall requires accepting more false positives.
          
**2.	XGBoost is the best “risk detection” model**

        o	Captures 3 out of 4 buildings with claims
        o	Suitable when missing a claim is costly (insurance risk screening).
         
**3.	Logistic Regression is the most reliable overall**

        o	Highest F1 score (0.44) and strong ROC AUC 
        o	Produces stable and interpretable probabilities
        o	Best candidate for production deployment
         
**4.	Random Forest is not probability-reliable**

        o	Narrow probability range (0.48–0.52)
        o	Threshold tuning breaks performance
        o	Not suitable for risk scoring use-cases

### Recommendations
1.	**Adopt Logistic Regression as the primary risk model**
  
       o Use predicted probabilities to classify buildings into Low, Medium, and High risk tiers.
   
       o Suitable for integration into underwriting and pricing workflows.
2.	**Use XGBoost as a complementary screening model**

       o Deploy where the cost of missing a claim is high (e.g., inspections or preventive actions).
3.	**Avoid binary decision-making**

       o Models should support risk ranking, not automatic acceptance or rejection.
4.	**Align thresholds with business strategy**

       o Adjust probability cutoffs based on operational capacity and risk appetite.


### Conclussion
This analysis demonstrates that interpretable, well-calibrated models provide greater business value than complex models optimized only for accuracy. By deploying probability-based risk scores, the organization can improve underwriting decisions, proactively manage exposure, and better allocate risk management resources.



[HTML FILE](<AI BOOTCAMP CAPSTONE PROJECT .html>)



  

