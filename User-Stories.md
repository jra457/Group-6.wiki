# This Wiki includes information on user stories for the e-commerce website.
## ~ Admin User Stories

**A1 - Approving/Blocking User Accounts:** As an admin, I want to be able to approve/block user accounts, so that I can remove unwanted users from the site.

Task Breakdown:
1. Admin requests to review a user.
2. Request data of user to review.
3. If user data is valid, navigate the admin to the user's information page. Otherwise, display an error to the admin and prompt the admin to either change the provided information or abort.
4. Admin requests to block user.
5. If action is successful, display success to the admin. Otherwise, display an error to the admin.

**A2 - Approving/Removing Products:** As an admin, I want to be able to approve/remove a seller's products, so that I can remove unwanted products from the site.

Task Breakdown:
1. Admin requests to review a seller catalogue.
2. Request data of seller catalogue to review.
3. If seller catalogue data is valid, navigate the admin to the user's information page. Otherwise, display an error to the admin and prompt the admin to either change the provided information or abort.
4. Admin requests to remove item from catalogue.
5. If item is valid (exists), remove the item from the catalogue and display success to the admin. Otherwise, display an error to the admin.

**A3 - Overseeing User Actions:** As an admin, I want to oversee user actions (such as checking out), so that I can know when a user is committing an unwanted action.

Task Breakdown:
1. Admin requests to review a user.
2. Request data of user to review.
3. If user data is valid, navigate the admin to the user's information page. Otherwise, display an error to the admin and prompt the admin to either change the provided information or abort.
4. Admin requests to view user activity.
5. If action is successful, display the user's activity to the admin. Otherwise, display an error to the admin.

## ~ Customer User Stories

**B1 - Account Creation:** As a customer, I want to create an account, so that I can use the site. 
 
Task Breakdown:
1. Prompt the user to fill in data for a new account.
2. If the data is both valid AND not already present in the database, create the account (populate database with new information).
3. Display success to the user and prompt them to log in.

**B2 - Log-in/Log-out:** As a customer, I want to be able to log-out and log-in of the site, so that I am not always logged in.  

Task Breakdown:
1. Prompt the user for their information (account name and password).
2. If the data is a valid pair, then allow the user to continue to the site.

**B3 - Shopping Cart:** As a customer, I want to add items to my shopping cart, so that I can review what I am ordering and checkout. 
 
Task Breakdown:
1. User requests to access cart.
2. User requests to add an item.
3. Request the item identifier.
4. If the item identifier is valid, add the item to the cart. Otherwise, display an error to the user and request that the user enter a new value or abort.

**B4 - 'Save for Later:'** As a customer, I want to be able to save items for later, so that I can easily see which items I want without having those items in my shopping cart.

Task Breakdown:
1. User requests to view items.
2. Return the item catalogues from the product database.
3. User requests to view an item.
4. If the item exists, return the item data. Otherwise, display an error to the user.
5. User requests to save the item.
6. If the action processes successfully, display success to the user. Otherwise, display an error to the user.

**B5 - Editing User Information:** As a customer, I want to edit my user information, so that I can change my username and password.  
Task Breakdown:

1. User requests to edit account information.
2. Request new information.
3. If new information is valid, is different than the old information, and does not already exist in the database, display success to the user. Otherwise, display an error explaining the reason the action failed (invalid, no change, or duplicate) to the user.

## ~ Seller User Stories

**C1 - Posting/Removing Products:** As a seller, I want to be able to post/remove products to/from my page.

Task Breakdown:
1. User requests to edit their catalogue.
2. Return user catalogue data.
3. User adds a new item.
4. If the new item is valid (valid information and all necessary fields filled), display success to the user and add the item to their catalogue. Otherwise, display an error to the user and return them to the add item page, with a message stating what data needs to be fixed/added.
5. User removes an item.
6. If the item is valid (exists), display success to the user and remove the item from their catalogue. Otherwise, display an error to the user and return them to the remove item page, with a message stating what data needs to be fixed/added.

**C2 - Receiving Payments:** As a seller, I want to be able to receive payments for my products from customers.

Task Breakdown:
1. Customer purchases items in shopping cart.
2. Customer provides payment information.
3. Transaction information and payment information is passed to the seller database.
4. The payment for the transaction is processed.
5. Funds are transferred to the seller.

**C3 - Setting Prices:** As a seller, I want to be able to set and edit the prices for my prices.

Task Breakdown:
1. User requests to edit their catalogue.
2. Return user catalogue data.
3. User chooses to edit a catalogue item.
4. If the item exists, take the user to the item's page. Otherwise, display an error to the user.
5. User edits item price.
6. If action is successful, display success to the user. Otherwise, display an error to the user.

**C4 - Setting Stock Numbers:** As a seller, I want to be able to edit the amount of a product that is currently in stock.

Task Breakdown:
1. User requests to edit their catalogue.
2. Return user catalogue data.
3. User chooses to edit a catalogue item.
4. If the item exists, take the user to the item's page. Otherwise, display an error to the user.
5. User edits item stock.
6. If action is successful, display success to the user. Otherwise, display an error to the user.