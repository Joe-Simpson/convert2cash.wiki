## Clients
### Required fields
* First Name
* Surname
* Title
* Postcode
* Address(?)
* Date of Birth
* Phone number
* Id [drop down selector]
* Client banned
* Notes
* Picture (webcam capture or file upload)

## Buy-back
### Required fields
* Make
* Model
* Description
* Serial#/NEI
* Boxed Y/N
* Condition
  * Like new
  * Good
  * Fair
  * Poor
  * Faulty/Damaged
* Notes
* Loan amount
* Term of Buyback
  * 1 week
  * 2 week
  * 3 week
  * 1 month
* Operator
* Tabs
  * Buyback
  * Renew
  * Clone
  * Seize stock

## Buy-In
### Required fields
* Make
* Model
* Description
* Serial#/NEI
* Boxed Y/N
* Passcode
* Condition
  * Like new
  * Good
  * Fair
  * Poor
  * Faulty/Damaged
* Operator
* Cost price
* Pay cash
* Selling price

## Sales
### Required fields
* Operator
### Process
* Find item from stock
  * Option to add customer details
* Adjust price (if needed)
* Payment type
  * Cash
  * Card

## Deposit Scheme
### Required fields
* Operator
### Process
* Find item from stock
* Add customer details
* Adjust selling price of item
* Deposit required minimum £20
* Additional payment
* Complete sale
  * Option to cancel or layaway

## To Do's
* Client photo upload
* Items/Stock
  * Table migration
  * Item partial blade
* Check for possible GDPR implications
* ~~Customer ID verification should be a drop down selector~~
* ~~New field "Customer Banned" needs including~~
* ~~Duplicate customers was an issue due to a change of address~~
* Sort out the formatting of client.blade.php
  * Layout is a bit iffy
  * Some inputs too large
* Overall formatting overhaul
  * ~~Top Nav may not be required~~
  * ~~Use sidebar for main navigation and log in/log out/current user~~
  * Make sidebar pretty
  * Display current location at the top of the page in a generic title
* General structure overhaul
  * Partials and blades
  * Validation