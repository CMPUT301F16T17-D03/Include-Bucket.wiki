```public void testNumbers(){```
```assertEquals("fiveshouldbefive",5,5);```
```}```


```//US 01.01.01```
```//As a rider, I want to request rides between two locations.```
```public void testNewRequest{```
    ```Date date =  new Date();```
    ```Request request = newRequest("test", date, "T6G1H1");```
    ```assertNotNull(request);```
```}```

```//US 01.02.01```
```//As a rider, I want to see current requests I have open.```
```public void testGetRequests{```
    ```Uid user = Uid(1234);```
    ```ArrayList<Request> request = getRequest(user);```
    ```assertNotNull(request);```
```}```

```//US 01.03.01```
```//As a rider, I want to be notified if my request is accepted.```
```public void testAcceptRequest{```
    ```Date date =  new Date();```
    ```Uid user = Uid(1234);```
    ```Request request = newRequest("test", date, "T6G1H1", user);```
    ```request.acceptRequest(user);```
    ```assertbool(request.getAccepted());```
```}```


```//US 01.04.01```
```//As a rider, I want to cancel requests.```
```public void testCancelRequest{```
    ```Date date =  new Date();```
    ```Uid user = Uid(1234);```
    ```Request request = newRequest("test", date, "T6G1H1", user);```
    ```cancelRequest(request);```
    ```assertbool(!request.getAccepted());```
```}```

```//US 01.05.01```
```//As a rider, I want to be able to phone or email the driver who accepted a request.```
```public void testEmailDriver{```
    ```Date date =  new Date();```
    ```Uid user = Uid(1234);```
    ```Uid driver = Uid(4321);```
    ```driver.setEmail(test@gmail.com);```
    ```Request request = newRequest("test", date, "T6G1H1", user);```
    ```request.acceptRequest(driver);```
    ```assertNotNull(request.getDriver().getEmail());```
```}```

```//US 01.06.01```
```//As a rider, I want an estimate of a fair fare to offer to drivers.```
```public void testFairFare{```
```// compare to previous payments/mile? Does Uber list a rate?```
    ```Float fare = getFare(5);```
    ```assertNotNull(fare);```
```}```

```//US 01.07.01```
```//As a rider, I want to confirm the completion of a request and enable payment.```
```public void ```
    ```Date date =  new Date();```
    ```Uid user = Uid(1234);```
    ```Uid driver = Uid(4321);```
    ```driver.setEmail(test@gmail.com);```
    ```Request request = newRequest("test", date, "T6G1H1", user);```
    ```request.acceptRequest(driver);```
```US 01.08.01```
```As a rider, I want to confirm a driver's acceptance. This allows us to choose from a list of acceptances if more than 1 driver accepts simultaneously.```


```Status```

```US 02.01.01```
```As a rider or driver, I want to see the status of a request that I am involved in```

```User profile```

```US 03.01.01```
```As a user, I want a profile with a unique username and my contact information.```

```US 03.02.01```
```As a user, I want to edit the contact information in my profile.```

```US 03.03.01```
```As a user, I want to, when a username is presented for a thing, retrieve and show its contact information.```

```Searching```

```US 04.01.01```
```As a driver, I want to browse and search for open requests by geo-location.```

```US 04.02.01```
```As a driver, I want to browse and search for open requests by keyword.```

```Accepting```
```US 05.01.01```
```As a driver,  I want to accept a request I agree with and accept that offered payment upon completion.```

```US 05.02.01```
```As a driver, I want to view a list of things I have accepted that are pending, each request with its description, and locations.```

```US 05.03.01```
```As a driver, I want to see if my acceptance was accepted.```

```US 05.04.01```
```As a driver, I want to be notified if my ride offer was accepted.```



```Offline behavior```
```US 08.01.01```
```As an driver, I want to see requests that I already accepted while offline.```

```US 08.02.01```
```As a rider, I want to see requests that I have made while offline.```

```US 08.03.01```
```As a rider, I want to make requests that will be sent once I get connectivity again.```


```US 08.04.01```
```As a driver, I want to accept requests that will be sent once I get connectivity again.```



```Location```
```US 10.01.01 ```
```As a rider, I want to specify a start and end geo locations on a map for a request.```

```US 10.02.01 (added 2016-02-29)```

```As a driver, I want to view start and end geo locations on a map for a request.```

