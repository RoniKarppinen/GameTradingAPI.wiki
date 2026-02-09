# Important information for Deadline 2


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 2** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section students must design and implement the database structure (mainly the data model).

In this section you must implement:
<ul>
<li>The database table structure.</li>
<li>The data models (ORM)</li>
<li>Data models access methods (if needed)</li>
<li>Populating the database using the models you have created</li>
<ul>
</bloquote>
<strong>In this section you should aim for a high quality small implementation instead of implementing a lot of features containing bugs and lack of proper documentation.</strong>
<h3>SECTION GOALS:</h3>
<ol>
<li>Understand database basics</li>
<li>Understand how to use ORM to create database schema and populate a database</li>
<li>Setup and configure database</li>
<li>Implement database backend</li>
</ol>
</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# Database design and implementation

## Database design
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe your database. The documentation must include:
<ul>
<li>A name and a short description of each database model. Describe in one or two sentences what the model represents.</li>
<li>An enumeration of the attributes (columns) of each model. Each attribute must include:
	<ul>
		<li>Its type and restrictions (values that can take)</li>
		<li>A short description of the attribute whenever the name is not explicit enough. E.g. If you are describing the users of a "forum", it is not necessary to explain the attributes "name", "surname" or "address" </li>because their meanings are obvious.
		<li>Characteristics of this attribute (e.g. if it is unique, if it contains default values)</li>
	</ul>
</li>
<li>Connection with other models (primary keys and foreign keys)</li>
<li>Other keys</li>
</ul>
You can use the table skeleton provided below

For this section you can use a visual tool to generate a diagram. Be sure that the digram contains all the information provided in the models. Some tools you can use include: <a href="https://www.dbdesigner.net/">https://dbdesigner.net/</a>, <a href="https://www.lucidchart.com/pages/tour/ER_diagram_tool">https://www.lucidchart.com/pages/tour/ER_diagram_tool</a>, <a href="https://dbdiffo.com/">https://dbdiffo.com/</a>

</bloquote>

</details>

---

The Users table represents the users of game trading system.

Table 
**User**:

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Relations**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|id | Integer | Unique | Unique identifier for the user | Primary key, auto-increment and unique | Referenced by Games.owner_id |
|username | String | Max 40 characters | The name of the user | Unique, not null | None | 
|email|String|Valid email Max 40 characters|Contact email for the user| Unique, not null | None | 
|password|String|Max 40 characters|The password of user| Not null | None |

The Games table represents games that are traded by users.

Table 
**Game**:

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Relations**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|id | Integer | Unique | Unique identifier for the game listing | Primary key, auto-increment and unique | Referenced by Trades.sender_game_id, Trades.receiver_game_id  |
|title | String | Max 100 characters | The name of the game | Not null | None | 
|description| Text | Max 700 characters | User written description of the item| Nullable | None | 
|image_path | String | Max 255 characters | File path where the image is stored on server | Nullable | None |  
| is_digital | Boolean | True or False | The format of the game, True means that game is digital | Not null | None |
| is_traded | Boolean | True or False | Has the game been traded | Defaults to False | None |
|owner_id | Integer | Must exist in Users | ID of the user who listed the game | Not null | Foreign key: Users.id |


The Trades table tracks trades made by users.

Table 
**Trade**:

| **Name** | **Type** | **Restrictions** | **Description** | **Characteristics** | **Relations** |
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
| id | Integer| Unique| Unique identifier for the trade record | Primary key, auto-increment and unique | None |
| timestamp | DateTime | Valid datetime format | Exact time the trade was finalized | Defaults to current UTC time | None |
| status | String |Max 20 characters| "Pending", "Accepted", "Declined" | Current state of the trade | Defaults to "Pending" | None |
| sender_game_id |  Integer  | Must exist in Games or NULL | ID of offered game | Not null | Foreign key: Games.id |
| receiver_game_id |  Integer  | Must exist in Games or NULL | ID of wanted game | Not null | Foreign key: Games.id |

Diagram of the database:

<img width="730" height="294" alt="database" src="https://github.com/user-attachments/assets/744709a0-93b0-4a9c-9dd5-6a1a0820eaf5" />

---

## Database implementation
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
<li>The ORM models and functions</li>
<li>A <var>.sql dump</var> (or similar data structure) of a database or the <var>.db file</var> (if you are using SQlite). The provided document must contain enough information to replicate your database. You must provide a populated database in order to test your models.</li>
<li>The scripts used to generate your database (if any)</li>

<li>A README.md file containing:
	<ul>
		<li>All dependencies (external libraries) and how to install them</li>
		<li>Define database (MySQL, SQLite, MariaDB, MongoDB...) and version utilized</li>
		<li>Instructions how to setup the database framework and external libraries you might have used, or a link where it is clearly explained. </li>
		<li>Instructions on how to setup and populate the database.</li>
	</ul>
</li>
<li> If you are using python a `requirements.txt` with the dependencies</li>
</ol>

</bloquote>

</details>

---

:pencil2: *You do not need to write anything in this section, just complete the implementation.*

---

# Use of AI

---

:pencil: If you have use AI during this deliverable, explain what tool/s you have used and how. 


Gemini 3 Thinking model was used to convert the database design into Markdown table format, the prompt:

```
I will give you three tables, format them into this format and also add backticks so I can copy it directly
###
| First Header | Second Header |
| ------------- | ------------- |
| Content Cell | Content Cell |
| Content Cell | Content Cell |
###
users
Name,Type,Restrictions,Description,Characteristics,Relations
id, Integer, Must be positive and unique, Unique identifier for the
user, Primary key, auto-increment and unique, Referenced in tables Games and Trades
username, String, Max 40 characters, The name of the user, Unique, not null, None
email, String, Valid email, Contact email for the user, Unique, not null, None
password, String, Max 40 characters, The password of user, Not null, None


games
Name,Type,Restrictions,Description,Characteristics,Relations
id, Integer, Must be positive and unique, Unique identifier for the game listing, Primary key, auto-increment and unique, None
title, String, Max 100 characters, The name of the game, Not null, None
description, Text, Max 700 characters, User written description of the item, Nullable, None
image_path, String, Max 255 characters, File path where the image is stored on server, Nullable, None
is_digital, Boolean, True or False, The format of the game, True means that game is digital, Not null, None
is_traded, Boolean, True or False, Has the game been traded, Defaults to False, None
owner_id, Integer, Must exist in Users, ID of the user who listed the game, Not null, Foreign key: Users.id

trades
Name,Type,Restrictions,Description,Characteristics,Relations
id, Integer, Must be positive and unique, Unique identifier for the trade record, Primary key, auto-increment and unique, None
timestamp, DateTime, Valid datetime format, Exact time the trade was finalized, Defaults to current UTC time, None
status, String, "Pending", "Accepted", "Declined", Current state of the trade, Defaults to "Pending", None
sender_game_id,  Integer , Must exist in Games or NULL, ID of offered game, Not null, Foreign key: Games.id
receiver_game_id,  Integer , Must exist in Games or NULL, ID of wanted game, Not null, Foreign key: Games.id
```

In addition, the Gemini 3 Thinking model was used to generate the correct DBML syntax from the tables we designed ourselves for the diagram, the prompt:

```
I will give you three tables, format them into DBML syntax

| Name | Type | Restrictions | Description | Characteristics | Relations |
| :--- | :--- | :--- | :--- | :--- | :--- |
| id | Integer | Must be positive and unique | Unique identifier for the user | Primary key, auto-increment and unique | Referenced in tables Games and Trades |
| username | String | Max 40 characters | The name of the user | Unique, not null | None |
| email | String | Valid email | Contact email for the user | Unique, not null | None |
| password | String | Max 40 characters | The password of user | Not null | None |


| Name | Type | Restrictions | Description | Characteristics | Relations |
| :--- | :--- | :--- | :--- | :--- | :--- |
| id | Integer | Must be positive and unique | Unique identifier for the game listing | Primary key, auto-increment and unique | None |
| title | String | Max 100 characters | The name of the game | Not null | None |
| description | Text | Max 700 characters | User written description of the item | Nullable | None |
| image_path | String | Max 255 characters | File path where the image is stored on server | Nullable | None |
| is_digital | Boolean | True or False | The format of the game | True means that game is digital, Not null | None |
| is_traded | Boolean | True or False | Has the game been traded | Defaults to False | None |
| owner_id | Integer | Must exist in Users | ID of the user who listed the game | Not null | Foreign key: Users.id |


| Name | Type | Restrictions | Description | Characteristics | Relations |
| :--- | :--- | :--- | :--- | :--- | :--- |
| id | Integer | Must be positive and unique | Unique identifier for the trade record | Primary key, auto-increment and unique | None |
| timestamp | DateTime | Valid datetime format | Exact time the trade was finalized | Defaults to current UTC time | None |
| status | String | "Pending", "Accepted", "Declined" | Current state of the trade | Defaults to "Pending" | None |
| sender_game_id | Integer | Must exist in Games or NULL | ID of offered game | Not null | Foreign key: Games.id |
| receiver_game_id | Integer | Must exist in Games or NULL | ID of wanted game | Not null | Foreign key: Games.id |
```


---

# Resources allocation 
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Reviewed Roni's database plan, suggested improvements|Minttu Ukkola|0.5h| 
|Programming the database and population scripts|Minttu Ukkola|3h| 
|Testing the database setup instructions|Minttu Ukkola|0.5h| 
|Communicating with the team|Minttu Ukkola|1.5h| 
|Plan the database|Roni Karppinen|2.0h| 
|Communicating with the team|Roni Karppinen|1.5h| 
|Creating diagram|Roni Karppinen|0.5h|
|Code Review|Luan Trieu|0.5h|
|Plan the database|Luan Trieu|0.5h| 
|Communication with the team|Luan Trieu|0.5h| 
|Documentation regarding the API implementation|Luan Trieu|0.5h|  
|||| 