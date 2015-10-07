# Payme
Payment system for the online office.  
User beeps their card. A page with user info and saldo is displayed and allows the user to perform an operation(Select product, Add money, subtract money, undo previous operation)  
Integration in Onlineweb for adding money using Stripe.

## Functionality
* Adding and subtracting money
* Undo / revert transaction
* Keep stock
* Buying products
* Possibility for users to add money using Stripe
* Adding/Setting RFID (Might have to be done in Onlineweb as it should be authenticated)

## Objects

### Product Category
* Name

### Product
* Name
* Price
* In Stock
* Product Category

### Transaction
* User
* Money diff (minus for subtraction, plus for addition) (Optional)
* Product (Optional)
* Timestamp

### OnlineUser
* Add saldo field

# Rest points
* 