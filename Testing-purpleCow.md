In order to test purpleCow more efficiently, I highly recommend using a REST client to send and witness HTTP requests. There are many available ones like [Swagger](https://swagger.io) and [Postman](https://www.postman.com/product/rest-client/). 

I will be referencing the [desktop version of Advanced REST Client](https://install.advancedrestclient.com/install) in this page as this is my client of choice. You will see images that are compatible with it but most clients will offer a similar platform.

> > ### Get all items in database  
***
   
[[pics/get items.png]]

When starting the web API, the url automatically brings up the updated items list with what is implemented in the database. When starting, there are no items available. 

[[pics/refresh delete all.png]]

To retrieve the items database between updates, in the REST client create a GET HTTP request to the **localhost:3000/items** url.

***

### Add new item to database
***
[[pics/content type post.png]]

To add a new item to the database, in the REST client create a POST HTTP request to the **localhost:3000/items** url. DO NOT SEND THE REQUEST YET! We need to make the changes first. 
In the REST Client, create a header with the Name "Content-Type" and the Value "application/json". This will allow you to input the requested change in JSON format. 

[[pics/post one input.png]]

Then, click on the Body tab and type in your item. For this update, we are adding an Item with the name "Debbie" and the ID of 1. 

**NOTE: You can only input items with different IDs. If you try to add an Item with an id that already exists in the database, the request will fail. **

[[pics/refresh post one item.png]]
After refreshing the browser url, you will notice that the item is present in the database.

### Add multiple items to items database
***
[[pics/content type post.png]]
In the REST Client, create a header with the Name "Content-Type" and the Value "application/json". This will allow you to input the requested change in JSON format. 
[[pics/post multiple items new endpoint.png]]. 

Then, click on the Body tab and type in your items. To format this, you need to separate your items by commas and encapsulate them in brackets, like shown above.
Then, in the REST client create a POST Http request to the **localhost:3000/items2** url. We are making this request to a different endpoint. 

[[pics/console message post multiple.png]]
In the response console of the REST client, a message will pop up saying that the items were added to the database. However they are not shown in the /items url. 

[[pics/refresh browser multi items.png]]
To see the update, go back to the **localhost:3000/items** url.

### Get item from database by ID
***

[[pics/get specific id.png]]

To grab an item from the database, in the REST client create a GET Http Request to the **localhost:3000/items/id** url. id refers to the id you want to grab from the database. In the client, the item will be retrieved in the response section. In the above image, the response is seen when filtering as a RAW output.

[[pics/get browser specific id.png]]
This action can also be done from the browser by following the same url. 

***

### Update item in items database 
***
[[pics/put update 2.png]]

To update an Item in the database, in the REST client create a PUT Http Request to the **localhost:3000/items/id** url. id refers to the ID linked to the Item that you want to update. DO NOT SEND THE REQUEST YET! We need to make the changes first.

[[pics/content type post.png]]

In the REST Client, create a header with the Name "Content-Type" and the Value "application/json". This will allow you to input the requested change in JSON format. 

[[pics/put update 2 json.png]]

Then, click on the Body tab and type in your item and the updates needed. This update can only change the name and the id. You cannot add new parameters. For this update, we are changing item with id 2 (which has a name of "Adam). We will be changing the Item's name to "Abraham". Now send the request.

[[pics/refresh put update 2.png]]

After refreshing the browser url, you will notice that Adam's name was changed.

### Delete an item in database
***

[[pics/delete one by id.png]]
To delete all the items in the database, in the REST client send a DELETE HTTP Request to the **localhost:3000/items/id** url. id refers to the ID linked to the Item that the user wants to delete. In this example, we are removing Item with name "Debbie" and an ID of 1. 

[[pics/refresh delete one by id.png]]
When you refresh the browser on the localhost:3000/items url, you will see your item has been removed.

### Delete all items in items database 
***

[[pics/delete all.png]]

To delete all the items in the database, in the REST client send a DELETE HTTP Request to the **localhost:3000/items** url.

[[pics/refresh delete all.png]]
When you refresh the browser, you will see that the items array is empty.
