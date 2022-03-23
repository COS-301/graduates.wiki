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
### Roles
  USER : 
General users of the system. This role is the general user of the system and will have limited permissions with the system.
  STUDENT : 
These are the roles reserved for University of Pretoria Computer Sciences graduates and will have more permissions to view other
users and companies.  
  COMPANY : 
These users are the general companies that will search for employees and the STUDENT role will be able to search for employment at the 
listed companies. These companies will have to be thoroughly investigated as to not make it possible for malicious users to acquire the users of the systems information. These users will only have a very limited set of permissions before and during the vetting process.   
  REPRESENTATIVE :
 These as the representatives of the different companies that will have high level authorities with only the companies account as well as the users accounts under the company. 
  ADMIN :
 The Admins will perform the vetting of the company role as well as perform the general administrative role in the system. The Admin role will be able to perform any task that requires permission except for creating new admins. The admin creation role will only be perform by the super admin account of University of Pretoria.  
  SUSPENDED :
 This is a role reserved for either companies who have not been vetted yet or suspicious accounts as to make sure that those users will not be able to access any information they shouldn't have. 
### What has to be done for Splint 2
* Creating a fully functional repository with all necessary CRUD operations.
* Creating tests for the repository to fully test most if not all edge cases.
* Creating and inserting all mock test data for testing purposes.
### Problems
The creation of all the edge cases as to be able to fully test the implementation of the authorization feature so that no unauthorized individuals may break the system.
### Working on Problem
As the implementation of the authorization feature continues most edge causes will be discovered with the communication between different groups i.e. the admin console group will need certain admin authorities and thus will need form new edge cases.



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

