Welcome to the project-1-team-infinite wiki!


Data Factory:

This class creates test data for our org.
For the contact object we first start with creating lists for the pool of names and phone numbers we will pull from then grabbing a random name and phone number and assigning it to the contact then adding it to the list.
For the address object we start with creating lists for the pool of address items then grabbing at random and assigning it to the address then adding it to the list.
We have a function creating an inhabitant object then assigning a contact and address to the inhabitant.
There is also a method creating routes and inserts them into the database, the returns them.
The mail creation method will add a new inhabitant(with a new address and contact) to the mail object and fill in the other fields for the mail item.


Packages in Shipping Controller:

This class will grab the current users ID and it will be used to grab the mail that is associated with current user.
There is a query selecting the contact that's associated with the current user.
The code then selects an inhabitant for the contact of the current logged in user and adds it to a list.
Then loop through the inhabitant list and for every inhabitant loop through a list of mail where the delivery status is out for delivery and the contact ID matches the user id of the logged in user.


Tracking Code Search Controller:

This class will create a list of mail where the name entered in the search box matches the name of a piece of mail in the database.