Acceptance Criteria
Project Name: Online Shopping Application
Introduction

Acceptance Criteria define the conditions that must be satisfied for a user story to be accepted.

Acceptance Criteria are written using the Given–When–Then framework.

Given: Describes the initial condition.
When: Describes the action performed by the user.
Then: Describes the expected result.
US01 – Customer Registration

User Story: As a new customer, I want to register using my personal details so that I can create an account.

Scenario 1: Successful Registration
Given the customer is on the registration page.
When the customer enters valid details and clicks Register.
Then the system should create a new account and display a success message.
Scenario 2: Invalid Email
Given the customer is on the registration page.
When the customer enters an invalid email address.
Then the system should display an email validation message.
Scenario 3: Empty Mandatory Fields
Given the customer is on the registration page.
When the customer clicks Register without entering mandatory details.
Then the system should display validation messages.
US02 – Customer Login

User Story: As a registered customer, I want to log in using my email and password so that I can securely access my account.

Scenario 1: Successful Login
Given the customer has already registered.
When the customer enters a valid email and password and clicks Login.
Then the system should log in the customer and redirect to the home page.
Scenario 2: Invalid Login Credentials
Given the customer is on the login page.
When the customer enters an incorrect email or password.
Then the system should display an appropriate error message.
Scenario 3: Empty Login Fields
Given the customer is on the login page.
When the customer clicks Login without entering credentials.
Then the system should display mandatory field validation messages.
US03 – Search Products

User Story: As a customer, I want to search for products by name or category so that I can easily find the products I need.

Scenario 1: Search Existing Product
Given the customer is on the shopping application.
When the customer enters an existing product name in the search box and clicks Search.
Then the system should display relevant products.
Scenario 2: Search by Category
Given the customer is on the product search page.
When the customer selects a product category.
Then the system should display products belonging to that category.
Scenario 3: Product Not Found
Given the customer is on the shopping application.
When the customer searches for an unavailable product.
Then the system should display a No Products Found message.
US05 – Add Products to Cart

User Story: As a customer, I want to add products to my shopping cart so that I can purchase multiple products together.

Scenario 1: Add Product to Cart
Given the customer is viewing an available product.
When the customer clicks Add to Cart.
Then the system should add the selected product to the shopping cart.
Scenario 2: View Shopping Cart
Given the customer has added products to the cart.
When the customer opens the shopping cart.
Then the system should display the selected products, quantities, and prices.
Scenario 3: Remove Product from Cart
Given the customer has added a product to the cart.
When the customer clicks Remove.
Then the system should remove the selected product from the shopping cart.
US06 – Place an Order

User Story: As a customer, I want to place an order so that I can purchase the products in my shopping cart.

Scenario 1: Successful Order Placement
Given the customer has products in the shopping cart.
When the customer enters a valid delivery address and confirms the order.
Then the system should create the order and display an order confirmation message.
Scenario 2: Empty Shopping Cart
Given the customer has an empty shopping cart.
When the customer attempts to place an order.
Then the system should prevent order placement and display an appropriate message.
Scenario 3: Missing Delivery Address
Given the customer has products in the shopping cart.
When the customer attempts to place an order without a delivery address.
Then the system should display a delivery address validation message.
US07 – Online Payment

User Story: As a customer, I want to make online payments so that I can complete my purchase securely.

Scenario 1: Successful Payment
Given the customer has confirmed an order and selected an online payment method.
When the customer completes the payment successfully.
Then the system should update the payment status to Successful and confirm the order.
Scenario 2: Failed Payment
Given the customer is on the payment page.
When the payment transaction fails.
Then the system should display a payment failure message.
Scenario 3: Payment Cancellation
Given the customer is processing an online payment.
When the customer cancels the payment.
Then the system should display the payment cancellation status.
Conclusion

Acceptance Criteria help developers understand the expected functionality and help QA testers verify whether each user story meets the business requirements.
