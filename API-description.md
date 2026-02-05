# Important information for Deadline 1


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 1** *(see course information at [Lovelace](http://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
This chapter must provide a good overview of the Web API that your group is going to develop during the course, and some insight into the (imaginary) microservice architecture it will be a part of. You should not focus in implementation aspects such as database structure,  interfaces or the request/responses formats. We recommend that you look into existing APIs (see Related work below) before writing the description for your own API.

<h3>Chapter GOALS:</h3>
<ol>
<li>Understand what is an API</li>
<li>Describe the project topic API</li>
<li>Describe how the API would be used as part of a larger architecture</li>
</ol>
</bloquote>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing this Chapter. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# RESTful API description
## Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>

Describe the API you are going to implement. Also describe the larger imaginary architecture that would exist around that API - while you do not need to implement these other components, they will be helpful in imagining context for your API. Your API will be a component that stores, and offers an interface to, some important data in the larger ecosystem. Think about a larger system, and then take out one key piece to examine - this will be your API.

Describe the API briefly and comment what is the main functionality that it exposes. Focus in the API not in any specific application that is using this API. Take into account that in the end, a Web API is an encapsulated functionality as well as the interface to access that functionality. Remember that your API is just one part of a larger machine. It does not need to do everything. There will be other components in the system to do those things. This course focuses on creating a small API in detail - thinking too big from the start will drown you in work later. 

A really short version of an overview for the RESTful Web API could be: 

<em>“The discussion forum Web API offers different functionalities to structure non-real-time conversations among the people of a group about topics they are interested in certain topic. Messages are grouped in Threads, that at the same time are grouped in Topics. The messages are accessible to anyone, but posts can only be created by providing credentials of a registered user [...] This API could exist as part of an online learning environment system where it is responsible for offering discussion forum features that can be included in other components of the learning environment. For example, a programming task (managed by a different component) can include its own discussion board managed by the discussion forum API[...]“</em>

</bloquote>

</details>

---

Gaming is an expensive hobby. While many people play non-physical games, physical games are commonly used especially on game consoles. Game trade API seeks to offer cheaper way for users to experience as many games as possible. Users simply buys the first game they want to play, and then continue trading games on the Game trade platform without having to first sell and then buy a new game. 

On this platform users can trade games for other games. The users can list their games that they want to trade. They post name, a description and an image of the game to the trading hub. On trading hub, other users can observe games in the game pool, and suggest a game, that they have uploaded, in return for the trade. If two users agree with the trade, the two games are delisted from the service.

---


## Main concepts and relations
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
<strong>Identify and define</strong> the <strong>main concepts</strong> and describe the <strong>relations</strong> among them textually. Roughly, a concept is a real-world entity that is expected to be of interest to users or other services. This section will be a guideline for choosing your resources to implement in Deadline 3. Students should remember that some of the concepts might not be a resource by themselves, but just a part of it (resource property). In this section, students should not describe the RESTful resources, but identify which are the main ideas of the API. Do not forget to include the relations among the concepts.

A description of the main concepts for the Forum API could be: 

<em>"The API permits users send messages. The forum contains a list of categories and a list of users. Each category specifies a name, a description and a thread. A thread is [...]The forum may contain 0 or more categories… Each category may have 0 or more threads… Users can write and read messages to a forum thread. A user has a profile, basic information, activity information (stores, for instance, all the messages sent by a user, the messages marked as favorites). [...]The user history contains information of the last 30 messages sent by the user.[…]"</em>

Include a diagram which shows the relations among concepts.

This section is important because it outlines the concepts that you will later implement. In particular, the diagram defined here will follow you throughout the project report and you will be adding more details to it. 


</bloquote>

</details>

---

The API handles users listing their games to the service by storing the data into a database and the images to file system on the server. From database the API fetches the information and sends the information for the users to observe on their client. To distinguish the users from each other, the users need to sign up and login to the service. When the login credentials are sent from the client, the API handles the login by verifying user information stored on the database. When users agree on the trade, both users uploaded games are removed from the database.  
 
Key actors: 
- Users (Have client to send data to the API) 
- API Handles messages from users, compares and fetches data from database and file system, responds according to the requests) 
- Database (Stores user information (credentials, posted games)) 
- File system (Stores image files to the server which are presented to the users based on database IDs to find corresponding images)
- Second service (Fetches the trade logs and return the list of successful trades)

<img width="526" height="588" alt="diagram" src="https://github.com/user-attachments/assets/a0194612-f8b9-4956-a8ac-224daf98069d" />

---

## API consumers
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe at least one client and one service that could use your Web API. You must explain here what is the functionality provided by the client/service, and how it uses the Web API to implement this functionality. 
</bloquote>

</details>

---
*API uses*
- Client sends data to the API (human to machine service via user interface (the game trade hub)) 
- API stores the data to the database (machine to machine service) 
- API fetches data from the database (machine to machine)
- API now sends the data back to clients requesting the stored data (human to machine service)
- API removes data from database (M2M)

*Second service* 
- The second service (M2M) sends a request to API to fetch trade logs.
- API retrieves the data and sends a list of successful trades (Categorized physical or digital, both can be queried as well). 
- The service counts and updates public statistics.


## Related work
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Find at least one API that resembles the functionality provided by yours. Provide a link to the API documentation. Explain in detail the functionality provided by the API. Classify the API according to its type (RPC, CRUD REST, pure REST, hypermedia driven ...) justifying your selection with examples from the API. 

Finally, provide at least one example client that uses this API explaining a bit what it is doing and how it is using the API.

The purpose of this task is to get more familiar with what an API is. This will be helpful in describing your own API. Therefore, it is recommended to do this section after you have decided the topic of your project but before writing your API description.
</bloquote>

</details>

---

Steam Web API (specifically IEconService and IInventoryService). It classifies as a web API that exposes data via HTTP GET and POST request and typically returns the data in JSON format. It follows an RPC Style. It offers clients the ability to retrieve user's inventories, check the status of items and manage trade offers. The API acts as a secure middleman that verifies ownership and safely transfers items between users at the same time. Trade happens only if ETradeOfferState shows that both parties have agreed on the trade.

This classification is justified by its URL structure, which follows the pattern of `/<interface>/<method>/v<version>/`. For example, to cancel a trade, you do not send a DELETE request, instead you send a POST request to IEconService/CancelTradeOffer/v1.

Example client: Third-party web application where users can view and manage their active trades.
How the client uses the API:
* Retrieving trades (GET): When the user logs into their application to check their pending trades, the client needs to fetch the current data.
  * The client sends a GET request to  IEconService/GetTradeOffers/v1. It includes the user’s API key and the parameter get_received_offers=1. The API then returns a JSON object containing a list of trade_offer objects, which the client parses to display the list.
* Cancelling a trade (POST): If the user wants to cancel a trade they previously sent.
  * The client sends a POST request to IEconService/CancelTradeOffer/v1, including the specific tradeofferid. The API receives the call and validates that the API key matches the trade owner. If valid, it updates the trade’s state to “Canceled” in the database.

Documentation:
* https://partner.steamgames.com/doc/webapi_overview
* https://developer.valvesoftware.com/wiki/Steam_Web_API/IEconService
* https://partner.steamgames.com/doc/webapi/iinventoryservice


---

# Use of AI

---

:pencil: If you have use AI during this deliverable, explain what tool/s you have used and how. 

We did not use AI in this deliverable.

---


# Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Initial description document|Minttu Ukkola|2h| 
|Diagram|Minttu Ukkola|1h| 
|Communicating with the team|Minttu Ukkola|1h| 
|Description document|Dain Han|1.5h|
|Communicating with the team|Dain Han|1h|
|Description document|Luan Trieu|2h|
|Communicating with the team|Luan Trieu|1.5h|
|Initializing repo and wiki|Roni Karppinen|1h|
|Reviewing and writing document|Roni Karppinen|0.5h|
|Communicating with the team|Roni Karppinen|0.5h|
|||| 