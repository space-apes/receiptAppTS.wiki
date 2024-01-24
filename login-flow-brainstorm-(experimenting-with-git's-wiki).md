### this is a brainstorm to specify what happens when a user arrives at the landing pages and attempts to either start or join a new transaction. 

- a transaction is defined as an instance of a split receipt with a specific business name, set of items on the receipt, and users associated
- There are both registered users and guests and therefore there must be login flows for both
- there are also users with and without JWTs so there must be login flows for both
- there are transactions that either have occurred already, are currently occurring, or have been resolved and persisted
- finally there is the actual home/landing page for the web app and also a referral link flow for non-initiator users

---

#### IF JWT IS NOT PRESENT 
##### LANDING PAGE 
- login OR login as guest 
- create JWT 
- transition to receipt scan page 
##### REFERRAL PAGE

---

#### IF JWT IS PRESENT 
- JWTs are stored locally when a user is either logged in or is part of an ongoing transaction (as guest or logged in) 
- IF JWT EXISTS FOR EXISTING SOCKET.IO ROOM SHOULD FORWARD TO RECEIPT SELECT PAGE or 'expired transaction' page (hopefully this can be handled by a middleware to redirect for a number of cases) 
