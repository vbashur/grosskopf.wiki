# BonBravo


## Purchase

Purchase is a single action record which tracks customer purchase at merchant's point

### Model description

purchase | 
------- |
ID |
date |
merchant **(PK)** |
customer **(PK)** |
reward ID _(nullable)_ |
campaign ID _(nullable)_ |


## Campaign

Campaign defines a rule when and how customer receives a reward.
The number of purchases required to complete the campaign is defined at policy` 


### Model description

campaign | type | description |
------- | ------- | ------ |
ID | UUID | _unique id_ |
description | TEXT | _merchant's description |
spot_number | NUMBER | the number of purchases required to complete the campaign |
discount | FLOAT | discount value received on campaign completion |
discount_unit | STRING | Enumeration value that identifies the discount (possible values are: PERCENTAGE, ITEMS_NUMBER, PRICE_DEDUCTED) | 
expiration_date | TIMESTAMP | the day when campaign expires |
code | <BLOB or STRING> | QR code or reference to QR code | 


## Reward

Reward is brought to customer from merchant on the completion of Loyalty campaign

### Model description

In a sense of data base record reward identifies that customer completed the campaign. Details about the completed campaign and date of completion could be derived from purchase that is tracked (recorded) within the given reward record (see _purchase ID_)

Reward db model is represented as follows

reward | 
------- |
ID |
purchase ID |

### How to receive the reward
Customer should make a purchase. Prior putting the purchase into the database 



## Customer

Customer is a person who makes purchases (triggers adding purchases into the corresponding table)

### Model description

Customer db model is represented as follows

column | type | description
------- | ------ | ------ 
ID | int | unique **(PK)**
first_name | varchar(100) | optional 
last_name | varchar(100) | optional 
nickname | varchar(100) | optional (required when customer doesn't want to specify a real name)
birth_date | Date('YYYY-MM-DD') | optional 
registered_on | Date('YYYY-MM-DD') | mandatory  
gender | varchar(100) | optional 

## Merchant
Merchant is a business that can accept purchases, manage campaigns and handle rewards

### Model description

Merchant db model is represented as follows

column | type | description
------- | ------ | ------ 
ID | int | unique **(PK)**
first_name_contact | varchar(100) | mandatory
last_name_contact | varchar(100) | mandatory
company_name | varchar(100) | optional 
company_address | varchar(100) | optional 
registered_on | Date('YYYY-MM-DD') | mandatory
tax_information | varchar(100) | optional 
