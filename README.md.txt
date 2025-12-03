Order
Product
User

1. Get me users who purchased 'pixel 6'

select u.userid from user u join order o on u.user_id=o.user_id join product p on p.product_id=o.product_id where p.product_name='pixel 6';


You're given a CSV file customer_transactions.csv containing customer transaction data with the following columns:

● transaction_id (integer): Unique transaction identifier


● customer_id (integer): Customer identifier

● transaction_date (datetime): Date and time of the transaction

● amount (float): Total amount of the transaction

● payment_method (string): Method used for payment (e.g., 'Credit Card', 'PayPal', 'Cash') 

Your task is to write a Python script that:

1. Loads the customer_transactions.csv file into a Pandas DataFrame.

2. Determines the number of unique customers who have made at least 3 transactions.

3. Calculates the average transaction amount for each payment_method.

4. Identifies customers who have not made any transactions in the last 6 months (assume "today" is the latest transaction_date in the dataset for this calculation)

1)import pandas as pd;
df=pd.read_csv(customer_transactions.csv)

2)group by transaction_id count(*) >=3  print transaction_id
3)