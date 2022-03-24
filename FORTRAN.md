# FORTRAN Documentation

## 1. Introduction
The web application will need storage both locally and externally. Locally that would be the session storage and the latter would be server storage which will consist of a variety of the user’s uploaded files. This includes the user’s Academic Transcripts , CVs and profile photos.

A reliable database system will have to be implemented to ensure consistent data capturing and file storage.FORTRAN decided that Firebase will be the best storage solution due to its security and convenience . GraphQL will be the API  used to upload the user’s files. 

Additionally the storage feature will be integrated into numerous other features namely the student/company profiles and the company rep features. This in turn will allow students to upload their files  on the undergraduate portal and also allow the respective companies to download these files.  The UI of our storage feature as well as the backend implementation will be merged in with the above-mentioned features when fully functional.

## 2. Functional Requirements
* Storage - Feature must store all the files a user wants to upload  on a database, namely Firebase or PostgreSQL.
* Data Retrieval - Feature shall allow respective Companies wishing to view the Undergraduate's documents to have access to the files and download them easily.
* File Deletions - Feature must allow students to delete their previously uploaded files from the database.
* Admin Privileges - Certain users who will moderate this portal must have admin privileges who can upload/delete files on behalf of students and companies. This is important as some students may upload inappropriate content on the portal for example.
* Interface: 
    * Feature must contain a user-friendly interface for the user to upload their files. This includes a "file upload" button as well as a brief menu 
      to select which files to upload.
    *  Feature must contain a user-friendly interface to allow company profiles to download files from the database.
    *  Feature must contain a user-friendly interface to allow administrator profiles to moderate the database. This includes letting the admin upload 
       and delete student’s files when necessary.

## 3. Non-Functional Requirements
### 3.1.1. Quality requirements
- Security - The files uploaded must be stored securely in a database outside the reach of users who are not authorized to view such information.
- Error Handling - Feature shall provide simple and understandable feedback when a user makes an error. Such as a pop-up message when the user tries to upload an invalid file type.
- Usability - Feature must upload/download the required files within a reasonable time frame, assuming that the user has a decent internet speed.
- Reliability:
* Feature shall have near perfect reliability when performing tasks with the database, assuming the user has a stable internet connection.
* The database must be operating and available +90% of the time, a dysfunctional database will not make the student portal very usable.
Team Members & Roles (Sprint 1)

## 4.Team Members & Roles (Sprint 1)
- Project Manager - Zoe May Liebenberg
- Business Analyst - Christian Kenan Devraj
- Designer - GO Olumayowa Shoderu
- UI Engineer - GO Olumayowa Shoderu
- API Engineers - Muziwandile Ndlovu
- Backend/Service Engineers - Omolemo Mashigo
- Data Engineers - Larisa Botha
- Testers - Simphiwe Ndlovu
- Developer Operations - Lindinkosi Kunene

