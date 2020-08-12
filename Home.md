Welcome to the project-1-team-infinite wiki!

Data Factory:
For the contact object we first start with creating lists for the pool of names and phone numbers we will pull from then grabbing a random name and phone number and assigning it to the contact then adding it to the list.
For the address object we start with creating lists for the pool of address items then grabbing at random and assigning it to the address then adding it to the list.
We have a function creating an inhabitant object then assigning a contact and address to the inhabitant.
There is also a method creating routes and inserts them into the database, the returns them.
The mail creation method will add a new inhabitant(with a new address and contact) to the mail object and fill in the other fields for the mail item.

Past Delivery Controller:
The Visualforce page which displays a list of previously delivered mail records is unique because it only presents the current users mail records.  The first block of code in this class is used for identifying the user ID for the current user.  In the following portion of the code we initialized a List of inhabitants.  We then select the contact that's associated with the current user. It then selects an inhabitant for the contact of the current logged in user and adds it to our previously created inhabitant List.  We then loop through the inhabitant list and for every inhabitant we then loop through a list of mail
            // where the delivery status is delivered and the contact ID mataches the user id of the 
            // logged in user.