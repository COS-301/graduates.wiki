# Documentation

## Roles

## System Requirements Specification

## Designs

## UI
   ### Mocks

## API 
   ### Mocks

## Backend

## Database
### Summary of what was done:
* Communicated with the other data-engineer to create a format for which to code in the database schema and files.
* Communicated and created the schema with the other data-engineers for the general permissions and roll permissions of the different users.
* Created mock entities to the state which permissions different users will have based on the request that they send through i.e.
(Users can create stories, but can't create Admins) 
* Created a mock repository to simulate getting data from a database using the basic CRUD operations.
* Created mock tests to simulate the calling of the repository functions and making sure that a desired response is received.
* Started creating mock data for the database edge cases.
### What has to be done for Splint 2
* Creating a fully functional repository with all necessary CRUD operations.
* Creating tests for the repository to fully test most if not all edge cases.
* Creating and inserting all mock test data for testing purposes.
### Problems
The creation of all the edge cases as to be able to fully test the implementation of the authorization feature so that no unauthorized individuals may break the system.


## Testing Plan
   ### Unit Testing:
        Tools: Jest (https://jestjs.io/docs/getting-started )

        What to test: 
            * Permissions granted i.e. After request for access has been given, is the company able to see the graduate/students profile
            * Permissions revoked i.e. when a user is suspended
            * Admin rights
            * Logging Tests
   
   ### Integration testing:
        Tools: Jest (https://jestjs.io/docs/getting-started )
        
        What is integration testing: 
            * Testing interdependencies of modules/libraries, in layman's terms, see if different modules that need each other actually work properly when integrated

   ### End-to-End Testing
        Tools: Cypress  (https://medium.com/joolsoftware/unittesting-angular-components-with-cypress-202a38d9f81a)

   ### Testing Protocols
        Standard Format to be followed:
            * Pass: Date, Description, Developer, Tester, Commit hash, test status (Pass/Fail) 
            * Fail: Date, Description, Details of the Error, Developer, Tester, Commit hash, test status (Pass/Fail) 

        Include Code coverage report 
            * Use the following command to generate a code coverage report:
                * ng test  - -no-watch - -code-coverage

        Tests and testing logs (including unit tests) will be stored in a subdirectory of the repository with the same standard format as the libs.
        All tests listed above should passed before PR is merged

