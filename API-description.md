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

Main concepts 

User

A person registered to Game Trade platform that is willing to trade one of their existing games for another user’s game. User has a profile which contains basic information about the user and collection of owned games. A user can list their games, accept or decline trade offers, and delist their listed games.

Game

Game is physical or digitally distributed video game owned by a user. The game has a name, description, picture and information if it is physical or digital. A game be listed to and delisted from the platform as a trade listing.

Trade hub

Trade hub represents all games currently available. It contains all active trade listings and allows users to browse listed games.

Trade listing

Trade listing represents a listed game and the related owner. One listing contains information about the game and its user. Trade listing can be removed by the user.

Trade request

Trade request contains information about two games to be traded between two different users. Trade request is resolved when one of the users decline or if both users accept the trade proposal.

Relations
-	User can own zero or multiple games.
-	User can create zero or more trade listings.
-	Game can be in zero or one trade listing.
-	Trade hub contains zero or multiple trade Listings.
-	User can make zero or multiple trade requests.
-	Trade request links to exactly two trade listings and two users.


<img width="779" height="764" alt="ConceptDiagram drawio" src="https://github.com/user-attachments/assets/a9da8f61-e43f-48cf-8b21-bbd104eff138" />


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
API consumers

Client: Web application for game trading

A web-based application for users to interact with Game Trade platform. From this application the users can register and manage their game trades. 
Some client use cases:

User can:
- Browse games available on Trade hub.
- Upload their games as trade listings by providing name, description and image.
- Send trade requests by selecting their own game in exchange for another user’s game
- Accept or decline active trade requests

Client uses API to perform these operations:
- When browsing the Trade hub, client requests list of all trade listings from the API
- When a user lists a game, the client sends the game information to the API. The API   then stores the data on the database. 
- When user sends a trade request targeting the other users trade listing, the API forms a trade request connecting two trade listings.
- When trade request is accepted, client sends decision to the API, which updates the state of the related trade request removing the involved trade listing and trade request if trade is successful.

Second service: Trade statistics

Machine-to-machine service used to track successful trades. This service keeps count of successful trades happened on the Game Trade platform. The statistics can be viewed via different endpoint.

Some use cases:
Service can:
- Retrieve information about completed trades from the API.
Service uses API to perform operation:
- Service requests the successful trade information from the API in certain time intervals. API delivers the requested data for the trade statistics service.  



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