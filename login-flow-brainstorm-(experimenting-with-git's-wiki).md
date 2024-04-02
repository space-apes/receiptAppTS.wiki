### this is a brainstorm to specify what happens when a user arrives at the landing pages and attempts to either start or join a new transaction. 

- a transaction is defined as an instance of a split receipt with a specific business name, set of items on the receipt, and users associated
- users associated with a transaction have a stored JWT that has a key `roomName`. 
- There are both registered users and guests and therefore there must be login flows for both
- there are also users with and without JWTs so there must be login flows for both
  - simply redirect to home page if no jwt. 
- there are transactions that either have not occurred yet (invalid room numbers), are currently occurring, or have been resolved and persisted
- finally there is the actual home/landing page for the web app and also a referral link flow for non-initiator users


### high level rough sequence
- client navigates to landing page 
- client proceeds as guest, logs in, or creates new user 
- client is given JWT with their `userId` (-1 for guest) and `roomName` 
- client transitions to receipt scan page 
- scan receipt 
- client transitions to 'receipt ok?' page to confirm or make manual adjustments 
- transaction data is initialized and stored somewhere. 
  - maybe store partial transaction in long term store
  - maybe store transaction in client state 
  - maybe store transaction ephemerally on server
- transition to receipt select items page and show link 
- confirm receipt item selections 
- submit transaction


---

#### IF JWT IS NOT PRESENT 
##### LANDING PAGE 
- login OR login as guest 
- create JWT 
- transition to receipt scan page 
##### REFERRAL PAGE

---

#### IF JWT IS PRESENT 
- verify integrity of jwt, check if room exists
- FORWARD TO RECEIPT SELECT PAGE or 'expired transaction' page (hopefully this can be handled by a middleware to redirect for a number of cases) 
