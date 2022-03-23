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
### Communication with Data-engineers
Through splint 1 a large amount of communication was made with The Data-engineering team as to create a documentation for the standards
of the database code and data calling the database.
A meeting was held as to prepare the schema for the database and with our feature being authorization my 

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

