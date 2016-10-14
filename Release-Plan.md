_**Needed for Project Part 4: Due November 14, 2016**_

## Have done by October 28, 2016

The core of the application is for users to create and accept ride requests. Thereby, the first few user stories should be done first, as they constitute the simplest form of the application.

    i.e. User Account Created --> Request Made --> Request Accepted

### Create User Account

_**US 03.01.01**_
_As a user, I want a profile with a unique username and my contact information._  
- The first thing a user sees is the Login/Create Account activity
- Without a User account, the application cannot be used

_**US 01.05.01**_  
_As a rider, I want to be able to phone or email the driver who accepted a request._  
- When a user creates an account, name and contact information should be entered; this same contact information will be used to provide riders the contact information they need.

### Requests

_**US 01.01.01**_  
_As a rider, I want to request rides between two locations._
- Ride requests form the whole idea of what the application is intended for
- If there are no requests, what is the point of the application?
- This story is important

_**US 05.01.01**_  
_As a driver, I want to accept a request I agree with [and accept that offered payment upon completion]._
- Consequently, requests need to be accepted by drivers
- The part in brackets is questionable; we require an algorithm that will calculate the price per distance in kilometers, of which we may need elastic search to be able to calculate the distance between two locations.
- Those calculations can be implemented later; the main idea is that every request has the opportunity of being accepted by an available driver. Otherwise, what is the point of the app.


## Have done by October 29, 2016

_**US 02.01.01**_  
_As a rider or driver, I want to see the status of a request that I am involved in_
- User feedback: users should be able to see what happens when they ‘do something’
- Successful apps are those with instant user feedback

_**US 01.02.01**_  
_As a rider, I want to see current requests I have open._
- User feedback: the Rider should be able to see that the request was successful
- Requests should be added to a ListView of Requests

_**US 05.02.01**_  
_As a driver, I want to view a list of things I have accepted that are pending, each request with its description, and locations._  
- User feedback:  the Driver should be able to see that accepted requests were successful  


## Have done by October 30, 2016  
		
_**US 03.02.01**_  
_As a user, I want to edit the contact information in my profile._

_**US 03.03.01**_  
_As a user, I want to, when a username is presented for a thing, retrieve and show its contact information._

_**US 01.04.01**_  
_**As a rider, I want to cancel requests.**_

_**US 01.06.01**_  
_As a rider, I want an estimate of a fair fare to offer to drivers._
- Will be mathematically calculated by distance in kilometres.
- Either the above, or use Google implemented API to render distance between locations.  
https://developers.google.com/maps/documentation/android-api/utility/