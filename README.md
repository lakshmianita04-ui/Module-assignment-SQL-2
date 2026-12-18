# Module-assignment-SQL-2
Solution  

Project Steps and Objectives:

Data Cleaning: (5 marks)
Handling Missing Values and Outliers:
Impute mode for the following columns: Tenure, CouponUsed, OrderCount.
Impute mean for the following columns, and round off to the nearest integer if required: WarehouseToHome,HourSpendOnApp,OrderAmountHikeFromlastYear,DaySinceLastOrder.

select * from customer_churn;
select round(avg(WarehouseToHome)) as updated_WarehouseToHome from customer_churn;
The answer displayed as 16 by rounding and finding the average of  WarehouseToHome from the table.
set sql_safe_updates=0;
update customer_churn set WarehouseToHome=16 where WarehouseToHome is null;
select * from customer_churn;

set sql_safe_updates=0;
update customer_churn set WarehouseToHome=16 where WarehouseToHome is null;
select * from customer_churn;

select round(avg(HourSpendOnApp)) as updated_HourSpendOnApp from customer_churn;
set sql_safe_updates=0;
update customer_churn set HourSpendOnApp=3 where HourSpendOnApp is null;
select * from customer_churn;

select round(avg(OrderAmountHikeFromlastYear)) as updated_OrderAmountHikeFromlastYear from customer_churn;
set sql_safe_updates=0;
update customer_churn  set OrderAmountHikeFromlastYear=16 where OrderAmountHikeFromlastYear is null;
select * from customer_churn;

select round(avg(DaySinceLastOrder)) as updated_DaySinceLastOrder from customer_churn;
set sql_safe_updates=0;
update customer_churn set DaySinceLastOrder=5 where DaySinceLastOrder is null;
select * from customer_churn;

Impute mode for the following columns: Tenure, CouponUsed, OrderCount.

select tenure from customer_churn where tenure is not null group by tenure order by count(*) DESC limit 1;
update customer_churn set tenure=1 where tenure is null;
select * from customer_churn;

select CouponUsed from customer_churn where CouponUsed  is not null group by CouponUsed order by count(*)DESC limit 1;
update customer_churn set  CouponUsed=1 where CouponUsed  is null;
select *  from  customer_churn;

select OrderCount from customer_churn where OrderCount  is not null group by OrderCount  order by count(*) DESC limit 1;
update customer_churn set OrderCount=2 where OrderCount is null; 
select * from  customer_churn;

Handle outliers in the 'WarehouseToHome' column by deleting rows where the values are greater than 100.
set sql_safe_updates=0;
delete from customer_churn where WarehouseToHome>100;
select * from  customer_churn;

Dealing with Inconsistencies:
Replace occurrences of “Phone” in the 'PreferredLoginDevice' column and “Mobile” in the 'PreferedOrderCat' column with “Mobile Phone” to ensure uniformity.

select CONCAT(PreferedOrderCat,PreferredLoginDevice)from customer_churn;
set sql_safe_updates=0;
update customer_churn set PreferredPaymentMode='Cash on Delivery' where PreferredPaymentMode='COD';
select * from customer_churn;

set sql_safe_updates=0;
update customer_churn set PreferredPaymentMode='Credit Card' where PreferredPaymentMode='CC';
select * from customer_churn;

Standardize payment mode values: Replace "COD" with "Cash on Delivery" and "CC" with "Credit Card" in the PreferredPaymentMode column.
select PreferedOrderCat as PreferredOrderCat,HourSpendOnApp as HoursSpentOnApp from  customer_churn;
select * from  customer_churn;
Data Transformation: (3 marks)
Column Renaming:
Rename the column "PreferedOrderCat" to "PreferredOrderCat".
select PreferedOrderCat as PreferredOrderCat,HourSpendOnApp as HoursSpentOnApp from  customer_churn;
select * from  customer_churn;

Rename the column "HourSpendOnApp" to "HoursSpentOnApp".
select PreferedOrderCat as PreferredOrderCat,HourSpendOnApp as HoursSpentOnApp from  customer_churn;
select * from  customer_churn;

Creating New Columns:
Create a new column named ‘ComplaintReceived’ with values "Yes" if the corresponding value in the ‘Complain’ is 1, and "No" otherwise.
set sql_safe_updates=0;
alter table customer_churn add ComplaintReceived varchar(10);
update customer_churn set ComplaintReceived='Yes' where Complain=1;
select * from customer_churn;
set sql_safe_updates=0;
update customer_churn set ComplaintReceived='No'where Complain!=1;
select * from customer_churn;

Create a new column named 'ChurnStatus'. Set its value to “Churned” if the corresponding value in the 'Churn' column is 1, else assign “Active”.
alter table customer_churn add ChurnStatus varchar(20);
set sql_safe_updates=0;
update customer_churn set ChurnStatus='Churned' where Churn=1;
select * from customer_churn;

set sql_safe_updates=0;
update customer_churn set ChurnStatus='Active' where Churn!=1;
select * from customer_churn;

Drop the columns "Churn" and "Complain" from the table.
alter table  customer_churn drop column Churn;
alter table customer_churn drop column Complain;
select * from customer_churn;


a) Create a ‘customer_returns’ table in the ‘ecomm’ database and insert the following data:

create table customer_returns (
ReturnID      INT ,
CustomerID    INT  PRIMARY KEY,
ReturnDate    date,
RefundAmount  int
);
Insert into customer_returns(ReturnID ,CustomerID ,ReturnDate, RefundAmount)values
(1001 ,50022 ,'2023-01-01', 2130),
(1002, 50316 ,'2023-01-23', 2000),
(1003 ,51099 ,'2023-02-14', 2290),
(1004, 52321 ,'2023-03-08' ,2510),
(1005, 52928 ,'2023-03-20' ,3000),
(1006, 53749, '2023-04-17', 1740),
(1007, 54206 ,'2023-04-21', 3250),
(1008 ,54838, '2023-04-30 ',1990);
select * from customer_returns;


Display the return details along with the customer details of those who have churned and have made complaints.
select * from customer_returns;
select c.CustomerID,c.ChurnStatus,c. Tenure,c.CityTier,c.PreferredPaymentMode,c.PreferredOrderCat,c.ComplaintReceived,r.ReturnID,r.CustomerID,r.ReturnDate,r. RefundAmount
from customer_churn as c
inner join customer_returns as r
on c.CustomerID=r.CustomerID;


