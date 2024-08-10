**Data Pre-processing**
1) Convert data type of variables which are misclassified.
2) Removing Duplicate records
3) Removing Unique value variables
4) Removing Zero variance variables
5) Outlier Treatment : 
* Using Boxplot: Q3+(1.5*IQR) & Q1-(1.5*IQR)
* Standardization: +/- 3 Sigma approach
* Capping & Flooring
6) Missing Value Treatment : 
* Remove records if NA's are less than 5%
* Remove if NA's are 50% in any variable
* Impute with Mean/Median, if variable is numeric and with Mode if variable is categorical
7) Removing the highly correlated variables
8) Multicollinearity (VIF > 5)