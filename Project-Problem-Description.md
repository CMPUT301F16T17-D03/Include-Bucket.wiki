From: https://eclass.srv.ualberta.ca/mod/page/view.php?id=2053128 - October 6th
Warning: This is subject to change!
You are to design and implement a simple, attractive, and easy-to-use Android application to satisfy the following goals. Your design must be flexible enough to allow developers to extend or migrate it.

We want a mobile application that allows drivers to search for recent ride requests, and for riders to post requests for rides. Riders will describe the start and end of their ride and their suggested payment. Drivers will browse for nearby requests and accept ride requests that they are willing to fulfil.
In general, a user can be both a driver and a rider.
Needs in (Partial) User Story Form
User needs are expressed in the form of partial user stories:
As a <role>, I want <goal>.
These descriptions may change to correct omissions and clarify noticed issues. New requirements will be introduced for the final project part.

# _**User Stories**_

**Requests**

_US 01.01.01_
As a rider, I want to request rides between two locations.

_US 01.02.01_
As a rider, I want to see current requests I have open.

_US 01.03.01_
As a rider, I want to be notified if my request is accepted.

_US 01.04.01_
As a rider, I want to cancel requests.

_US 01.05.01_
As a rider, I want to be able to phone or email the driver who accepted a request.


_US 01.06.01_
As a rider, I want an estimate of a fair fare to offer to drivers.

_US 01.07.01_
As a rider, I want to confirm the completion of a request and enable payment.

_US 01.08.01_
As a rider, I want to confirm a driver's acceptance. This allows us to choose from a list of acceptances if more than 1 driver accepts simultaneously.

**Status**

_US 02.01.01_
As a rider or driver, I want to see the status of a request that I am involved in
User profile

_US 03.01.01_
As a user, I want a profile with a unique username and my contact information.

_US 03.02.01_
As a user, I want to edit the contact information in my profile.

_US 03.03.01_
As a user, I want to, when a username is presented for a thing, retrieve and show its contact information.

**Searching**

_US 04.01.01_
As a driver, I want to browse and search for open requests by geo-location.

_US 04.02.01_
As a driver, I want to browse and search for open requests by keyword.

**Accepting**

_US 05.01.01_
As a driver,  I want to accept a request I agree with and accept that offered payment upon completion.

_US 05.02.01_
As a driver, I want to view a list of things I have accepted that are pending, each request with its description, and locations.

_US 05.03.01_
As a driver, I want to see if my acceptance was accepted.

_US 05.04.01_
As a driver, I want to be notified if my ride offer was accepted.


**Offline behavior**

_US 08.01.01_
As an driver, I want to see requests that I already accepted while offline.

_US 08.02.01_
As a rider, I want to see requests that I have made while offline.

_US 08.03.01_
As a rider, I want to make requests that will be sent once I get connectivity again.

_US 08.04.01_
As a driver, I want to accept requests that will be sent once I get connectivity again.


**Location**

_US 10.01.01_
As a rider, I want to specify a start and end geo locations on a map for a request.

_US 10.02.01_ (added 2016-02-29)
As a driver, I want to view start and end geo locations on a map for a request.

# _**Use Cases**_

**Requests**

_UC 01.01.01_

Title: RequestRide

Actor(s): Rider

Goal: Request a ride between two locations.

Trigger: Rider chooses request option

Precondition: App open.

Postcondition: Rider has requested a ride.

Basic Flow:

Exceptions:

Qualities:

Constraints:

Includes:

Extends:

Related Artifacts:

Notes:

Open Issues:


_UC 01.02.01_

Title: SeeCurrentRequests

Actor(s): Rider

Goal: View current requests

Trigger: Rider selects view current requests option.

Precondition: Rider has at least one request

Postcondition: Rider has viewed the requests

Basic Flow:

Exceptions:

Qualities:

Constraints:

Includes:

Extends:

Related Artifacts:

Notes:

Open Issues:


US 01.03.01

Title: NotifyRequestAccepted

Actor(s): Rider

Goal: Rider is notified if request is accepted

Trigger: Request is accepted

Precondition: Rider has a request

Postcondition: Rider has been notified that request was accepted

Basic Flow:

Exceptions:

Qualities:

Constraints:

Includes:

Extends:

Related Artifacts:

Notes:

Open Issues:


US 01.04.01

Title: CancelRequest
Actor(s): Rider
Goal: Rider cancels request
Trigger: Rider selects cancel option
Precondition: Rider has a request
Postcondition: Request is cancelled
Basic Flow:
Exceptions:
Qualities:
Constraints:
Includes:
Extends:
Related Artifacts:
Notes:
Open Issues:

US 01.05.01

Title: ContactDriver
Actor(s): Rider
Goal: Rider can phone or email driver who accepted request
Trigger: Driver accepts request
Precondition: There is a request and a driver accepted it
Postcondition: Rider contacts driver
Basic Flow:
Exceptions:
Qualities:
Constraints:
Includes:
Extends:
Related Artifacts:
Notes:
Open Issues:


US 01.06.01
As a rider, I want an estimate of a fair fare to offer to drivers.
Title: 
Actor(s): 
Goal: 
Trigger: 
Precondition: 
Postcondition: 
Basic Flow:
Exceptions:
Qualities:
Constraints:
Includes:
Extends:
Related Artifacts:
Notes:
Open Issues:

US 01.07.01
As a rider, I want to confirm the completion of a request and enable payment.

US 01.08.01
As a rider, I want to confirm a driver's acceptance. This allows us to choose from a list of acceptances if more than 1 driver accepts simultaneously.

**Status**

US 02.01.01
As a rider or driver, I want to see the status of a request that I am involved in
User profile

US 03.01.01
As a user, I want a profile with a unique username and my contact information.

US 03.02.01
As a user, I want to edit the contact information in my profile.

US 03.03.01
As a user, I want to, when a username is presented for a thing, retrieve and show its contact information.

**Searching**

US 04.01.01
As a driver, I want to browse and search for open requests by geo-location.

US 04.02.01
As a driver, I want to browse and search for open requests by keyword.

**Accepting**

US 05.01.01
As a driver,  I want to accept a request I agree with and accept that offered payment upon completion.

US 05.02.01
As a driver, I want to view a list of things I have accepted that are pending, each request with its description, and locations.

US 05.03.01
As a driver, I want to see if my acceptance was accepted.

US 05.04.01
As a driver, I want to be notified if my ride offer was accepted.


**Offline behavior**

US 08.01.01
As an driver, I want to see requests that I already accepted while offline.

US 08.02.01
As a rider, I want to see requests that I have made while offline.

US 08.03.01
As a rider, I want to make requests that will be sent once I get connectivity again.

US 08.04.01
As a driver, I want to accept requests that will be sent once I get connectivity again.


**Location**

US 10.01.01
As a rider, I want to specify a start and end geo locations on a map for a request.

US 10.02.01 (added 2016-02-29)
As a driver, I want to view start and end geo locations on a map for a request.
