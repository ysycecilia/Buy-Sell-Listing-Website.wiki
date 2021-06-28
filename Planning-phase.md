## Planning phase tasks (3 days, from June 25 to 27)

### 👍 pick our project: Buy/Sell Listing Website

### 👍 user cases (mvp and stretch)
MVP
* As a user, I want to see all available items, because I want to buy something
* As a user, I want to filter price within a range, because I want to buy something under my budget
* As a user, I want to be able to create a listing buy/sell, because I need to buy/sell an item
* As a user, I want to be able to view my listings in one place, because I want to know if others can see it
* As a user, I want to be able to delete my listings, because it's not available for sale any more
* As a user, I want to be able to edit my listings, because I want to update the info
* As a user, I want to be able to message sellers or buyers, because I need to negotiate 
* As a user, I want to fav items and save them for later, because I’m still thinking if I will buy the item(s)

Stretch
* As a user, I want to be able to filter items by keywords
* As a user, I want to be able to see the number of views on my listing
* As a user, I want to be able to have my listing status(pending, sold, private/public)
* As a user, I want to be able to visit the seller’s collection/account because I might be interested in something else they have as well
* As a user, I want to be able to rate sellers/buyers that I transacted with because we need trustworthy transactions
* As a user, I want to be able to delete my account because I might not need it after I did my business
* As a user, I want to update an avatar, because I like to use the pic I like

### 👍 ERD
<img width="784" alt="Screen_Shot_2021-06-27_at_8 32 16_PM" src="https://user-images.githubusercontent.com/50991907/123564648-2f0f7b80-d788-11eb-91bf-376a2f0bdacb.png">

### Routes
* display home page with all avaliable listings  `get /home`
* display a specific listing  `get /listings/:id`
* display a user's info  `get /users/:userId`
* display all listings created by one user  `get /users/:userId/listings`
* display all favourited/saved listings by one user  `get /users/:userId/favourites`
* create a new listing  `post /listings`
* update/edit a existing listing  `post /listings/:id`
* delete a existing listing  `delete /listings/:id/delete`
### Wireframes 
### Setup env (github, database…)
### Assign work 


***

### References
##### CDN 
https://imagekit.io/blog/what-is-image-cdn-guide/ 
<br />
https://robert-keller22.medium.com/upload-and-download-images-to-a-postgres-db-node-js-92e43f232ae4