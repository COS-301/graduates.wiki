# Authentication Wiki

## Functional Requirements
### Registration:
This entails that the portal has an Email verification to make sure that the email is a student email when registering and not a random person trying to access the portal. The emails must also be checked to see if they are valid email addresses in use and not ‘dummy’ emails. The passwords of users need to meet a certain criteria for the users safety such as the passwords being a minimum 8 characters in length and containing at least 1 special character. The password also needs to be hashed and salted so the user's login details are encrypted and can not easily be stolen.

### Login:
The login feature requires Email validation to ensure it is on the system for an existing user and that the email address is correct for a user. Passwords must also be checked to be correct and correspond if the email address is valid. A forgotten password system could potentially be in place in the case that the user forgets their password allowing them to recover it to login.

### Session Identification/Tokens/AuthGuards:
Session identification can be put in place to ensure that users are not taken advantage of such as a hacker using their session ID to use the portal for malicious purposes. We could potentially implement refresh tokens to stop this as the hacker would only have a certain amount of time before the token expires and a new one needs to be issued.

## Non-Functional Requirements
NFR1 View password button

NFR2 Login feedback


## Components/Services
### Reece Stephenson - u20431997 
Project Manager, Designer
Did design of the login/registration pages

### Damian Vermeulen - u20538945
Business Analyst
	Created the Software Requirements Specification as the main document to better illustrate what team Delphi features with a better understanding of our thought process on the features.
	Setup the Functional Requirements for the team on what our defined features are with another document being the Feature Suggestions when all teams were still presenting features forward for consideration, with the Feature Story to decide how we should get around authentication as a feature. I have also assisted the project manager with other documents and tasks when needed. 
	In Sprint 2 I will be completing the Software Requirements Specification with some edits and additional information to ensure it has all the information necessary to inform a reader on how we implemented the feature as well as thoughts about the development. I will also complete any other tasks or documents that we need during Sprint 2.

### Rebecca Pillay - u17016534
UI Engineer
I created structural component hierarchy diagrams for each page of the login and registration system. This allows for easy translation of structure into code, once the UI Kit is established and Angular components are ready for integration. 
Placeholder Angular Palette and Angular Material Theme was established. Before the discussion with the UI Engineers, themes and palettes were created to hone skills using the respective frameworks and work towards a clickable system at the soonest possible time.
I researched NGXS and implementation with authentication UI, paying close attention to cookies and how they will be dealt with in the registration and login process. When a decision has been made on how to proceed (Angular Storybook compatibility etc.) and the UI Kit is defined, consolidation of the final UI for the authentication feature pages will take place and appropriate libraries will be created, to be ready for Sprint 2. 

### Mohammed Moola - u18197729
API Engineer


### Mxolisi Mkanzi -
 Backend/Service Engineer- Created the structure for the Backend.
Implemented the entities, commands and queries that will be required for user registration and authentication. I also researched how tokens can be created for authentication using Passport from NestJS.


### Leonardo Wessels - u17229457
Data Engineer
Did Authentication Repository function contract documentation, this documentation defined the functionality that the database repository would provide while also giving information about attributes and issues with solutions or workarounds that are found. Created skeletons for the proposed functions in the authentication repository which will serve as a temporary guideline to help with the development of other features. Researched alternatives as back-ups to our proposed redis implementation. 
For sprint 2 I will be looking at fleshing out the skeletons and providing their functionality. This means creating guidelines for using redis, defining the format of the JWT tokens and implement the actual user authentication functionality. 
### Johan Smit - u20502126
Tester
Created a proposed testing plan document to serve as a basis for the discussion in the Testers’ meeting. It outlines the phases that tests would be performed on code segments and provided additional information on the various testing that needed to be done.
After discussing Logging Protocols with other testers, I compiled the following document and also added it to the wiki Architecture section. This document expands and adjusts the proposed plan above, to become a formal procedure for testers to follow in assuring code works and is of good quality.
I assisted with research into various authentication techniques, how it can be     performed and what can be used to accomplish our tasks. I compiled a document to assist our authentication team and to base further research and work off of.
For sprint 2 I’ll be reviewing the tests being run and ensure that code is of high quality and problem-free, according to the laid out testing plan. I’ll log the tests accordingly and provide overall quality assurance for our feature as well as the integration with other teams and eventually end-to-end testing.

 ### Tshegofatsho Motlatle - u17066736
Developer Operations:
I had a meeting with the CI/CD team and did Research and planning for the github actions scripts that would be used to test all code before any pull request would be made to the repository.
Managing and reviewing pull requests on github to ensure that the pipeline remains intact while continuing to push code the the repository.
A meeting with other developer operations to establish operational protocol for pull requests and breakage of the pipeline.

## UI Engineer
### Component Structure Diagrams 
![Login](https://user-images.githubusercontent.com/100567494/159992040-9b1e13ec-a46a-4285-bbb4-679c92dc8d32.jpg)
![LoggedOut](https://user-images.githubusercontent.com/100567494/159992084-81dd305b-e197-4a23-8a42-8a87eb814f64.jpg)
![Register](https://user-images.githubusercontent.com/100567494/159992215-67bc3409-353e-4102-95b1-bce850f30f66.jpg)
![PostRegistration](https://user-images.githubusercontent.com/100567494/159992300-7907cb01-b0c8-4fdb-a187-322a5f73fd56.jpg)
![PostLogin](https://user-images.githubusercontent.com/100567494/159992311-681a9f94-52f7-4198-9545-b8bc6549d9a3.jpg)

