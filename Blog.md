Introduction
------------
The feature we are developing for the graduate's website is a blog that will allow the University of Pretoria’s (UP) administration to publish information about the graduates, such as articles, information about the capstone project, demo day, marketing material etc. The goal of this feature is to provide a centralized source of information, about the university’s graduates, to encourage potential employers to employ UP graduates.

### Functional Requirements
* FR1: Only admin can post and edit blogs. Must be viewable to anyone.
* FR2: There should be an option to upload either a visual (pictures and videos) or textual story (with formatting-font, size, colour, bold, italics 
        etc.). Also allow links to websites.
* FR3: Blog will have its own page on the website, with a separate page for admin (UP staff only) and one for viewing (general users).
* FR4: The users should be able to comment and react to blogs. Previous blog posts should be viewable.
* FR5: Content should be provided via an API as a “headless” content management system.

### Non-Functional Requirements
* NFR1: When UP staff log in, they can access the blog page as admins and edit it and delete comments too. General users will not have access to this, 
        they can only view the blog page.
* NFR2: Blogs can be sorted starting with the most recently uploaded. Scroll to see previous blog posts.
* NFR3: A user should be able to see when another blog was last posted more specifically the time and date.

Database
--------
Introduction
This document describes the database used to store the content of the blog feature. This is an updated version of the document from sprint 1. This document contains the changes made during sprint 2.

Database relations for the blog: 
![image](https://user-images.githubusercontent.com/93875648/163806911-fe960354-c105-4df4-9d2e-390417c416da.png)


**User Table**
Field Name	Description	Datatype
user_id	Primary key to identify each user	String(cuid)


**blog Table**
Description: 
Stores the data of blog posts.
Description of fields:
Field Name	Description	Datatype
blog_id	Primary key. Unique ID to intentify the blog post	String (cuid)
user_id	Foreign key from user table. Unique ID to identify the author of the post	String
title	The post title to be displayed when viewing	String
content	The post data	String?
date	Stores the date and time at which the blog post was created	DateTime
archived	Indicates whether the post has been archived. Only non-archived blog posts are displayed	Boolean


**blog_comment Table**
Description: 
Stores the data of comments made on blog posts.
Description of fields:
Field Name	Description	Datatype
comment_id	Primary Key. Unique ID to identify the comment	String (cuid)
blog_id	Foreign key from blog table. Used to identify which blog the comment is posted on	String
user_id	Foreign key from user table. Used to identify which user posted the comment	String
content	The comment data	String
date	Stores the date and time at which the comment was created	DateTime

**blog_media Table**
Description: 
Stores information regarding the media used in blog posts.
Description of fields:
Field Name	Description	Datatype
blog_id	Partial Key. Foreign key from blog table. Used to identify which blog the media is used on	String
media	Partial Key. Identifies the filename of the media	String

**Permissions:**
Types of users:
Admin
Student
Company

**User Permissions:**
All permissions will not be accessible by all users. Specific users will be given different permissions. Any user will be allowed to view and comment on any blog post.

**Admin permissions:**
POST_BLOG_ADMIN: to put a blog post to the blog page. 
EDIT_BLOG_ADMIN: to edit a blog post on the blog page.
REMOVE_BLOG_ADMIN: to remove a blog post from the blog page
Only admins will be allowed to post, edit, and remove a blog.


**Student and Company Permissions:**
Both students and companies will however be allowed to comment on any blog. No specific permissions are required for this. Comments will be limited to text. They will not be limited to the number of comments they can post. They however will not be allowed to post, edit, or remove a blog post.

**Future features:**
Tags could be added to each blog post.
They could be a way for students or companies to post a blog, but it should first be checked by admin/UP staff before being made public. If they approve it, then it goes live otherwise it is removed.

**Description of Code:**
api/blog/api/shared/entities/data-access/src/lib :
•	api-blog-entity.entity.ts : We define the blog as an object type. All the blog fields are also added. We also add the field for the BlogMedia and BlogComments that are related to that blog
•	api-blog-comment-entity.entity.ts : We define the blogComment as an object type. All the blogComment fields are also added. We also add the blogComment foreign key which is the blogid. This allows each comment to be linked to a blog
•	api-blog-media-entity.entity.ts : We define the blogMedia as an object type. All the blogMedia fields are also added. We also add the blogMedia foreign key which is the blogid.

The data-access files were also generated. This is where the api and related files are stored.

schema.prisma
This is where the schema for each table is stored. Tables are linked with each other through foreign keys. The blog table has the user_id as a foreign key so that it links to the user table This allows us to see which user uploaded a specific blog. BlogComment has blog_id and user_id as foreign keys so that each comment can be linked to a specific blog and linked to which user posted that comment. BlogMedia has blog_id as a foreign key so that each media can be linked to the blog that its found on



Service/Backend
--------
Here goes the backend information

API
---

### Endpoints
|Function Call | Passed Values | Expected Result| 
|:---|:--:|---:|
| AllBlogs |  | Blog[]
| BlogById  | blogId : String  | Blog |
| createBlog  | title : String<br/>content : String<br/>userId : String<br/>date : Date  | status  : String

Here goes information about API

User Interface (UI)
---

### Design

Designs and description of designs here

### UI Implementation

Description of the implementation of UI. Mention framework and how api calls are made/used




