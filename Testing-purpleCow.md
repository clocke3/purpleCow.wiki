In order to test purpleCow more efficiently, I highly recommend using a REST client to send and witness HTTP requests. There are many available ones like [Swagger](https://swagger.io) and [Postman](https://www.postman.com/product/rest-client/). 

I will be referencing the [desktop version of Advanced REST Client](https://install.advancedrestclient.com/install) in this page as this is my client of choice. You will see images that are compatible with it but most clients will offer a similar platform.

> > ### Get all items in database  
***
   
[[pics/get items.png]]

When starting the web API, the url automatically brings up the updated items list with what is implemented in the database. When starting, there are no items available. 

[[pics/refresh delete all.png]]

To retrieve the items database between updates, in the REST client create a GET HTTP request to the **localhost:3000/items** url.

***

### Add new item to items database
***


### Add multiple items to items database
***


### Get item from database by ID
***

[[pics/get specific id.png]]

To grab an item from the database, in the REST client create a GET Http Request to the **localhost:3000/items/id** url. id refers to the id you want to grab from the database. In the client, the item will be retrieved in the response section. In the above image, the response is seen when filtering as a RAW output.

[[pics/get browser specific id.png]]
This action can also be done from the browser by following the same url. 

***

### Update item in items database 
***


### Delete an item in database
***

[[pics/delete one by id.png]]
To delete all the items in the database, in the REST client send a DELETE HTTP Request to the **localhost:3000/items/id** url. id refers to the ID linked to the Item that the user wants to delete.

[[pics/refresh delete one by id.png]]
When you refresh the browser on the localhost:3000/items url, you will see your item has been removed.

### Delete all items in items database 
***

[[pics/delete all.png]]

To delete all the items in the database, in the REST client send a DELETE HTTP Request to the **localhost:3000/items** url.

[[pics/refresh delete all.png]]
When you refresh the browser, you will see that the items array is empty.
