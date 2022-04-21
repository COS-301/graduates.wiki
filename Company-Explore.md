# Description
Students will make use of this feature to browse the companies that have signup on the system. They will be able to search for a specific company or filter the companies by certain categories to be determined, e.g. industry. This feature will have its own page on the site where a feed of all the companies will be displayed as well as the search and filter options. A default feed will be displayed after opening the page that will update routinely to display newly registered companies.
## Project board link
https://github.com/COS-301/graduates/projects/10 
# Group members and roles for 2022
Project Managers, API Engineers - RR (Rina Rene) du Toit <br/>
Business Analysts, Developer Operations - RC (Robyn) Hancock <br/>
Designers - C (Charlotte) van Zyl <br/>
UI Engineers - T (Thivessh) Jhugroo <br/>
Backend/Service Engineers - IP (Isak) van der Walt, JG (Hanroe) Geyser <br/>
Data Engineers - AR (Ashleigh) Govender <br/>
Testers - KC (Cornel) Coetzee <br/>
# Requirements
## SRS Document
[SRS Document for Company Explore - Cobol.pdf](https://github.com/COS-301/graduates/files/8505866/SRS.Document.for.Company.Explore.-.Cobol.pdf)
## Functional requirements
* FR1: The system must retrieve pertinent information (e.g. Company Logo, Company Name) from the Company profile for each registered Company and display this information correctly.
* FR2: Users should be able to use the Search function to locate a specific company, or any Company/Companies that match the search criteria given by the user, and will be displayed.
* FR3: Users should be able to filter through the List of Companies displayed using the filter function. This results in only companies' whose profile matches the filter criteria will be displayed.
* FR4: The Feed for the Company explore must be dynamic, so that newly registered companies are automatically added to this feed.
* FR5: Upon opening this page, the feed will automatically display.
## Non-functional requirements
* NFR1: The feed will only contain concise information about the Companies' displayed, such as the Company Logo and Company Name, to avoid cluttering the feed.
* NFR2: The retrieval of the information from the Company profile should be fast and efficient to avoid bottlenecks and backlogs.
* NFR3: The Company Explore feed shall only display information that is publicly available from the Company profiles.
## Quality Requirements
* QR1: The feature must pass all testing requirements, including the pull request testing requirements and the compilation testing requirements created by the team tester. 
* QR2: The design of the feature must be compatible with the design of other features within the overall project.
* QR3: The feature must be implemented in such a manner that maintenance is easy to carry out.
* QR4: The feature must be user friendly.
* QR5: The feature must have a reliability of 99.99%.
* QR6: The feature must minimise the time taken to load all necessary information used.
# What is to be done by future groups
**Database:** <br/>
Students next year should update the database schema, by adding isCompany field to the User table. By adding this field, it will assist the developers in differentiating a registered Company from a registered Student. Data engineers will only need to check this field in the User table instead of checking if CompanyId is null in the User table and if StudentNumber is null and employeeStatus is false in the UserProfile table when determining if a User is a company or student.<br/>
**UI:**<br/>
Students next year should focus on improving performance by implementing caching, which will store and call the company data as you scroll down the page, rather than request all the company data at once. Students should also try to to work with other features to create a good UI flow, and an overall uniform look.
# Information regarding the feature's implementation
## Entities structure
ApiCompanyExploreEntity {<br/>
 id: string<br/>
 email: string  password: string<br/>
 passwordSalt: string  name: string;<br/>
 dateOfBirth: Date;<br/>
 companyID: string;<br/>
 created: Date;<br/>
 suspended: boolean;<br/>
 validated: boolean;<br/>
 Userprofile: ApiCompanyExploreUserprofileEntity;<br/>
}<br/>
ApiCompanyExploreUserprofileEntity{<br/>
 userId: string;<br/>
 profilePicture: string;<br/>
 bio: string;<br/>
}<br/>
ApiCompanyExploreTaggedEntity{<br/>
 UserId: string<br/>
 tag: string<br/>
 user: ApiCompanyExploreUserEntity;<br/>
}<br/>
ApiCompanyExploreUserEntity{<br/>
 id: string<br/>
 email: string<br/>
 password: string<br/>
 passwordSalt: string<br/>
 name: string;<br/>
 dateOfBirth: Date;<br/>
 companyID: string;<br/>
 created: Date;<br/>
 suspended: boolean;<br/>
 validated: boolean;<br/>
}<br/>
## API
* getCompanyById(id: string) returns ApiCompanyExploreEntity
* GetListOfCompanies() returns Array of ApiCompanyExploreEntity
* GetCompanySearchResult(company_name: string) returns Array of ApiCompanyExploreEntity
* GetCompanyTagged(inputTag: string) returns Array of ApiCompanyExploreTaggedEntity

## Design Progressions
Wireframe:
![Wireframe](https://user-images.githubusercontent.com/85834971/164538710-ceaeb3df-c347-4686-9dd3-9adad3f8687f.png)

Initial Desktop Mockups:

![desktop_first-1](https://user-images.githubusercontent.com/85834971/164192933-9cca1f20-b99a-4f7b-a6dd-5a6eca26376f.png)

Final Desktop Mockups:

![desktop_second-1](https://user-images.githubusercontent.com/85834971/164198220-779c35e5-4cdb-41fa-ac4e-ebe6b2e1987d.png)

Initial Mobile Mockups:

![159777730-98edce16-517f-46f3-bd53-95831cc18095](https://user-images.githubusercontent.com/85834971/164070396-85dab248-7144-4060-8fa7-7914ea658c64.png)

Final Mobile Mockups:

![Doc1-1](https://user-images.githubusercontent.com/85834971/164073522-e47d84a4-1932-4d94-893e-f0d0232e5412.png)

## Database

The schema relating to our feature is designed as follows:
#### 1. User
<img src="https://drive.google.com/uc?export=view&id=1kR4ckRmt-fH7pYU6wW2Lp7_VOZ_bkAkK">

#### 1. UserProfile and UserTag
<img src="https://drive.google.com/uc?export=view&id=14bZMOkKUedAYZRpo5hloPHiS3TElZQee">

The feature required the "created" attribute in the User table and a UserTag table to be created. <br/>
The created attribute in the User table records the date that the User (Company or Student) registered on the graduate portal. This information is used to display the Companies on the Company Explore page in an order relating to the date that the Company Registered. In other words, most recently registered companies appear at the top of the page. <br/>
The UserTag table was created to record the type(Web Development company, Technical Support company, Networking Company, IT Security company, Cloud Services, and Other) of Company registered. The tag is used to provide the users with the opportunity to filter their search based on company tags. <br/><br/>
Four Functions are used to obtain data from the database: <br/><br/>
// Function used when searching with id of a company<br/>
async getCompanyById(IdOfCompany: string){ <br/>
         … <br/>
}<br/><br/>
// Function used when searching with the name of a company<br/>
async getSearchResults(nameOfCompany: string){ <br/>
 	… <br/>
}<br/><br/>
// Function used to display a list of companies on the default page (Most recent companies first)<br/>
async getDefaultCompany(){<br/>
… <br/>
}<br/><br/>
// Function used to display companies based on their tags<br/>
async getTaggedCompany(inputTag: string) {<br/>
 	…<br/>
}<br/>
The above functions return an array of Companies, with their relevant information (Profile picture, name, bio), that meet the requirements. <br/>

## UI
#### Interfaces<br/>
The following interfaces are used to represent a company's data:<br/>
* Company{<br/>
> companyID : number;<br/>
name : string;<br/>
Userprofile : UserProfile;<br/>
}<br/>
* UserProfile{<br/>
> profilePicture : string;<br/>
}<br/>
#### NGXS
_All ngxs operations are located in the 'store' folder of the company-explore/feature library_<br/>
**Actions:**
* GetCompanyList
* SearchCompanyList<br/>-takes in a string as a parameter.
* FilterCompanyList<br/>-takes in a string as a parameter.<br/>
**Service:**<br/>
This is where queries to API are made.There is a query to match each action respectfully. After the query has been successfully sent to the resolver,a JSON object is returned.<br/>
**State:**
an array of Company-type is stored, and is altered depending on the request.
#### The flow of data between components
Only the company-explore component makes use of the ngxs implementation. after the company-explore component receives the companies array it passes it to the respective content-component(either mobile or desktop). Once received a *NgIf is used to pass an individual company to the card component which is used to create the company card.<br/>
The search bar and filter bar passes the selection or text via routing back to the company-explore component.the company-explore component will use to this to call the appropriate action and service.