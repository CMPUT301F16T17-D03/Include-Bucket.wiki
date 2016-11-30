_**Needed for Project Part 4: Due November 14, 2016**_

## Have done by October 30, 2016 -- Done

The core of the application is for users to create and accept ride requests. Thereby, the first few user stories should be done first, as they constitute the simplest form of the application.

    User Account Created --> Request Made by Rider --> Request Accepted by Driver

### Create User Account

_**US 03.01.01**_
_As a user, I want a profile with a unique username and my contact information._  
- The first thing a user sees is the Login/Create Account activity
- Without a User account, the application cannot be used


### Requests

_**US 01.01.01**_  
_As a rider, I want to request rides between two locations._
- Ride requests form the whole idea of what the application is intended for
- If there are no requests, what is the point of the application?
- This story is important


## Have done by November 1, 2016 -- Done

_**US 01.02.01**_  
_As a rider, I want to see current requests I have open._
- User feedback: the Rider should be able to see that the request created was successful
- Requests should be added to a ListView of Requests

## Have done by November 5, 2016 -- Done

_**US 03.02.01**_  
_As a user, I want to edit the contact information in my profile._

## Have done by November 6, 2016 -- Done

_**US 10.01.01**_  
_As a rider, I want to specify a start and end geo locations on a map for a request._  
- Android's website (specified in the link above under US 05.01.01) should provide us the details that will help us understand how to translate addresses to geo locations on a map.


_**US 01.06.01**_  
_As a rider, I want an estimate of a fair fare to offer to drivers._
- Will be mathematically calculated by distance in kilometres.
- Use Google implemented API to render distance between locations (as stated in US 05.01.01)  

## Have done by November 13, 2016 -- Done


_**UC 03.01.01**_  
_As a user, I want to be able create a an account, and login to the app_
- Create the login framework using elastic search. The user should be able to create a username email and password. The username and password should be stored via elastic search.
- When the user logs in with the username, using elastic search, the username and password should already exist, else the user will be prompted with an error message that the username and password doesn't exist.

_**UC 10.01.01**_  
_As a rider, I want to be able to specify ride request start and end locations_
- In the SpecifyStartAndEnd activity, create input boxes for start location coordinates and end coordinates.
- App converts coordinates to text
- If the location does not correspond to an actual location, the user receives an error message prompt.

_**US 04.02.01**_  
_As a driver, I want to browse and search for open requests by keyword._
- Driver prompted to enter in keyword.
- App searches through elastic search for requests with the keyword. If request contains keyword, retrieve the request info.
- Displays for the driver a list of the retrieved requests allowing the user to select them for more information.


_**US 01.04.01**_  
_As a rider, I want to cancel requests._
(don't show up on list immediately but delete off elastic search)


# Deferred for Project Part 5

## Have done by November 17, 2016 -- Done

_**US 01.04.01**_  
_As a rider, I want to cancel requests._
(delete off list immediately)

_**US 10.02.01**_  
_As a driver, I want to view start and end geo locations on a map for a request._  

_**US 05.01.01**_  
_As a driver, I want to accept a request I agree with [and accept that offered payment upon completion]._
- Consequently, requests need to be accepted by drivers


## Have done by November 24, 2016 -- Done

_**US 03.03.01**_  
_As a user, I want to, when a username is presented for a thing, retrieve and show its contact information._
- When a user creates an account, name and contact information should be entered; this same contact information will be used for retrieval/display.

_**US 01.08.01**_  
_As a rider, I want to confirm a driver's acceptance. This allows us to choose from a list of acceptances if more than 1 driver accepts simultaneously._

_**US 01.07.01**_  
_As a rider, I want to confirm the completion of a request and enable payment._

_**US 05.03.01**_  
_As a driver, I want to see if my acceptance was accepted._  

_**US 02.01.01**_  
_As a rider or driver, I want to see the status of a request that I am involved in._
- User feedback: users should be able to see what happens when they ‘do something’
- Successful apps are those with instant user feedback

_**US 01.05.01**_  
_As a rider, I want to be able to phone or email the driver who accepted a request._  
- When a user creates an account, name and contact information should be entered; this same contact information will be used to provide riders the contact information they need.
- For example, when the driver accepts the riders ride request, the rider will be able to view the driver contact information. To do this, the name, and contact information for the driver will be retrieved from elastic search and displayed to the user.

## Have done by November 28, 2016 -- Done

_**US 05.02.01**_  
_As a driver, I want to view a list of things I have accepted that are pending, each request with its description, and locations._  
- User feedback:  the Driver should be able to see that accepted requests were successful  

_**US 04.01.01**_  
_As a driver, I want to be able to search for open requests within a desired geographical radius_
- Driver enters in desired coordinates and desired radius. App converts coordinates to text.
- App searches through elastic search open requests for requests meeting the desired coordinates description and retrieves the requests. Requests are displayed to the driver in a list.
- The driver can select a request in the list for more information.


_**US 08.03.01**_  
_As a rider, I want to make requests that will be sent once I get connectivity again._  
- Functions the same with as online requests, except that the request information is not stored in elastic search but in shared preferences.

_**US 08.04.01**_  
_As a driver, I want to accept requests that will be sent once I get connectivity again._  
- Once connectivity is established, if the rider still has an open ride request in elastic search, the rider receives a message saying ride requested. The rider request is no longer marked open.

_**US 08.02.01**_  
_As a rider, I want to see requests that I have made while offline.


_**US 08.01.01**_  
_As a driver, I want to see requests that I already accepted while offline._


_**US 1.09.01**_ (added 2016-11-14)
As a rider, I should see a description of the driver's vehicle.

_**US 03.04.01**_ (added 2016-11-14)

As a driver, in my profile I can provide details about the vehicle I drive.


_**US 04.04.01**_ (added 2016-11-14)

As a driver, I should be able to see the addresses of the requests.

_**US 04.05.01**_ (added 2016-11-14)

As a driver, I should be able to search by address or nearby an address.



# Deferred to Part 6

_**US 1.10.01**_ (added 2016-11-14)

As a rider, I want to see some summary rating of the drivers who accepted my offers.


_**US 1.11.01**_ (added 2016-11-14)

As a rider, I want to rate a driver for his/her service (1-5).


_**US 04.03.01**_ (added 2016-11-14)

As a driver, I should be able filter request searches by price per KM and price.

_**US 05.04.01**_  
_As a driver, I want to be notified if my ride offer was accepted._
- Create a dialog box at the top of the display.
- When ride offer is accepted, the driver can see at the top of the screen a change in ride status in the dialog box. The driver will see a message "ride offer accepted".

_**US 01.03.01**_  
_As a rider, I want to be notified if my request is accepted._   
- Create a dialog box at the top of the screen. 
- When ride offer is accepted, the rider can see at the top of the screen a change in ride status in the dialog box. The rider will see a message "ride offer accepted".
- As in US 05.04.01
