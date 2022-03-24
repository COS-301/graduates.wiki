# Getting the Academic Record

# Getting the Degree

# Getting the students' details
***

1. ### Introduction


This documents the planning and current progress of getting student details for student profile subdivided from the UP integration feature assigned to group C#.
***
2. ### Feature


UP integration- getting student details for student profile
***
2.1. Short description


This is the temporary way of getting student details for their profile since we do not yet have access to UP API to automatically get them.
***
2.2 **Requirements**


2.2.1 Functional requirements


FR1: get student full names

FR2: get student’s academic information

FR2: let students upload their academic record



2.2.2 Non-functional requirements

NFR1: let students add bio

NFR2: enable suggested /auto fill name and emails
***

2.3 **Planning and progress**
*  While waiting for a way forward from our PR I am learning how to use NestJS for frameworks and CQRS. The student details will for now be collected through a fill in form that will be authenticated and checked for validity by the responsible team and be stored in the database.

The form will ask students to fill in their:
 
*  Full names
*  surname,
*  DOB
*  Contact numbers
*  As well as their employment status
*  And optional notable achievements
***

2.4 what to be done for sprint 2
* fully implement the student details form -test the code in all cases

### Problem & solution

We had to opt for a temporary solution which is getting student through a fill in form since automatic population requires UP permission
***

***


# Files and Folders
- The relevant files necessary will be created and linked to the rest of the project. This will be in the "upintegration" folder in the main API folder.
- The relevant calls (as was determined in 2022) will have stubs for their definitions.
- Future years need only to implement the necessary API calls and expand if necessary based on the needs they determine.
- See relevant API documentation on the wiki for more information.