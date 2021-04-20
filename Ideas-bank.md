 ## Redesign:
* Configure user secrets to store connection strings and other secure data (probably migrate to Azure [Key-Vault](https://azure.microsoft.com/en-us/services/key-vault/) or [App-Configuration](https://azure.microsoft.com/en-us/services/app-configuration/))
* Migrate photo storage to Azure blobs

## New features to add:
* Possibility to create an event w\ multiple locations (as a hiking route, for example)
* Possibility to create a series of events
* Implement the possibility of the integral rate of users (consider as a participant so the owner of the event)
* It would be good to force logout user when it is blocked by admin
* Implement the event's creation wizard
* Implement the event's creation draft
* Implement user-filled field for pagination
* Implement the possibility of attaching media to the event feedback

## Everything else:
* Change comments pagination to 'infinity loading' style
* New page 'About us' that implemented on the main page before user authorized
* Define politics and implement them due to user's activities and priorities
