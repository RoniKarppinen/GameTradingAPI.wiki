# Important information for Deadline 3


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 3** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section you must implement a RESTful API. <strong>The minimum requirements are summarized in the&nbsp;<a href="https://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/pwp-project-work-assignment/#minimum-requirements-and-constraints">Minimum Requirements</a>&nbsp;section of the Project Work Assignment. If you do not meet the minimum requirements this section WILL NOT be evaluated. Please, remember that the API should be use a Resource Oriented Architecture</strong>
<h3>CHAPTER GOALS</h3>
<ul>
<li>Implement a RESTful API</li>
<li>Write tests for the API</li>
</ul>
</bloquote>

</details>

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 21 points)</strong>
</summary>

<bloquote>
You can get a maximum of 21 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# RESTful API implementation

## List of implemented resources

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
A list of all resourcess. Each resource should include its URL, a short description and supported methods. You should mark also which is the name of the class implementing the resource (if you have implemented such resource) Consider that you do not need to implement every resource you initially planned. &nbsp; The minimum requirements are summarized in the <a href="https://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/pwp-project-work-assignment/#minimum-requirements-and-constraints">Minimum requirements section</a> from the Project work assignment. 

</bloquote>

</details>

---

:pencil2: *List your resources here. You can use the table below for listing resources. You can also list unimplemented resources if you think they are worth mentioning*

| Resource name         | Resource url                                  | Resource description                                                                                                                   | Supported Methods | Implemented               |
|:---------------------:|:---------------------------------------------:|:--------------------------------------------------------------------------------------------------------------------------------------:|:-----------------:|:-------------------------:|
| User Collection       | /api/users/                                   | Registers a new user with a unique username and email, or retrieves a list of all registered users.                                    | GET, POST         | Yes (UserCollection)      |
| User Item             | /api/users/<user:user>/                       | Retrieves information about a specific user, or deletes a user account and the games associated with the user if a game hasn't been traded. | GET, DELETE       | Yes (UserItem)            |
| Game Collection       | /api/games/                                   | Lists all untraded games currently available.                                                                                          | GET               | Yes (GameCollection)      |
| Game Item             | /api/games/<game:game>/                       | Retrieves information about a specific game by its ID.                                                                                 | GET               | Yes (GameItem)            |
| Trade Collection      | /api/trades/                                  | Retrieves a list of all trade requests.                                                                                                | GET               | Yes (TradeCollection)     |
| Trade Item            | /api/trades/<trade:trade>/                    | Retrieves detailed information about a specific trade request by its ID.                                                               | GET               | Yes (TradeItem)           |
| User Game Collection  | /api/users/<user:user>/games/                 | Lists or creates game listings for a specific user.                                                                                    | GET, POST         | Yes (UserGameCollection)  |
| User Game Item        | /api/users/<user:user>/games/<game:game>/     | Deletes a specific game from a user's listing.                                                                                         | DELETE            | Yes (UserGameItem)        |
| User Trade Collection | /api/users/<user:user>/trades/                | Creates a new trade request.                                                                                                           | POST              | Yes (UserTradeCollection) |
| User Trade Item       | /api/users/<user:user>/trades/<trade:trade>/  | Updates the status of an existing trade (Pending, Accepted, Declined).                                                                 | PUT               | Yes (UserTradeItem)       |
---

## Basic implementation
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the RESTful API&nbsp;</li>
	<li>The external libraries that you have used</li>
	<li>We recommend to include a set of scripts to setup and run your server </li>
	<li>A database file or the necessary files and scripts to automatically populate your database.</li>
	<li>A <a href="documents/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup the framework.</li>
			<li>How to populate and setup the database.</li>
			<li>How to setup (e.g. modifying any configuration files) and run your RESTful API.</li>
			<li>The URL to access your API (usually <em>nameofapplication/api/version/</em>)=&gt; the path to your application. We mean the entry point, the main endpoint of your API.</li>
		</ul>
	</li>
</ol>
<em>Do not forget to include in the <a href="doc/README.md">README.md</a> file which is the path to access to your application remotely.</em>

<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). 
&nbsp;<strong>In addition should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources or generated with the help of AI. Always provide a link to the original source. This includes links to the course material.</strong>
</bloquote>

</details>

---
:pencil2: *You do not need to write anything in this section, just complete the implementation.*

---

### RESTful API testing
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The code to test your RESTful API (Functional test)
		<ul>
			<li>The code of the test MUST be commented indicating what you are going to test in each test case.</li>
			<li>The test must include values that force error messages</li>
		</ul>
	</li>
	<li>The external libraries that you have used</li>
	<li>We recommend to include a set of scripts to execute your tests.</li>
	<li>A database file or the necessary files and scripts to automatically populate your database.</li>
	<li>A <a href="documents/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>Instructions on how to run the different tests for your application.</li>
		</ul>
	</li>
</ol>
Do not forget to include in the <a href="doc/README.md">README.md</a> the instructions on how to run your tests. Discuss briefly which were the main errors that you detected thanks to the functional testing.

Remember that you MUST implement a functional testing suite. A detailed description of the input / output in the a REST client plugin.

In this section it is your responsibility that your API handles requests correctly. All of the supported methods for each resource should work. You also need to show that invalid requests are properly handled, and that the response codes are correct in each situation.
</bloquote>

</details>

---
* Functional tests revealed failures when creating Game records that did not have ```description``` and ```image_path``` values. Fixed this by adding ```default=""``` in ```db.py```
* Also added ```default=""``` to UserGameListing
* Testing also revealed that when we tried return ```NotFound(description="User not found"), 404```, it caused an error because Flask apparently expects a standard data type in a return tuple. Removing the code fixed the issue.
* Mistakenly treated ```trade``` object as a dictionary by writing ```status = trade["status"]```. Fixed it by getting status from expected JSON ```data["status"]``` and assigning it to the database object ```trade.status = status```



---

## REST conformance

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Explain briefly how your API meets REST principles. Focus specially in presenting the 4 principles: <strong>Addressability, Uniform interface, Statelessness and Connectedness</strong>. Provide examples (e.g. how does each HTTP method work in your API). 
</bloquote>

</details>

---
Addressability:
* Every resource in the system is uniquely identifiable through a specific URI. For example, a specific game is uniquely addressed at /api/games/<game>/ and a specific user's inventory is addressed at ```/api/user/<user>/games/```.

Uniform Interface:
* We used standard HTTP methods across all endpoints
   * Get: Retrieves resource
   * Post: Creates new resources (e,g,. ```POST /api/trades/``` creates a new trade request)
   * Put: Modifies an existing resource
   * Delete: e.g., ```DELETE /api/users/<username>/``` deletes a user account

Statelessness: The server does not store client session state between requests. Every HTTP request contains all necessary context and data required for the server to process it independently.

Connectedness: Basic connectedness on resource creation: When a new user, game, or trade is created using ```POST```, the server responds with a ```201``` status and a location header pointing to the exact URI of the new resource. However our standard JSON representation doesn't include hypermedia links.

---

## Extras

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Details on extra features</strong>
</summary>
<bloquote>
This section lists the additional features that will be graded as part of the API but are not required. In addition to implementing the feature you are also asked to write a short description for each. Please, note that you need to **document here** those aspects if you want to be graded. Is not enough to include them in the code. 
</bloquote>

</details>

### URL Converters

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you used URL converters</strong>
</summary>
<bloquote>
Write a short rationale of how URL converters are used, including your thoughts on the possible trade-offs. Go through all URL parameters in your API and describe whether they use a converter, what property is used for converting, or why it's not using a converter.
</bloquote>
</details>

---

We used Werkzeug URL converters (BaseConverter) to automatically query the database and turn the URL variables into SQLAlchemy objects before they hit route methods.

URL Parameters:
* ```<user:user>```, ```UserConverter```,
   * ```username``` (String). The converter queries the ```User``` model for this exact username and passes the fully populated ```User``` object to the endpoint.
* ```<game:game>```, ```GameConverter```
   * ```id``` (Integer) -> Returns Game object.
* ```<trade:trade>```, ```TradeConverter```,
   * id (Integer) -> Returns Trade object.
* ```<string:username>```, built-in string converter

---

### Schema Validation

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you used JSON schema validation</strong>
</summary>
<bloquote>
Write a short description of your JSON schemas, including key decision making for choosing how to validate each field. 
</bloquote>
</details>

---

We used ```jsonschema``` to validate all ```POST```, ```PUT``` and ```DELETE``` requests before the yreach the database.
* User registration: Requires ```username```, ```email``` and ```password```. Standard email formatting enforced.
* Game listings: ```POST``` requires ```title``` and ```is_digital``` to  keep entries clean. ```Delete``` requires and ```id``` to prevent type mismatches
* Trade requests: Requires ```send_game_id``` and ```receiver_game_id``` as strictly typed integers to securely match primary keys.
* Trade status updates: Requires ```status```. Used ```enum``` constraint ([```"Pending, "Accepted", "Declined"```]) so the system processes only valid trade states.

---

### Caching

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you implemented server side caching</strong>
</summary>
<bloquote>
Explain your caching decisions here. Include an explanation for every GET method in your API, explaining what is cached (or why it is not cached), and how long is it cached (and why). If you are using manual cache clearing, also explain when it happens.
</bloquote>
</details>

---

Caching is implemented in two places. In the main API, the GET /api/games endpoint is cached indefinitely using Flask-Caching FileSystemCache. A timeout is not used because every mutation that affects the game collection, such as adding a game, deleting a game or accepting a trade, triggers manual cache invalidation immediately, keeping cache always consistent with the database. All other GET endpoints in the main API are not caches, as they either serve per-user data or trade details where caching would not be worthwhile. In  the auxiliary analytics service, the GET /api/analytics/successful-count/ endpoint caches a computed summary of trade statistics in memory to avoid repeated HTTP and database reads. It's cleared via POST /api/analytics(invalidate/ request sent by the main API whenever a trade is created, a trade status is updated or a game is deleted.
---

### Authentication

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you implemented authentication</strong>
</summary>
<bloquote>
Explain your authentication scheme here. Describe the authentication requirements for each resource in your API, and your reasoning for the decisions. In addition, provide a plan for how API keys will be distributed, even if the distribution is not currently implemented.
</bloquote>
</details>

---

:pencil2: Authentication is done using API keys that are passed with the header. When user registers, a token using secrets is generated and hashed using hashlib, it is then stored to the database. The API provides the user with their API key as response to the registration. @require_user_key decorator is used to protect user-specific routes so other users can not affect wrong users games or trades etc.
Protected routes:
- Deleting an account: DELETE /api/users/<user:user>/
- Adding a game listing: POST /api/users/<user:user>/games/
- Deleting a game listing: DELETE /api/users/<user:user>/games/<game:game>/
- Creating a trade request: POST /api/users/<user:user>/trades/
- Updating a trade status: PUT /api/users/<user:user>/trades/<trade:trade>/

---

# Use of AI

---

We have used Gemini Fast to generate docstring template using the prompt:
 
```Write me a python docstring template with the following titles: Description, Inputs, Outputs and Exceptions```

We also used the same model to generate pytest templates using the prompt:
```
Write me a pytest template. Use this code snippet as a base:

"        data = request.json
        if not data:
            raise UnsupportedMediaType
        try:
            validate(request.json, self.json_schema(), format_checker=draft7_format_checker)
        except ValidationError as e:
            raise BadRequest(description=(str(e)))

        username = data["username"]
        email = data["email"]
        password = data["password"] # Should this be hashed?

        if User.query.filter_by(username=username).first():
            raise BadRequest(description="Username already exists")
        elif User.query.filter_by(email=email).first():
            raise BadRequest(description="Email already exists")

        user = User(
            username=username,
            email=email,
            password=password
        )
        
"
```


---

# Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|API Implementation|Luan Trieu|3h| 
|Wiki writing|Luan Trieu|1.5h|
|Communicating with team|Luan Trieu|1h|
|Validating others code and wiki texts|Luan Trieu|1.5h|
|Writing the tests|Luan Trieu|3h|
|Fixing linter bugs|Luan Trieu|1h|
|Communicating with team|Roni Karppinen|1.5h|
|Validating others code and wiki texts|Roni Karppinen|1.5h|
|API Implementation|Roni Karppinen|3h|
|Writing the tests|Roni Karppinen|3h|
|Fixing linter bugs|Roni Karppinen|1.5h|
|API Implementation and fixes|Minttu Ukkola|10h| 
|Communicating with the team|Minttu Ukkola|1h|
|Test review and populate test fix|Minttu Ukkola|0.5h|
