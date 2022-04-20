# Documentation
# Hosting API Documentation (By Delivery team)
## Requirements

## Architecture 
The hosting API is made up of two string objects, a name, and a status

![image](https://user-images.githubusercontent.com/90533439/164194131-d000e78f-5a24-496f-977e-87bc430096a8.png)

`JS
type ApiHosting{
    name: String!
    status: String!
}
`
the name is the name of the service
The status is the, status of the service status can be either: Operational, Non-Operational, or Under Development

status use cases:
Operational: All APIs and Services that are up should be Operational.
Non-Operational: All APIs that exists, however are not functionating for some reason, are Non-Operational.
Under development: All APIs and services that are not yet implemented should been Under Development.
## Implementation Details

## Future Plans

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