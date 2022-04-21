# Company Profile Page SRS
## Introduction
### Purpose
The purpose of the SRS is to provide a web page on the graduate portal that will display all the relevant information about a company. The web page will be accessed by students and will be edited by company officials.
### Scope
The Company Profile Page will display information about a particular company and not their respective employees. The company profile page will show contact details, a logo, a name, social media links, a website, and a list of company representatives. The page will not handle the creation of a new company; it is merely for displaying purposes. 
The page will be used by students to see the details of prospective companies that are interested in them (the students). The goal is to deploy this page to the graduate portal website and integrate it with the other features present on the website. The benefits of the page are spread across all users as the company receives the exposure and the graduates get the necessary info about various companies.
## Overall Description
### Product Perspective
The company profile page is not a standalone feature, but rather forms part of a bigger system called the “Graduates portal”. The company profile page is managed by a company representative and interacts with normal user profiles. The company profile page makes uses of database hosting features and integrates with the “Company Explore” feature to enable the wider system to have functionality to search for a specific company and then access their profile page. 
The user interface for the company profile page is designed to merge well with the other features such that the Graduates’ Portal looks like one fully functional website. The database that stores all of the information for the entire system was designed collaboratively by all of the data engineers from all of the different features. Thus, the company profile page is dependent on the wider database for the entire system.
### Product Functions
The function of the company profile page is to show other users all relevant info of a particular company. It also serves as a sort of “advertisement” for the company when they approach a graduate so as to show the graduate whether their interests align with the company or not.
The company also uses this page just to serve as exposure for the company so that graduates can contact the company directly if they choose to do so, so that they can proactively enquire about possible job opportunities.
### User Characteristics
Users that will create a company profile page will be company admins that are pre-approved to do so. Those admins will then also be able to edit these pages. It is assumed that these individuals are completely fluent in using computers and have a high level of knowledge about the company and its inner workings. 
The users that will be able to view the page includes all other users such as other company admins, registered graduates etc. These users need no knowledge about the company prior to visiting the page other than the name of the company. It is assumed that the users are relatively fluent in computer skills so that they can fully navigate and understand the company profile page.
### Constraints
Time frame is a constraint. All of the feature’s working source code needs to be completed by the 18th of April 2022. After which only fixes can be made to the code.
The technologies used are a constraint since the developer does not have full framework freedom. Angular is to be used to the UI whilst NestJS is to be used for the backend. Postgres will be the DBMS used.
### Assumptions and Dependencies
Assumptions are made that the storage feature maintains the database to current standards. The company profile page is also dependent on the database for the info displayed on the page. 
Another dependency is on the company registration feature to procure all of the needed info for the company profile page. It is assumed that the company registration feature does procure all of the information in the correct formats.
The company explore page is to be integrated with the company profile page whereby the company profile page is navigated to through the company explore page.
The company profile page is also dependent on the company representative features to procure and store all of the info of the representatives so that it can be displayed on the company profile page.
## Specific Requirements
### Functional Requirements
* R1: Company profile page shall have a detailed bio (description) of the company and the company vision.
* R2: Company profile page shall list the basic details of the company such as: address, contact details, name, website, slogan.
* R3: Company profile page shall have a picture of the company logo in a PNG or JPG format.
* R4: Company profile page shall have a banner representing the company and its values.
* R5: Company profile page shall have an editing page for as company to be able to update outdated information.
* R6: Company profile page shall only be able to be edited by a pre-approved company admin.
* R7: Company profile page shall be public to all registered students.
* R8: Company profile page shall contain social media links e.g., Twitter, Facebook, LinkedIn etc.
### Non-Functional Requirements
Architectural Patterns used would be the Client-Server pattern. Since the Graduates’ Portal will be a hosted web page that all University of Pretoria Computer Science alumni will have access to, it needs to be able to support multiple users all connected at the same time. These users should all see the same data that is stored on the database and when the data is updated on one client, it should be updated on all the other clients.

Quality Requirements:
* Reliability, the feature must be thoroughly tested to ensure that the feature works as expected by displaying all the correct information about the company.
* Extensibility, the feature must be easy to extend to provide new capabilities.
* Platform independence, the feature must be able to run on different platforms (browsers) and operating systems.
* User-friendly interface, the feature must have an easy-to-use interface that is both functional and well-integrated with the other features’ interfaces.
* Security, the feature must protect the contents of the user by not compromising their personal data or accidentally displaying data that should be kept private.

Architectural Constraints:
* The design of the company profile page is constrained by how the database is set up. Only data stored in the database can be displayed on the page. 
* The company profile page is not restricted by hardware since the page runs on the server and is only displayed to the user once all compilation of the page has been done server side.
* The page is also constrained by the POPI act in South Africa whereby information of company individuals can’t be displayed without their prior knowledge and permission.
* The UI design was constrained by the pre-decided colour scheme, fonts, styles etc. that was decided upon by the entire design team.

Acceptance Criteria:
* The company name and description must be present
* The basic company contact details need to be present
* The company page needs to have select editing functionality present
* The company representative list must be present
* The company page needs to be public to all students as soon as a company is confirmed as legitimate.

# Company Profile Page Future Updates
## Database fixes:
* The company logo needs to be stored in the database.
* The company banner needs to be stored in the database.
* The company services need to be stored in the database.
* The company website needs to be stored in the database.

## Integration updates:
* Full integration with the company explore team. When a user searches for a company and clicks the company card, the page should redirect with a GET request to /company-profile?ID=<company-id>. This could not be done since the company explore API was not functional at the time that the release branch was made.
* Full integration with the storage team. The company logo and banner need to be stored on the server for retrieval. These API retrieval function will need to be created. This could not be done as the hosting and storage team did not have the website or the database hosted by the time the release branch was made.
* Full integration with the company representatives’ team. When a user clicks on the representative on the company page, the website should redirect to the page of that representative. This was implemented however the company representatives API throws errors when trying to make the call and thus needs to be checked.

## Functionality updates:
* Editing functionality for the company bio has been implemented. Editing functionality for the other fields of the company profile page should be added to the API, UI, and Backend.
* Ability for a company admin to delete the company profile page if necessary.

