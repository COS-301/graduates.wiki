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

**Quality Requirements**
Student privacy must always be maintained
The retrievals should be quick so as to not create a speed bottleneck for the whole project.

**Architectural Requirements**
* Scalability - The feature should be able to handle large numbers of retrievals.
* Availability - The feature should be able to make retrievals whenever necessary.
* Maintainability - The feature needs to be designed in a way that allows it to continue to perform its duty in spite of changes to the APIs on either the server or university’s sides.

**Architectural Constraints**
* The University does not have an API currently that we can use to retrieve the required data, so we will need to use mock data for our current implementation.
* The feature will need to store the pdf files it retrieves with firebase, according to the storage team.

## Diagrams
### Case Diagrams
![Graduate's Personal Details drawio](https://user-images.githubusercontent.com/94800625/163277149-f86d7f31-0d4d-4c51-8af2-63d74b6d7d10.png)

![Academic Details drawio](https://user-images.githubusercontent.com/94800625/163278285-9e90b277-3a76-4558-bc1d-eff8469b6943.png)

![Qualification drawio](https://user-images.githubusercontent.com/94800625/163278316-2bf16931-537a-4ab1-97ff-f282fbb1c4e5.png)

![UP Integration drawio](https://user-images.githubusercontent.com/94800625/163278350-21e85bfc-f5cc-457e-bba9-e4c4a1082de2.png)
## API Documentation
### getStudentDetailsUP(a)
a : String that is the student number of the individual
returns: 1. studentNumber
         2. userID
         3. email
         4. contactNumber
         5. name
         6. surname
         7. course
### getAcademicRecord()
returns: 1. filesAsString
Is a stub
### getDegree()
returns: 1. filesAsString
Is a stub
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
Currently the function getStudentDetailsUP gets the data directly from the systems database. This is what should be altered to get the data from the UP API. The data returned at present should not be used for validation.
In future, when access to the UP API becomes available then the student details can be fetched directly from the UP API instead of fetching only mock data from the database. With this data that has been retrieved from the UP side, validation of the user can take place for example: a student does belong to the course that they specified when creating their account (being a CS student or an IKS student).

## Getting Academic Record
Currently the user is expected to upload their academic record manually. This is done by making a call to the storage API as they have accounted for uploading files to the database.
In future this process can be automated by getting the academic record directly from the UP API and uploading it to the database through the storage API. If this is not the case and the academic record is still expected to be uploaded manually then the retrieved one can be used to verify that the information is correct.

## Getting Degree
Similar to the academic record the user is currently expected to upload their degree manually. This is done by making a call to the storage API as they have accounted for uploading files to the database.
In future this process can be automated by getting the academic record directly from the UP API and uploading it to the database through the storage API or the blockchain if that is functional. If this is not the case and the academic record is still expected to be uploaded manually then the retrieved one can be used to verify that the information is correct.

## Suggestion for future implementation
### Validation
When a query from the service layer is handled it uses what is written in the repository layer to retrieve the information from the database. If the data from the UP API is to be used for validation purposes then the current query's may suffice to retrieve what is in the database to compare with what the UP API has returned.
### Automatic addition
Currently the API makes a call to the service layer where the query's are handled by the service layer. If the data that is being retrieved from the UP API is going to be stored automatically then commands will have to be added and handled to perform these tasks. This will be done in the service layer. 
If the degree and academic record are to be retrieved and stored automatically then it should directly call the storage API for the addition of the files to the database.
