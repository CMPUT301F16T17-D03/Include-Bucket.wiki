## Meeting 6: November 24, 2016
everyone present :+1: 

complete - Lane
driving see pending- Lane
accept own request 
contact - Duncan
notifications - Duncan
offline
browse by location (distance)
filter by price/km and price
ratings/car info
screens (look better) darkula?
update UML

## Meeting 5: November 17, 2016
everyone present :+1: 

demo in front of everyone :(
new requirements -make use cases 
contact- opens new app (doesn't actually make phone call)

Tasks:
-addresses: D'arcy
-offline: Michelle
-accept request: Lane
-moar tests: Duncan
-release plan/uml/docs/stuff: Joshua
-video: Maggie

## Meeting 4: November 3, 2016  

At meeting: Lane Scobie, Duncan Prance, Joshua Yeung, D’Arcy Hamilt, Maggie Orlick, Michelle Tagarino  

Documentation:
- Classes rewrite comments so it is all in Java docs
- Classes that do not have more than two lines do not require comments
- Consistency among code for code quality  

(Reuse Statements in Marking Rubric) Refers to code references, licenses, etc.  

Offline stuff: Saving/loading files using GSON  

Tasks:  
D’Arcy: Maps  
Maggie: Documentation  
Duncan: Tests (robotium)  
Lane: xml files  
Michelle: Login/Register, Elasticsearch—>requests  
Joshua: Elasticsearch  

## Meeting 4: October 27, 2016:

Attendance: Lane, Maggie, D’Arcy, Duncan, Joshua, Michelle

- Have views connected to model-end controller

UML Diagram (feedback):
- UserAccount and UberRequest classes should be broken down into smaller classes
    - Need another class for Elastic Search

Release Plan (by October 30, 2016):
- US 05.01.01 (accepting) requires elastic search, but test cases on this would be helpful
    Git tips:
    - pull from the master branch before you start working on something (to pull someone else’s work)

Project Tasks:
- Michelle: Login/Create Account Activity/Elastic Search
- Joshua: Elastic Search
- Duncan: Test Cases (Robotium)
- D'Arcy/Maggie: Documentation (comments in headers of each class, update release plan, etc.)
- Lane: xml files (UI Design)


## Meeting 3: October 20, 2016

At today’s meeting:  

Maggie  
D’Arcy  
Lane  
Joshua  
Michelle

Passwords:  
Not required  
Cryptography is unnecessary for this sketchy app

Learn how to use the command line when editing files on Github.  
rebase (to help with learning how Git works)

Mockup UI from Part 2:  
- Add comments to the diagram describing what each ‘red line’ means

Testing:  
Test driven development:  
- write tests that aren’t going to pass with things that haven’t been implemented.  
- e.g. tests with Notifications of Requests:  
- test what triggers the notification  
- e.g. elastic search:  
- query method is empty  
- write test whether it is empty or not.  
- essentially try to write tests on things that have not been implemented yet.  
- you must test for functionality —> what does your app need to complete.  

UML Class Diagrams:  
    - Activity in relation to Other classes  

MVC  
    - Model classes should have the views  
    - Actions in the activity will call the controller class  
    - Controller will get those actions, then send that to the model  
    - Controller classes needed:  
        - Connect to elastic search, calculate distance, prices for each request, etc.  
  
        - Singleton Pattern:  
            Static Classes  
            - Global data  
            - One big static model class with everything in it, OR have each class being a static class on its own.  
            - Important because each activity is being destroyed by android all the time.  
            - Want static class being consistent the entire time  
  
            - As far as buttons, include only the ones that are important.