# Welcome to the Homework01-Group5 wiki!
## Group-5 Nitin Sunand Ushaswini

This repository contains the code for web and mobile applications for Homework-01 of ITCS-6010.

### API Design:

### Login
**Route : oauth2/token**

When user tries to login, if it's a successful attempt, sends a token with key "access-token" in response.

### Register

**Route: api/Account/Register**

When first time user tries to register, user should provide unique username, firstname, lastname, password and confirm password as inputs.
API creates an ApplicationUser(which is customized version of identity user) and which is then saved to Database - Entity framework is used here

### Regions:
**Route: api/Regions**
Gives the list of pre-defined regions(in this app).
* Region Id   Name
* 1           Woodward 333F
* 2           Woodward 332
* 3           Books Stand

### Users:
**Route: api/Users**

Gives the list of users signed-up 

### Messages:
**Route: api/Messages?receiverId={id}**

Gives the list of messages for a user

**Route: api/Messages**

To send message, user must send a data model with SenderId, ReceiverId, RegionId,MessageTime,MessageBody. IsRead and IsUnlock will be false by default.

**Route: api/Messages/EditLockStatus?messageId={id}**

To edit lock status of message, send in the id the message and this api will change the lock status to true

**Route: api/Messages/EditReadStatus?messageId={id}**

To edit the read status of message, send in the id of the message and this api will change the read status to true

**Route: api/Messages/{id}**

To delete the message send in the id of the message

### Logout

**Route: api/Account/Logout**

When user tries to logout, api uses Signout of Authorization.

**Test Data**

**Users**

*** Username FirstName LastName Password**

* agibson  Austin     Gibson  test1
* ssharp   Sally      Sharp   test2
* preese   Phill      Reese   test3
* tclark   Tracy      Clark   test4
* rinc     Rebbeca    Ince    test5

**Roles**

* Nitin   Android App Development
* Sunand  Deploying API to AWS
* Ushaswini  API and Xamarin app Development

### Tasks
**Completed**

* Signup
* Login
* Chat-room - Composing message, Replying to message, Deleting message
* API Development

**Not completed**

* Unlocking message

Screenshots of database schema:
![Meesages](https://drive.google.com/open?id=0B8mMehTRcu7sYkVRandQVjY0UjA)





