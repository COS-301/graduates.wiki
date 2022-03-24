This page is dedicated to the services that are offered by each feature. Comprehensive Documentation should be provided documenting each feature's services. 

# Company Representative
**1.Introduction**

This document will detail all of the Backend business logic required for the
Company representative feature. Please take note that the documentation is
subject to change as more requirements are added and more improvements
are made. Core functions will be classified as either Queries, Commands or
Events. A short description will be given on each functionality and the name
of the Command or Query and it’s respective handler


**2. Services**

The Services layer will offer Services to the api client. More specifically,
the services layer will interact with the Handlers in order to execute the
Command or Query. These services are services needed to get data from the
database to the client. And also updating data on the database. We will use
company-representative.services.ts to contain all our services.

**3. Controller**

The Controller will be responsible for handling incoming get requests and out-going post requests to the database. Controllers will use Services to execute
operations: POST, PUT, GET, etc. We will use company-representative.controllers.ts
to contain all our Controllers.

**4. CQRS Pattern**

To stay true to the Pattern, We classify function as either a Command,
Query or Event. The handlers will be responsible for the business logic.
Every Command, Query or Event will have it’s own handler.

**4.1 Command**

Each Command will have a:
* Command Interface
* Command Handler

**4.2 Query**

Each Query will have a:
* Query Interface
* Query Handler

**4.3 Event**

Each Event will have an:
* Event Interface
* Event Handler

**5. Functions**

These are the core Functions of the Backend Service.

**5.1 getOne(id: number) : User**

This function returns user object based on the id provided by the client. It
returns a representative of corresponding to the id.

**5.2 getAll() : User**

This function returns all entries in the database. It returns all Representatives in the database

**5.3 update(user: User): UpdateResult**

This function updates a tuple within the database and returns the results of
that change. It returns a response body detailing the change.

**5.4 delete(id: number): DeleteResult**

This function removes a tuple within the database and returns the results of
that change. It returns a response body detailing the change.

**5.5 createUser(user: User)**

This function accepts an object of type User and creates a Representative
profile using the argument
