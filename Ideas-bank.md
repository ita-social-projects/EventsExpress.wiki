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
* Ability to report the event
* Ability to put event on hold
* Ability to leave feedback to the event when it is finished
* Ability to create a cooperative event with 2+ owners and moderators
* Integrated event stream window for online/mixed events
* Ability to ban the event participants by the creator of the event
* Add a verification badge to the popular event creators or official individuals/companies

## Everything else:
* Change comments pagination to 'infinity loading' style
* New page 'About us' that implemented on the main page before user authorized
* Define politics and implement them due to user's activities and priorities
