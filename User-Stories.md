# This Wiki includes information on user stories for the e-commerce website.
## Customer User Stories

**A1 - Account Creation:** As a customer, I want to create an account, so that I can use the site.  
#### Task Breakdown:
1. Prompt the user to fill in data for a new account.
2. If the data is both valid AND not already present in the database, create the account (populate database with new information).
3. Display success to the user and prompt them to log in.

**A2 - Log-in/Log-out:** As a customer, I want to be able to log-out and log-in of the site, so that I am not always logged in.  
#### Task Breakdown: 
1. Prompt the user for their information (account name and password).
2. If the data is a valid pair, then allow the user to continue to the site.

**A3 - Shopping Cart:** As a customer, I want to add items to my shopping cart, so that I can review what I am ordering and checkout.  
#### Task Breakdown: 
1. Prompt the user to login.
2. If the login is successful, continue to the site.
3. User requests to access cart.
4. User requests to add an item.
5. Request the item identifier.
6. If the item identifier is valid, add the item to the cart. Otherwise, display an error to the user and request that the user enter a new value or abort.

**A4 - 'Save for Later:'** As a customer, I want to be able to save items for later, so that I can easily see which items I want without having those items in my shopping cart.
#### Task Breakdown: 
1. 
2. 

**A5 - Saving Items:** As a customer, I want to have the items in my shopping cart and 'save for later' be saved, so that I can log-out and still be able to see what items were in my shopping cart. 
#### Task Breakdown: 
1. 
2. 

**A6 - Editing User Information:** As a customer, I want to edit my user information, so that I can change my username and password.  
#### Task Breakdown: 
1. 
2. 

## Seller User Stories
| ID              | Title      | User Story               |
| --------------- | -------    | -------------------      |
| B1 | Posting/Removing Products | As a seller, I want to be able to post/remove products to/from my page. |
| B2 | Receiving Payments | As a seller, I want to be able to receive payments for my products from customers. |
| B3 | Setting Prices | As a seller, I want to be able to set and edit the prices for my products. |
| B4 | Setting Stock Numbers | As a seller, I want to be able to edit the amount of a product that is currently in stock. |

## Admin User Stories
| ID              | Title      | User Story               |
| --------------- | -------    | -------------------      |
| C1 | Approving/Blocking User Accounts | As an admin, I want to be able to approve/block user accounts, so that I can remove unwanted users from the site. |
| C2 | Approving/Removing Products | As an admin, I want to be able to approve/remove a seller's products, so that I can remove unwanted products from the site. |
| C3 | Overseeing User Actions | As an admin, I want to oversee user actions (such as checking out), so that I can know when a user is committing an unwanted action. |
