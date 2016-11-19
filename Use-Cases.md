## _**UC 01.01.01**_
Title: RequestRide

Actor(s): Rider

Goal: Request a ride between two locations.

Trigger: Rider chooses request option

Precondition: App open, user logged, connected online

Postcondition: Rider has requested a ride.

Basic Flow:  
1. User hits 'new ride' button  
2. new ride screen opens  
3. User adds a start, end, story, price and a time  
4. user confirms  
5. request list opens  

Exceptions:  
3.0 User cancels, go to request list  
3.0 User wants a price estimate  
3.1 Go to use case 01.06.01  

Qualities: System responds in under 3 seconds.

Constraints: None

Includes: GetFairEstimate

Extends: None

Related Artifacts: US 01.01.01

Notes: None

Open Issues: None


## _**UC 01.02.01**_

Title: SeeCurrentRequests

Actor(s): Rider

Goal: View current requests

Trigger: Rider selects view current requests option.

Precondition: Rider has at least one request

Postcondition: Rider has viewed the requests

Basic Flow:  
1. System has registered the view current requests option.  
2. System displays a new view with a list of the User's current requests.  
3. User can choose to back out of screen or select specific requests for more detail.

Exceptions:  
1. User has no account in the App. a) Will display a message to log in or to create account.  
2. There are no current requests belonging to the User. a) Will display a message stating there are no current requests.  

Qualities: System responds in under 3 seconds with the list of current requests.

Constraints: Use only current User's requests.

Includes: CancelRequest, SeeStatus

Extends: RequestRide, NotifyRequestAccepted, ConfirmRequestComplete, ConfirmAcceptance, MakeRequestOffline

Related Artifacts: US 01.02.01

Notes: Only available when the user is a Rider, as Driver's have a different but related request viewer.

Open Issues: None


## _**UC 01.03.01**_

Title: NotifyRequestAccepted

Actor(s): Rider

Goal: Rider is notified if request is accepted

Trigger: Request is accepted

Precondition: Rider has a request

Postcondition: Rider has been notified that request was accepted

Basic Flow:  
1. Rider has an unaccepted Request already created.  
2. Driver views and chooses to accept the Rider's Request.  
3. System sends a notification to the Rider to explain that a request has been accepted.

Exceptions:  
1.0 Driver chooses to cancel their acceptance.  
1.1 Rider has a notification but cannot view the acceptance.  
1.2 System returns to normal use state without acceptance.

Qualities: System notifies Rider when he is online to receive the acceptance in under 3 seconds. Selecting the notification will bring the User to a view of which Request was accepted.

Constraints: Only shows notifications if the User allows the app to show them. User must be logged into their account.

Includes: ViewAccepted

Extends: ConfirmAcceptance, SeeStatus, AcceptanceAccepted

Related Artifacts: US 01.03.01

Notes: Available to Rider's, but involves online components that relate to the Driver accepting a request already made.

Open Issues: None


## _**UC 01.04.01**_

Title: CancelRequest

Actor(s): Rider

Goal: Rider cancels request

Trigger: Rider selects cancel option

Precondition: Rider has a request

Postcondition: Request is cancelled

Basic Flow:  
1. User selects to cancel request.  
2. System uses pop-up to ensure User wants to cancel request.  
3. The Request item is deleted by the System.

Exceptions:  
1 User selects to not cancel the request during the confirmation pop-up.  
    a) Returns to previous screen

Qualities: The Request is deleted from all storage on the phone. The Request is deleted within 3 seconds of user confirmation.

Constraints: User must be logged into their account, and must be deleting a Request from their own account. The Request item must have already been created prior to being cancelled.

Includes: None

Extends: None

Related Artifacts: US 01.04.01

Notes: None

Open Issues: None


## _**UC 01.05.01**_

Title: ContactDriver

Actor(s): Rider

Goal: Rider can phone or email driver who accepted request

Trigger: Driver accepts request

Precondition: There is a request and both the rider and driver have accepted it

Postcondition: Rider contacts driver

Basic Flow:  
1. Rider selects the request they want to contact the driver for.  
2. The system shows the driver's contact info.

Exceptions: None

Qualities: System responds in under 3 seconds.

Constraints: None

Includes: None

Extends: None

Related Artifacts: US 01.05.01

Notes: None

Open Issues: None


## _**UC 01.06.01**_

Title: GetFairEstimate

Actor(s): Rider

Goal: Get a fair estimate to offer driver

Trigger: Rider selects get fair estimate option

Precondition: Rider is in create request screen and selects the get estimate option

Postcondition: Rider has a fair estimate for a fare

Basic Flow:  
1. System shows user fair estimate

Exceptions:  
1.0 User doesn't like estimate  
1.1 User can edit estimate

Qualities: System outputs estimate in under 3 seconds.

Constraints: None

Includes: None

Extends: CreateRequest

Related Artifacts: US 01.06.01

Notes: None

Open Issues: None



## _**UC 01.07.01**_

Title: ConfirmRequestComplete

Actor(s): Rider

Goal: Confirm request is completed and enable payment.

Trigger: Rider selects request completed option

Precondition: Request is completed

Postcondition: Payment is enabled and request is completed

Basic Flow:  
1. Rider selects request completed option  
2. System shows payment screen and updates request status to complete.

Exceptions: None

Qualities: None

Constraints: None

Includes: None

Extends: none

Related Artifacts: US 01.07.01

Notes: None

Open Issues: None




## _**UC 01.08.01**_

Title: ConfirmAcceptance

Actor(s): Rider

Goal: Rider confirm's driver's acceptance

Trigger: Rider selects accept option on the specific driver's acceptance.

Precondition: A request exists and a driver has accepted it

Postcondition: Request is accepted and other acceptances are gone.

Basic Flow:  
1. Rider selects 'Accept'.  
2. Request is updated and other acceptances disappear, if they exist.

Exceptions:  
1. No other acceptances

Qualities: None

Constraints: None

Includes: None

Extends: None

Related Artifacts: US 01.08.01

Notes: None

Open Issues: None

## **_UC 1.09.01_** (added 2016-11-14)

Title: SeeVehicleDescription

Actor(s): Rider

Goal: Rider sees description of driver's vehicle

Trigger: Rider selects view vehicle details option on an accepted request.

Precondition: A request exists and both rider and driver have accepted it

Postcondition: Rider sees driver's vehicle details. .

Basic Flow:  

1. Rider selects view vehicle details option.  
2. Rider sees vehicle details for a driver's car.  
 

Exceptions:  
2. No car details for the driver. 

2.1 No details are displayed. 

Qualities: None

Constraints: None

Includes: None

Extends: None

Related Artifacts: US 01.09.01

Notes: None

Open Issues: None


## **_US 1.10.01_** (added 2016-11-14)

Title: SeeDriverRatings

Actor(s): Rider

Goal: Rider sees rating summary for  driver

Trigger: Rider selects view ratings option on the specific driver's acceptance.

Precondition: A request exists and a driver has accepted it

Postcondition: Rider sees rating summary for a driver

Basic Flow:  

1. Rider selects view ratings option on a driver   
2. Rider sees rating summary for a driver that accepted the request  

Exceptions:  
2. No ratings

2.1 No ratings are displayed

Qualities: None

Constraints: None

Includes: None

Extends: None

Related Artifacts: US 01.010.01

Notes: None

Open Issues: None


## **_US 1.11.01_** (added 2016-11-14)

Title: RateDriver

Actor(s): Rider

Goal: Rider rates driver for their service

Trigger: Rider selects rate option on driver after request is completed

Precondition: The rider's request has been fulfilled. 

Postcondition: Rider has rated their experience with the driver

Basic Flow:  
1. Rider selects 'Rate' option

2. Rider can select select rating on a scale of 1 - 5

3. Rider selects save rating

Exceptions:  
1. Request not completed 

1.1 No rate option available. 

Qualities: None

Constraints: None

Includes: None

Extends: None

Related Artifacts: US 01.11.01

Notes: None

Open Issues: None



### Status

## _**UC 02.01.01**_

Title: SeeStatus

Actor(s): Rider, Driver

Goal: See status of request

Trigger: Rider or driver selects see status option

Precondition: A request exists that the actor is involved in

Postcondition: The actor sees the request

Basic Flow:  
1. User selects request  
2. Request status is displayed

Exceptions: None

Qualities: None

Constraints:None

Includes: None

Extends: None

Related Artifacts: US 02.01.01

Notes: None

Open Issues: None


### User profile

## _**UC 03.01.01**_

Title: MakeProfile

Actor(s): User

Goal: Make a profile with a unique username and contact info

Trigger: User selects make profile option

Precondition: User opens app, User does not have an account, An account is not logged on Postcondition: User has a profile with a unique username and contact info

Basic Flow:  
    1. User specifies the make an account option  
    2. Information input screen- username, email, phone number, password, confirm password  
    3. User enters information correctly, and has a unique username.  
    4. Information is added to database  
    5. System sends confirmation email (or not, depends how classy we want to be)

Exceptions:  
1. Username already exists. 
    a) Prompt user to enter a different username. Provide hint for username suggestions.

Qualities: Responds in under 3 second.

Constraints:  Input data must be of correct form/length such as under 20 characters and only legal digits being letters, numbers or characters. 

Includes: None

Extends: None

Related Artifacts: US 03.01.01

Notes: None

Open Issues: None



## _**UC 03.02.01**_

Title: EditContactInfo

Actor(s): User

Goal: Edit the contact info in profile

Trigger: User selects edit option

Precondition: User has a profile

Postcondition: User has edited contact info

Basic Flow:  
1. User selects Edit Contact Info  
2. System shows list of current info  
3. User selects which information to change  
4. System shows a text box  
5. User inputs new information and clicks accept  
6. System updates the new user information

Exceptions: 
5.0 New information is not valid format (text instead of number etc)  
5.1 System outputs an error message and goes back to text box  
5.2 User can enter new, valid data or cancel the edit request

Qualities: System updates or sends exception message within 3 seconds. System updates with correct information and deletes the old information from database.

Constraints: Input data must be of correct form/length. Ex. Phone number cannot be letters and has to be 7 digits.

Includes: ShowContactInfo

Extends: MakeProfile

Related Artifacts: US 03.02.01

Notes: Is essentially a modified MakeProfile page

Open Issues: None



## _**UC 03.03.01**_

Title: ShowContactInfo

Actor(s): User

Goal: View another user's contact info

Trigger: User selects view info option

Precondition: User is presented with username

Postcondition: User sees contact info associated with the username

Basic Flow:  
1. System shows another User's profile (driver that accepted his request)  
2. User selects to view more information  
3. System displays contact info from other User's profile (visible information)

Exceptions:  
2.0 User's profile is deleted before being viewed  
2.1 System displays message that the User no longer exists

Qualities: Displays most recent contact information (when request is sent). System loads information in under 3 seconds.

Constraints: User's must have had some form of interaction, via requests

Includes: None

Extends: ContactDriver MakeProfile

Related Artifacts: US 03.03.01

Notes: Not all profile information may be shown, but relevant information to the request/accept system would be

Open Issues: None

## **_US 03.04.01_** (added 2016-11-14)
As a driver, in my profile I can provide details about the vehicle I drive.

Title: ProvideCarInfo

Actor(s): User

Goal: Enter information about their vehicle. 

Trigger: User selects add vehicle info option

Precondition: User has a profile and is on view profile screen

Postcondition: User profile has information about their car.

Basic Flow:  
1. User selects edit profile option  
2. System shows edit profile screen
3. User enters information about their car in the car information field and selects save option
4. System saves car information for the user. 

Exceptions:  
None. 

Qualities: System loads information in under 3 seconds.

Constraints: User must have a profile

Includes: None

Extends: EditProfile

Related Artifacts: US 03.04.01

###Searching



## _**UC 04.01.01**_

Title: BrowseAndSearchOpenRequests

Actor(s):Driver

Goal: Browse and search open requests by geo-location.

Trigger: Driver selects browse and search by geo-location option.

Precondition: Driver knows geo-location.

Postcondition: Driver sees open requests by geo-location.

Basic Flow:

1. Driver sees activity with the option to view open requests by geo-location.

2. Driver chooses ‘Map’ option.

3. Driver selects geo-location to view open request.

4. Driver sees list of open requests of specified geo-location.


Exceptions: There are no open requests at the specified geo-location.

Qualities: System obtains open requests and affiliating information in under 3 seconds.

Constraints: Selected geo-location must be feasible (i.e. driver should not select a location in the middle of the Mediterranean Sea).

Includes: SeeStatus

Extends: ViewOpenRequests

Related Artifacts: US 04.01.01

Notes: None

Open Issues: None


## _**UC 04.02.01**_

Title: BrowseAndSearchByKeyword

Actor(s): Driver

Goal: Browse and search open requests by keyword.

Trigger: Driver selects browse and search by keyword option.

Precondition: Driver knows keyword.

Postcondition: Driver sees open requests by keyword.

Basic Flow:

1. Driver sees activity with the option to view open requests by keyword.

2. Driver chooses ‘Keyword’ option.

3. Driver types in keyword in search text box.

4. Driver sees list of open requests related to keyword.

Exceptions:

i. Driver spells keyword incorrectly.

ii. There are no open requests under the specified keyword.

Qualities: System obtains open requests and affiliating information in under 3 seconds.

Constraints: Driver must spell the keyword (i.e. location, name of user of requested ride, etc.) correctly.

Includes: SeeStatus

Extends: ViewOpenRequests

Related Artifacts: US 04.02.01

Notes: None

Open Issues: None


## **_UC 04.03.01_** (added 2016-11-14)
Title: FilterRequestByPrice

Actor(s): Driver

Goal: Filter requests by price. 

Trigger: Driver selects browse and filter by price option

Precondition: Driver knows target price.

Postcondition: Driver sees requests filtered by price.

Basic Flow:

1. Driver sees activity with the option to filter open requests by price.

2. Driver chooses ‘Filter by Price’ option.

3. Driver selects their desired price range.

4. Driver sees list of open requests filtered by price.

Exceptions:

i. Driver selects a range with no requests.

ii. There are no open requests under the specified price range.

Qualities: System obtains open requests and affiliating information in under 3 seconds.

Constraints: Driver must select a valid price range.

Includes: SeeStatus

Extends: ViewOpenRequests

Related Artifacts: US 04.03.01

Notes: None

Open Issues: None


## **_UC 04.03.02_** (added 2016-11-14)

Title: FilterRequestByPricePerKM

Actor(s): Driver

Goal: Filter requests by price per KM. 

Trigger: Driver selects browse and filter by price per KM option

Precondition: Driver knows target price per KM.

Postcondition: Driver sees requests filtered by price per KM.

Basic Flow:

1. Driver sees activity with the option to filter open requests by price per KM.

2. Driver chooses ‘Filter by Price Per KM’ option.

3. Driver selects their desired price per KM range.

4. Driver sees list of open requests filtered by price per KM.

Exceptions:

i. Driver selects a range with no requests.

ii. There are no open requests under the specified price per KM range.

Qualities: System obtains open requests and affiliating information in under 3 seconds.

Constraints: Driver must select a valid price range.

Includes: SeeStatus

Extends: ViewOpenRequests

Related Artifacts: US 04.03.01

Notes: None

Open Issues: None

## **_UC 04.04.01_** (added 2016-11-14)

Title: SeeAddressOfRequest

Actor(s): Driver

Goal: See the addresses of the requests.

Trigger: Driver selects a request. 

Precondition: A request exists

Postcondition: Driver sees address of selects request.

Basic Flow:

1. Driver sees activity with the requests.

2. Driver selects a request.

3. Driver sees the address of the request. 


Exceptions:

None. 

Qualities: System obtains open requests and affiliating information in under 3 seconds.

Constraints: None

Includes: SeeStatus

Extends: ViewOpenRequests

Related Artifacts: US 04.04.01

Notes: None

Open Issues: None

## **_UC 04.05.01_** (added 2016-11-14)
As a driver, I should be able to search by address or nearby an address.

Title: SearchAddressOfRequest

Actor(s): Driver

Goal: Browse and search open requests by address.

Trigger: Driver selects browse and search by address option.

Precondition: Driver knows address.

Postcondition: Driver sees open requests by address.

Basic Flow:

1. Driver sees activity with the option to view open requests by address.

2. Driver chooses ‘Address’ option.

3. Driver types in address in search text box.

4. Driver sees list of open requests related to address.

Exceptions:

i. Driver spells address incorrectly.

ii. There are no open requests under the specified address.

Qualities: System obtains open requests and affiliating information in under 3 seconds.

Constraints: Driver must spell the keyword (i.e. location, name of user of requested ride, etc.) correctly.

Includes: SeeStatus

Extends: ViewOpenRequests

Related Artifacts: US 04.05.01

Notes: None

Open Issues: None


### Accepting

## _**UC 05.01.01**_

Title: AcceptRequest

Actor(s): Driver

Goal: Driver accepts request

Trigger: Driver selects accept request option

Precondition: Driver agrees with request

Postcondition: Driver accepts request.

Basic Flow:  
1. System displays list of potential Rider Requests.  
2. Driver selects potential Request to complete.  
3. System displays information about the Request for the Driver.  
4. Driver accepts the Request and inserts a requested price.  
5. System sends a notification to the Rider that their Request has been Accepted.

Exceptions:  
3.0 Driver declines Request  
3.1 System removes that Request from the Driver's list and sends the User back to list of potential Requests.

Qualities: The specific Request information is delivered in under 3 seconds. All declined requests do not show up for the specific Driver account.

Constraints: Only a Driver can Accept requests from Riders.

Includes: NotifyRequestAccepted, ViewOpenRequests

Extends: RequestRide, SeeStatus

Related Artifacts: US 05.01.01

Notes: This was split into AcceptRequest and AcceptPayment instead of both at the same time.

Open Issues: None



## _**UC 05.01.02**_ THIS COULD PROBABLY BE TWO

Title: AcceptPayment

Actor(s): Driver

Goal: Driver receives payment on completion

Trigger: Driver selects accept payment option

Precondition: Driver has completed the Request, Rider has sent payment. Postcondition: Driver receives payment on completion of a Request.

Basic Flow:  
1. Driver has completed request, Rider has Confirmed the request is complete.  
2. System displays the payment amount for the Driver.  
3. Driver accepts the payment.  
4. System adds the amount to the Driver's account, and subtracts it from the Rider's account.

Exceptions:  
1.0 Rider never confirms the completion  
1.1 The Driver can resolve this by filing a complaint  

2.0 The payment amount is different than what was agreed upon  
2.1 The Driver can resolve this by filing a complaint  

4.0 Rider does not have enough funds to cover the payment  
4.1 System automatically bills via attached credit card

Qualities: Accepting the payment will add available funds inside the app within 3 seconds when on line, both the Rider and the Driver need to be available for their funds to change (Rider first).

Constraints: Only a Driver can accept payment, the request payment is accepted for must be marked as complete.

Includes: ConfirmRequestComplete, SeeStatus

Extends: None

Related Artifacts: US 05.01.01

Notes: This was split into AcceptRequest and AcceptPayment instead of both at the same time.

Open Issues: None



## _**UC 05.02.01**_

Title: ViewAccepted

Actor(s): Driver

Goal: Driver views request that are accepted

Trigger: Driver selects view accepted requests option

Precondition: Driver has accepted at least one request

Postcondition: Driver sees requests that are pending

Basic Flow:  
1. Driver selects view acceptances option  
2. System shows pending requests

Exceptions:  
2.0 no requests  
2.1 system shows no requests

Qualities: Shows views in under 3 seconds.

Constraints: Must be a pre-existing request for the user.

Includes: Delete request option. See Status.

Extends: Accept request.

Related Artifacts: US 05.02.01

Notes: None

Open Issues: None



## _**UC 05.03.01**_

Title: AcceptanceAccepted

Actor(s): Driver

Goal: Driver sees if accepted request was accepted by rider

Trigger: Driver selects view status of acceptance option

Precondition: Driver has accepted a request

Postcondition: Driver sees status of acceptance

Basic Flow:  
1. Driver selects view status option  
2. System shows pending requests  
3. Driver selects the request they want to see  
4. System shows status of selected request

Exceptions:  
Request gets canceled by rider.  
    a) notify driver that rider canceled and update the driver request list.

Qualities:  
Status displays in under 3 seconds.  
The rider request pending list is updated with the status of the driver acceptance for the ride request.

Constraints: rider did not cancel ride request prior to driver acceptance, else driver is notified with a message.

Includes: cancel ride request. View accepted request.

Extends: accept Request

Related Artifacts: US 05.03.01

Notes: None

Open Issues: None



## _**UC 05.04.01**_

Title: NotifyAcceptance

Actor(s): Driver

Goal: Driver is notified if ride offer is accepted.

Trigger: Rider accepts offer.

Precondition: Driver has offered a ride.

Postcondition: Driver is notified that rider has accepted offer.

Basic Flow:  
1. System saves data that the rider has accepted a particular request.  
2. Activity shows feedback that the rider has accepted the request (i.e. List item changes colour, or affiliated information displays ‘Request accepted’).

Exceptions:
i. Another driver accepted the request before they got a chance to accept it.

Qualities: Notifications of accepted requests are rendered to the driver within 3 seconds.

Constraints: None

Includes: None

Extends: None

Related Artifacts: US 05.04.01

Notes: None

Open Issues: None



### Offline behavior

## _**UC 08.01.01**_

Title: SeeAcceptedRequestsOffline

Actor(s): Driver

Goal: Driver sees accepted requests while offline

Trigger: Driver is offline and sees accepted requests

Precondition: Driver has accepted at least one request and is offline

Postcondition: Driver sees accepted requests while offine

Basic Flow:  
1. System stores requests the Driver has accepted  
2. Accepted requests are displayed in "Driver" menu.

Exceptions: None

Qualities: System responds in under 3 seconds with the list of current accepted requests.

Constraints: User is offline.

Includes: ViewAcceptedRequests

Extends: accept Request, make request.

Related Artifacts: US 08.01.01

Notes: None

Open Issues:



## _**UC 08.02.01**_

Title: SeeRequestsOffline

Actor(s): Rider

Goal: Rider sees requests while offline

Trigger: Rider is offline and selects view requests

Precondition: Rider has made a request

Postcondition: Rider sees requests while offline

Basic Flow:  
1. System stores requests the Rider has made.  
2. Requests are displayed in "Rider" menu.

Exceptions: None

Qualities: None

Constraints: Rider is offline.

Includes: MakeRequest.

Extends: ViewRequests.

Related Artifacts: US 08.02.01

Notes: None.

Open Issues:



## _**UC 08.03.01**_

Title: MakeRequestOffline

Actor(s): Rider

Goal: Rider makes request that will be sent once online

Trigger: Rider is offline and makes a request

Precondition: Rider wants to make a request

Postcondition: Rider's request will be sent once they are online

Basic Flow:  
1. System stores request  
2. Request is made when device comes online.

Exceptions:  
1. Device never connects, user lives out days with no internet. 
    a) die of boredom

Qualities: None

Constraints: Rider is offline.

Includes: EstimateFare. ViewRequests.

Extends: MakeRequest.

Related Artifacts: US 08.03.01

Notes: None.

Open Issues:



## _**UC 08.04.01**_

Title: AcceptRequestOffline

Actor(s):Driver

Goal: Driver sends acceptance of request once online

Trigger: Driver is offline and selects send acceptance option

Precondition: Driver wants to accept request, system has stored requests, device is offline

Postcondition: Driver's request is sent once online

Basic Flow:  
1. Driver browses requests  
2. Driver selects request to accept  
3. System stores acceptance  
4. Sends acceptance once online

Exceptions:  
1. Request canceled/completed before coming online again  
    a) Driver is notified

Qualities: Accepted request is stored in 3 seconds.

Constraints: Driver is offline.

Includes: SeeRequestsOffline. 

Extends: AcceptRequest.

Related Artifacts: US 08.04.01

Notes: None.

Open Issues:



### Location

## _**UC 10.01.01**_  
_As a rider, I want to specify a start and end geo locations on a map for a request._

Title: SpecifyStartAndEnd

Actor(s): Rider

Goal: Specify start and end location of request

Trigger: Rider selects specify start and end locations option

Precondition: Rider knows start and end geo-locations, rider is on the New Request Activity.

Postcondition: Rider specifies start and end geo-locations

Basic Flow:  
1.0 rider selects the start location using the text input.  
1.1 System converts entered text to a location, and places a marker.  
2.0 rider selects the end location using the second text input
2.1 System converts entered text to a location, and places a marker.

Alternate Flow:  
1.a rider sets location by tapping the map.  
2.a rider sets location by tapping the map.

Exceptions:  
1.0 Location text entered by user does not correspond to location on map.  
    a) Prompts with an error message and asks rider to re-enter the location. 

Qualities: Notifies user within 3 seconds with acceptance or error message.

Constraints: location text entered by the user exists on the map.

Includes: ViewMap. 

Extends: MakeRequest.

Related Artifacts: US 10.01.01

Notes: None

Open Issues: None



## _**UC 10.02.01**_

Title: ViewStartAndEnd

Actor(s): Driver

Goal: Driver views start and end locations for a request

Trigger: Driver selects view locations option on request

Precondition: Driver sees a request

Postcondition: Driver sees start and end locations for a request

Basic Flow:  
1. Driver selects view locations option on a request  
2. System shows start and end locations of that request

Exceptions:  
2.0 Start or End locations are not within map boundaries  
2.1 System displays message stating that the locations are not within the map limits

Qualities: Display is loaded within 3 seconds of request. The map should be zoomed to view both the start and end points, unless the zoom is maximized or minimized already.

Constraints: Request must have specified start and end locations. Only a Driver can view the requests.

Includes: None

Extends: SpecifyStartAndEnd

Related Artifacts: US 10.02.01

Notes: The full address will be available to the Driver as well.

Open Issues: None