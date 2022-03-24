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
