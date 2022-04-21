# Documentation
***
## Introduction
This feature will be responsible for the sharing of information between the graduate portal and the UP website. It shall retrieve the academic records of students for use by the authentication team. This feature will also facilitate any other communication that needs to take place between the portal and UP, such as student details, etc. Lastly, once blockchain integration has occurred, this feature will retrieve the degrees from UP to be accessible through the portal.
## System Functional Requirements
### Functional Requirements
1. This feature shall get a students' name and details automatically.
2. This feature shall get a student's academic record automatically.
3. This feature shall get a student's degree automatically.
### Non-Functional Requirements
1. This feature shall maintain student privacy when retrieving data from UP.
2. This feature shall ask for a student's consent before retrieving data.
## Diagrams
### Case Diagrams
![Graduate's Personal Details drawio](https://user-images.githubusercontent.com/94800625/163277149-f86d7f31-0d4d-4c51-8af2-63d74b6d7d10.png)

![Academic Details drawio](https://user-images.githubusercontent.com/94800625/163278285-9e90b277-3a76-4558-bc1d-eff8469b6943.png)

![Qualification drawio](https://user-images.githubusercontent.com/94800625/163278316-2bf16931-537a-4ab1-97ff-f282fbb1c4e5.png)

![UP Integration drawio](https://user-images.githubusercontent.com/94800625/163278350-21e85bfc-f5cc-457e-bba9-e4c4a1082de2.png)
## Function and API Documentation
## Database Structure
This feature does automatically what other features allow the user to do manually, and so it is important that the data is stored in the same place. This means that this feature will use the storage and student details features' databases. This is to allow for the data retrieved automatically to still accessible to their features.
## Acceptance Criteria
The feature must get the student's personal details such as names and contact details automatically, it must also get the student's academic record and degree and all of that info must be done automatically. And at the same time get the students' consent also maintaining students' privacy. 

## Testing

# Roles for Sprint 2
***
## James Butler - u20437863 - Project Manager
My role for this sprint is organizing my team such that our mock feature is completed by the deadline. I am coordinating with the other PMs to integrate our feature and querying the other teams on behalf of my team. I am also assisting the BA with getting the documentation complete and finishing the plans for future teams to implement.
## 

# Plans for future implementation
***
## Getting the Student Details
In future, when access to the UP API becomes available then the student details can be fetched directly from the UP API instead of fetching only mock data from the database. 

If a UP API becomes available in the future, then it may be possible to get this data from there. This data is sensitive so it may be a challenge to get permission to use the API. Some data can also be collected by parsing through their academic record, however, this would require a pdf with rich text and not an image.
## Verifying if Student is an IT Student
This can be done via parsing the student's academic record. This component may fall under the responsibility of the Authentication team though.
## Getting Academic Record
To get the academic record automatically, a UP API would need to be queried. This again may be challenging due to the sensitive nature of the data, and may require the course managers to negotiate with the UP tech team.
## Getting Degree
This is a similar process to getting the UP academic record, and will face similar challenges, however, it is a more critical document to the functioning of the system.