                                                             CREATING A STAGING TABLE
    
SELECT *
FROM bank_churn;

CREATE TABLE bankchurn_staging
LIKE bank_churn;

SELECT *
FROM  bankchurn_staging;

INSERT  bankchurn_staging
SELECT *
FROM bank_churn;                                     

IDENTIFYING DUPLICATES

                                                              CREATING ROW NUMBER BY CREATING A SECOND STAGING TABLE
select *,
ROW_NUMBER() OVER(PARTITION BY CustomerID, Surname, CreditScore, Geography, Gender, Age, Tenure, Balance, NumOfPRoducts, HasCrCard, IsActiveMember, Exited) AS row_num
FROM bankchurn_staging;

WITH duplicate_cte AS
(
SELECT *,
ROW_NUMBER() OVER(PARTITION BY CustomerID, Surname, CreditScore, Geography, Gender, Age, Tenure, Balance, NumOfPRoducts, HasCrCard, IsActiveMember, Exited) AS row_num
FROM bankchurn_staging
)
SELECT *
FROM duplicate_cte
WHERE row_num > 1;

SELECT *
FROM bankchurn_staging
WHERE surname = 'Bushell';

CREATE TABLE `bankchurn_staging2` 
(
  `CustomerId` int DEFAULT NULL,
  `Surname` text,
  `CreditScore` int DEFAULT NULL,
  `Geography` text,
  `Gender` text,
  `Age` int DEFAULT NULL,
  `Tenure` int DEFAULT NULL,
  `Balance` double DEFAULT NULL,
  `NumOfProducts` int DEFAULT NULL,
  `HasCrCard` int DEFAULT NULL,
  `IsActiveMember` int DEFAULT NULL,
  `EstimatedSalary` double DEFAULT NULL,
  `Exited` int DEFAULT NULL,
  `row_num` INT
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;

SELECT *
FROM bankchurn_staging2;

INSERT INTO bankchurn_staging2
SELECT *,
ROW_NUMBER() OVER(PARTITION BY CustomerID, Surname, CreditScore, Geography, Gender, Age, Tenure, Balance, NumOfPRoducts, HasCrCard, IsActiveMember, Exited)
AS row_num
FROM bankchurn_staging;

                                                                         DELETE DUPLICATES

DELETE
FROM bankchurn_staging2
WHERE row_num > 1;

                                                                 REMOVING '?' from the names column
    SELECT *
FROM bankchurn_staging2;

SELECT Surname
FROM bankchurn_staging2
WHERE Surname LIKE '%?%';


SELECT Surname, TRIM(TRAILING '%?%' FROM Surname)
FROM bankchurn_staging2;

UPDATE bankchurn_staging2
SET Surname = TRIM(TRAILING '?' FROM Surname)
WHERE Surname LIKE '%?%';


                                                          REMOVING WHITESPACE            

UPDATE bankchurn_staging2
SET 
    Surname = TRIM(Surname),
    Geography = TRIM(Geography),
    Gender = TRIM(Gender);

                                                       CHECK DISTINCT
                                                     Everything is clear
    SELECT DISTINCT Gender
FROM bankchurn_staging2;

                                                    CHECK NULL or ' ' 
                                                       None Found
SELECT *
FROM bankchurn_staging2
WHERE Geography IS NULL
OR CreditScore = '';

                                           AFTER DATA CLEANING, YOU HAVE TO DELETE row_number COLUMN
ALTER TABLE bankchurn_staging2
DROP COlUMN row_num;


  


---------------------------------------------------------------ANALYSIS-----------------------------------------------------------



1. How many total customers are in your table?
SELECT COUNT(*) AS TotalCustomers
FROM bankchurn_staging2;

2.  How many customers exited versus how many stayed?


  MY WAY
SELECT COUNT(*) Exited
FROM bankchurn_staging2
WHERE Exited = '0';

SELECT COUNT(*) Exited
FROM bankchurn_staging2
WHERE Exited = '1';

                                                                  RIGHT WAY

SELECT Exited, 
    COUNT(*) AS customer_count
FROM bankchurn_staging2
GROUP BY Exited;


3. How many customers are in each country (France, Spain, Germany)?
SELECT Geography, Count(*) AS 'Customer Count'
FROM bankchurn_staging2
GROUP BY Geography;


5. What is the average age and average balance of all customers?

   SELECT 
    ROUND(AVG(Age), 2) AS avg_age,
    ROUND(AVG(Balance), 2) AS avg_balance
FROM bankchurn_staging2;

7. How many customers have a zero balance?

  SELECT CustomerId, Surname, Balance
FROM  bankchurn_staging2
WHERE balance= 0;

SELECT COUNT(*) AS zero_balance_customers
FROM bankchurn_staging2
WHERE Balance = 0;


SELECT 
    CustomerId, 
    Surname, 
    Balance,
    COUNT(*) OVER() AS total_zero_balance_customers
FROM bankchurn_staging2
WHERE Balance = 0;

 













SELECT *
FROM bankchurn_staging2;
