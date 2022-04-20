# Documentation
# Hosting API Documentation (By Delivery team)

## Requirements

All APIs, and services need to have a status so that we know whether they are running or not an example is the twitter status API: https://api.twitterstat.us/

The hosting API should work similar to the twitter status API and ping all the various services to see if they are running or not.

## Architecture

### Hosting Entity (called ApiHosting)

The ApiHosting is made up of two string objects, a name, and a status.

## Requirements

All APIs, and services need to have a status so that we know whether they are running or not an example is the twitter status API: https://api.twitterstat.us/

The hosting API should work similar to the twitter status API and ping all the various services to see if they are running or not.

## Architecture

### Hosting Entity (called ApiHosting)

The ApiHosting is made up of two string objects, a name, and a status.

![image](https://user-images.githubusercontent.com/90533439/164194131-d000e78f-5a24-496f-977e-87bc430096a8.png)

name: the name of the API/ service
status: the status of the API/service which can be either: Operational, Non-Operational, or Under Development

status Options:
**Operational:** All APIs and Services that are up should be Operational.
**Non-Operational:** All APIs that exists, however are not functionating for some reason, are Non-Operational.
**Under development:** All APIs and services that are not yet implemented should been Under Development.

the status was not implemented as an enum at the point as the requirement for the type of status is subject to change in future.

### Hosting Resolver

The hosting API only has one query which returns an array of ApiHosting objects.

![image](https://user-images.githubusercontent.com/90533439/164213254-a7f0787c-4031-4be6-99da-2313004db488.png)


## Implementation Details

### Imports

the @nestjs/terminus library was used to to ping check the various services documentation for @nestjs/terminus that was used :

-https://docs.nestjs.com/recipes/terminus

-https://wanago.io/2021/10/11/api-nestjs-health-checks-terminus-datadog/

### Performing health checks:

to perform health checks the following needs to be present:

![image](https://user-images.githubusercontent.com/90533439/164213310-3100a2a2-6d5f-4e35-956c-facce96bb830.png)


one needs a HealthCheckService and a HttpHealthIndicator because the health checks are performed using a get request, if the services is unable to respond to the get request then it is "Non-Operational" otherwise it is "Operational"

Since all the API are implemented using graphQL the get request needs to send an actual query to http://localhost:3333/graphql instead of using the various existing queries and specializing the get request for each API a simple ping check query was added to each API, that simple returns a string with the text "on". The Query is name is as follows "pingNameOfTheAPI" for the example the query inside the resolver of the Storage API is as follows:

![image](https://user-images.githubusercontent.com/90533439/164213333-931b2ccd-2624-41db-b092-f281eb866eee.png)


One can now ping  the storage API with a get request using the following URL [http://localhost:3333/graphql?query={pingStorage}](http://localhost:3333/graphql?query=%7BpingStorage%7D) this then allows us to create a generic health check function called checkApiHealth() which will not need to be updated as APIs are added and removed.

![image](https://user-images.githubusercontent.com/90533439/164213368-d1d6cbfd-8803-4a96-88d9-24095b759ce7.png)


the parameters are a HealthCheckParameters array which is an array that contains all the APIs that need to be ping checked.

![image](https://user-images.githubusercontent.com/90533439/164213398-051f7a65-b601-45c1-8072-827bc332617a.png)


new APIs and should be added to this array, those APIs should also have a pingNameOfTheAPI query insider their resolver as specified above.

lastly we have the AddAllUnimplemented() function which simply adds all the API's and services that are Under Development. this should be updated during the development process.

![image](https://user-images.githubusercontent.com/90533439/164213421-22859c58-cfc9-4137-9bcb-fac3b459878d.png)


## Future Plans

- In future the API could potentially provide a way to check the up-time and down-time of APIs and services. 
- consider the twitter Status API, it also provides a way to record past incidents were specific services were not available this will can be implemented as well.
- A potential refactor in future, calling this API the hosting API might not be the best choice for a name a potential refactor might be needed.

* * *


name: the name of the API/ service
status: the status of the API/service which can be either: Operational, Non-Operational, or Under Development

status Options:
**Operational:** All APIs and Services that are up should be Operational.
**Non-Operational:** All APIs that exists, however are not functionating for some reason, are Non-Operational.
**Under development:** All APIs and services that are not yet implemented should been Under Development.

the status was not implemented as an enum at the point as the requirement for the type of status is subject to change in future.

### Hosting Resolver

The hosting API only has one query which returns an array of ApiHosting objects.

![5970cd9892cf35e2c5c2a2d46f4f9acd.png](:/f350bfc416214ec48edcafa5aa8c71eb)

## Implementation Details

### Imports

the @nestjs/terminus library was used to to ping check the various services documentation for @nestjs/terminus that was used :

-https://docs.nestjs.com/recipes/terminus

-https://wanago.io/2021/10/11/api-nestjs-health-checks-terminus-datadog/

### Performing health checks:

to perform health checks the following needs to be present:

![139435b20930f48d287c143489b49ef4.png](:/22996e7593a84401a1b60b5b8bb972c8)

one needs a HealthCheckService and a HttpHealthIndicator because the health checks are performed using a get request, if the services is unable to respond to the get request then it is "Non-Operational" otherwise it is "Operational"

Since all the API are implemented using graphQL the get request needs to send an actual query to http://localhost:3333/graphql instead of using the various existing queries and specializing the get request for each API a simple ping check query was added to each API, that simple returns a string with the text "on". The Query is name is as follows "pingNameOfTheAPI" for the example the query inside the resolver of the Storage API is as follows:

![2ed3c2adcfa8ff69fb53d8082ffe5fca.png](:/90aba2b5bdbe4d56b21befe12b195863)

One can now ping  the storage API with a get request using the following URL [http://localhost:3333/graphql?query={pingStorage}](http://localhost:3333/graphql?query=%7BpingStorage%7D) this then allows us to create a generic health check function called checkApiHealth() which will not need to be updated as APIs are added and removed.

![1e9a0145063ba212db761310c29ccc11.png](:/be19a79d510247eca2add7f03f1a68b9)

the parameters are a HealthCheckParameters array which is an array that contains all the APIs that need to be ping checked.

![2d36548eaea5242f2ac454008320b627.png](:/54d5d613a0434c89a96192192277efe4)

new APIs and should be added to this array, those APIs should also have a pingNameOfTheAPI query insider their resolver as specified above.

lastly we have the AddAllUnimplemented() function which simply adds all the API's and services that are Under Development. this should be updated during the development process.

![0abf666e642072f248aaeb3791c46dc7.png](:/b6aa4c0e0ddf4bac8072585785f1de22)

## Future Plans

- In future the API could potentially provide a way to check the up-time and down-time of APIs and services. 
- consider the twitter Status API, it also provides a way to record past incidents were specific services were not available this will can be implemented as well.
- A potential refactor in future, calling this API the hosting API might not be the best choice for a name a potential refactor might be needed.

* * *

# Storage API Documentation
## Requirements
## Architecture 
## Implementation Details
# Student Explore API Documentation
## Requirements
## Architecture 
## Implementation Details
## Remarks for future Teams
# General Remarks

- Use camelCase when naming things.

# Meeting Minutes
## General Meeting 2022-03-21
Folder structure explanation:
- What each folder is about.
- How to run and test API.
- How to query API.
- API schema.

## Meeting with PHP team 2022-03-17
The above mentioned team will create a system where it is possible to check if the user attempting to make API call has the correct permissions, this call should be done before an API call is made, further will be discussed in the next meeting.

## General Meeting 2022-03-15
- Michael du Plessis will be the head API engineer.
- The head Data engineer (Kaylee Posthumus) requested a meeting with the head API engineer (Micheal du Plessis).
- We need to communicate with the data engineers on what data they need.
- We need to discuss the schema, and how to standardize the APIs this will be done during our next meeting (Monday 21 March).
- In the meantime, we need to get familiar with graphQL code first approach https://docs.nestjs.com/graphql/quick-start#code-first.
- A separate API page on the wiki will be create that will describe how to call the different APIs.
- The APIs will need to be bundled using docker.
- ALL APIs will need a status so that we know whether they are running of not for the API status page example: https://api.twitterstat.us/.
- Mobile API is not needed, this will be communicated with Arne to figure out what needs to be done for the Mobile feature.
- Storage will need to be done using a rest API instead of graphQL however everyone else will still need to use graphQL.
- We need to contact the developer of the tuks timetable app as they can give us guidance on how to use the UP API.
***

***
