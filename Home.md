Welcome to the SDEtelegram-calendar-bot wiki!

**# **Layers interface documentation:****

**## * Google OAuth 2.0 adapter layer**

### **  - /login

§ Supported Method:

· Get

· Post

o Experts a json file containing the parameter

§ Parameters:

· chatid: id of the chat requiring the login

· apipsw: token protecting my api because this layer needs to be exposed on the internet.

§ Returns:

· Json file with the following parameter:

· login-completed:

o true if the user is already logged in

o false if the user needs to complete the login procedure

· Message:

o Message to display to the user

· Link:

o Link to the Google login page

o /oauth2callback

§ This Method is invoked by the Google OAuth 2.0 API when the user completes the login procedure.

§ Supported Method:

· Get

§ Parameters:

· state: id of the completed login procedure

· code: token for accessing the user Google Account.

§ Returns:

· HTML page informing the user if the login was successful.

o /getCredentials

§ Supported Method:

· Get

· Post

o Experts a json file containing the parameter

§ Parameters:

· chatid: id of the chat of the user

· apipsw: token protecting my api because this layer needs to be exposed on the internet.

§ Returns:

· Json file with the following parameter:

· ok

o true if the user is logged in

o false if the user is not logged in

· token

o the stored token for accessing the user Google Acount

· Telegram Process centric service layer

o /sucessfulLogin

§ Sends message to the chat of the user whose login procedure was successful.

§ Supported Method:

· Get

· Post

o Experts a json file containing the parameter

§ Parameters:

· chatid: id of the user chat that successfully logged in

§ Returns:

· Json file with the following parameter:

· ok

o true if procedure was successful

o false if procedure was not successful

o /reciveEvent

§ Method for displaying to the user an upcoming event:

§ Supported Method:

· Get

· Post

o Experts a json file containing the parameter

§ Parameters:

· chatid: id of the user chat

· summary: summary of the event

· location: location of the event

o if the event location is not specified this parameter is not needed.

§ Returns:

· Json file with the following parameter:

· ok

o true if procedure was successful

o false if procedure was not successful

o /getPosition

§ Method for recovering the user current position

§ Supported Method:

· Get

· Post

o Experts a json file containing the parameter

§ Parameters:

· chatid: id of the user chat chat

§ Returns:

· Json file with the following parameter:

· latitude

· longitude

o /getActiveChats

§ Supported Method:

· Get

· Post

o Experts a json file containing the parameter

§ Parameters:

· chatid: id of the user chat chat

§ Returns:

· Json file with the following parameter:

· items

o list of active users chat id

o /updateMessages

§ Supported Method:

· Get

· Post

o Experts a json file containing the parameter

§ Parameters:

· No parameter needed

§ Returns:

· Json file with the following parameter:

· ok

o true if procedure was successful

o false if procedure was not successful