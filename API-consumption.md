# Important information for Deadline 5


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 5** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section your group must design, implement and test a client application that uses the RESTful API implemented by you. If you utilize HTML and JavaScript, it is mandatory that the HTML is contained in static files. It means that your server cannot generate HTML dynamically (using PHP,  JSP or any other block script language).  All modifications made to the webpage must be done in the client side using javascript. Of course,  you can use anchors (<a>) to load a new URL. Please, consider  the <a href="http://en.wikipedia.org/wiki/Same_origin_policy">Same Origin Policy"</a>  because it might cause problems to your client implementation. It is recommend to host the files in a local HTTP server and not directly in your file system. We will give you more instructions in Exercise 4. 

In addition, must create an auxiliary service that interacts with your API (and possibly the client). More information in Exercise 4.

</strong>
<h3>CHAPTER GOALS</h3>
<ul>
<li>Learn how to use APIs</li>
<li>Implement a client that uses the project API</li>
<li>Implement an auxiliary service that interacts with your API</li>
</ul>
</bloquote>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 25 points)</strong>
</summary>

<bloquote>
You can get a maximum of 25 points after completing this section. You can check more detailed assessment criteria in the Lovelace return box for Deadline 5. 
</bloquote>

</details>

---

# RESTful Client


## Client application description
### Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
You must provide a description of the application. You must clarify which are the goals of the application and why a user would like to use this application. <strong>You must also state what is the functionality provided by the RESTful API used by this application.</strong>


</bloquote>

</details>

---
:pencil2:The Game Trading CLI is a client application that allows users to interact with the Game Trade API and use its resources. This Client was built to provide fast and lightweight tool to use the API and was enhanced with Rich library to make it look nice and clean for the user. 
| Client Feature | API Endpoint | Feature description | HTTP Method |
|:-------------------:|:------------:|:--------------------:|:--------------------:|
| Register Account | /api/users/ | Registers a new user account with username, email, and password. | POST |
| Login | /api/users/username/games/ | Logs in the user with provided credentials without API side login logic | POST |
| View All Available Games | /api/games/ | Fetches and displays all available untraded games. | GET |
| View My Games | /api/users/username/games/ | Fetches and displays all games owned by the logged-in user. | GET |
| Add Game | /api/users/username/games/ | Adds a new game to the user's inventory (also uses CheapShark API). | POST |
| Delete Game | /api/users/username/games/<game_id>/ | Deletes a specific game from the logged-in user's inventory. | DELETE |
| Create Trade Request | /api/users/username/trades/ | Proposes a trade offering the user's game for a target game. | POST |
| Handle Trade Request | /api/users/username/trades/<trade_id>/ | Updates an existing trade status to either Accepted or Declined. | PUT |
| View All Users | /api/users/ | Fetches and displays a list of all registered users. | GET |
| View User Details | /api/users/username/ | Fetches and displays specific information about a single user. | GET |
| View Trade Details | /api/trades/<trade_id>/ | Fetches and displays details and status of a specific trade request. | GET |
| View Game Details | /api/games/<game_id>/ | Fetches and displays detailed information about a specific game. | GET |
| View All Trades | /api/trades/ | Fetches and displays a list of all trade requests in the system. | GET |
| View Trade Analytics | /api/analytics/successful-count/ | Retrieves and displays the number of successful and total trades. | GET |
| Delete User | /api/users/username/ | Deletes the specified user account from the system and logs out. | DELETE |

---

### Functional requirements

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Provide a use case diagram of your application. For each case, specify which is the API resource/s that cover the given functionality

</bloquote>

</details>

---

:pencil2: *Draw your diagram here including a discussion of use cases*

Logged-in user can do everything that Unauthenticated user can do. Add game also uses external CheapShark API.
<img width="819" height="1070" alt="UseCase" src="https://github.com/user-attachments/assets/c73ac2a7-cffc-4e64-99f3-4ac1ec01a2b1" />

---


## Client design
### GUI layout

<details>


<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Draw a diagram of the client layout. Students can use any software they want to do the sketching. For more professional-like design, students can use any wireframing tool available in Internet. Some of them can be found from <a href="https://zapier.com/blog/best-wireframe-tools/">https://zapier.com/blog/best-wireframe-tools/</a>. <a href="http://pencil.evolus.vn/Default.html">Pencil </a>is free, open source and easy to use. Other options are Visio and Balsamiq (you need a license). You can also create the UI using a paper and a pencil and scan the resulting drawing.
</bloquote>

</details>

---

<img width="279" height="466" alt="0_start" src="https://github.com/user-attachments/assets/c89090c0-9ff4-4532-908d-eb82ba59c773" />
<img width="695" height="115" alt="1" src="https://github.com/user-attachments/assets/44c87051-bb92-40a1-acc5-bf2c8bf4a6f7" />
<img width="618" height="84" alt="2" src="https://github.com/user-attachments/assets/fb539a62-d4df-4b65-b248-c36c3cd3a5d0" />
<img width="517" height="253" alt="3" src="https://github.com/user-attachments/assets/ac15248c-8db4-443d-bf23-d7cb1d7a273f" />
<img width="380" height="122" alt="4" src="https://github.com/user-attachments/assets/f8bb7fea-f5ac-4274-a35c-f4db7bcd7e8f" />
<img width="1081" height="146" alt="5" src="https://github.com/user-attachments/assets/e5dc6770-5c39-4580-a511-69d0c3817ed2" />
<img width="456" height="60" alt="6" src="https://github.com/user-attachments/assets/1cd15cc0-ba9c-46c1-8646-3c9d497a7a4f" />
<img width="446" height="84" alt="7" src="https://github.com/user-attachments/assets/11226f9f-d197-418b-af7f-6c013671073b" />
<img width="821" height="132" alt="8" src="https://github.com/user-attachments/assets/87cf0930-2853-44b0-96cb-1e3875b79f91" />
<img width="390" height="267" alt="9" src="https://github.com/user-attachments/assets/242a18c3-e020-4cf7-91e8-ec3c13813239" />
<img width="1101" height="115" alt="10" src="https://github.com/user-attachments/assets/750515c7-fe0b-46cd-80fb-d78ff277f2e4" />
<img width="1110" height="157" alt="11" src="https://github.com/user-attachments/assets/b69108f1-e65a-463c-8b33-e580b94afff9" />
<img width="1110" height="197" alt="12" src="https://github.com/user-attachments/assets/9e4fcba7-1db0-43b5-9115-9640df7564ad" />
<img width="491" height="427" alt="13" src="https://github.com/user-attachments/assets/3b9d56f9-5c5a-4381-9e98-b1432bc83134" />
<img width="1110" height="97" alt="14" src="https://github.com/user-attachments/assets/48abdd09-853b-4c59-a569-003978b6333e" />

---

### Screen workflow

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Draw the screen workflow of your client (show the possible screens that you can access from one specific screen, that is a hierarchy of screens)

</bloquote>



</details>


<img width="1000" height="600" alt="SWD" src="https://github.com/user-attachments/assets/ae795c62-8309-4ff5-82d8-2b4da83bb262" />


---



## Client implementation

<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the client application.&nbsp;</li>
	<li>External libraries. You can also report them in the <a href="doc/README.md">README.md</a> if the libraries are very big or need to be installed.</li>
	<li>The code for testing the application (if it exists).</li>
	<li>We recommend to include a set of scripts to run your application and tests (if they exist).</li>
	<li>A <a href="doc/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup/install the client</li>
			<li>How to configure and run the client</li>
			<li>How to run the different tests of your client (if you have implemented unit testing)</li>
		</ul>
	</li>
</ol>
<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). Check Exercise 4 for examples on how to document the code.
<strong> addition, should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources or generated by AI.</strong>
</bloquote>

</details>

---

:pencil2: *Implement your client and include a few screenshots of the final version of the client to show that meets the requirements*

---


# Auxiliary Service

## Service description
### Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
You must provide a description of the service. You must clarify which are the goals of the service and how it interacts with your API (and possibly the client). The service can be autonomous entity that does some automated work on the API (data cleaning, calculating composites etc.), or it can be commanded from the client interface to perform heavier tasks that would clog the API server itself (statistics generation, recommendation algorithms etc.). 


</bloquote>

</details>

---
The auxiliary service is an independent microservice that calculates trade statistics. When the client needs trade metrics, it queries the auxiliary service directly. The service retrieves the raw data from the main API, processes it to count the total and "Accepted" trades and returns a summarized response.

The service temporarily caches these calculations. The main API actively notifies the auxiliary service to clear this stored data whenever a user makes a change that affects trades.

The goal of this service is to offload the main API of the analytics logic, and separate it from the more trade handling -centered main API. While this is somewhat a proof of concept, if more complex analytics service was introduced, this distribution might prove beneficial in order to avoid overloading the main API.

---

### Functional requirements

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Provide a diagram that shows how the service communicates with other parts in the ecosystem.

</bloquote>

</details>

---
<img width="513" height="380" alt="image" src="https://github.com/user-attachments/assets/14312bd8-0000-4d6f-a079-f4cd0aad6e9a" />

---
## Auxiliary service implementation

<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the auxiliary service.&nbsp;</li>
	<li>External libraries. You can also report them in the <a href="doc/README.md">README.md</a> if the libraries are very big or need to be installed.</li>
	<li>The code for testing the service (if it exists).</li>
	<li>We recommend to include a set of scripts to run your service and tests (if they exist).</li>
	<li>A <a href="doc/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup/install the service</li>
			<li>How to configure and run the service</li>
			<li>How to run the different tests of your service (if you have implemented unit testing)</li>
		</ul>
	</li>
</ol>
<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). Check Exercise 4 for examples on how to document the code.
<strong> Should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources or generated by AI.</strong>
</bloquote>

</details>

---

:pencil2: *Do not need to write anything here. Implement your service*

---


# Use of AI

---

:pencil: We used VS code's chat window to do the missing docstrings to use our docstring layout and validated the output manually. We used model Claude Haiku 4.5 model and used the prompt "Create the missing docstrings for our project and make them follow our previous docstring format".

:pencil: Used Gemini Fast to generate table for client features, http methods etc. based on the table structure in API section of the wiki and client code. 

---

# Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Auxiliary service, cache|Luan Trieu|7h| 
|Bug fixes|Luan Trieu|2h| 
|Documentation|Luan Trieu|1h| 
|Auxiliary service and cache|Roni Karppinen|5h|
|Bug fixes and tests, docstrings|Roni Karppinen|2h|
|Documentation|Roni Karppinen|1h| 
|Client implementation|Minttu Ukkola|10h|
|Client description|Minttu Ukkola|2.5h|
|Auxiliary service demo and deployment|Minttu Ukkola|3h|