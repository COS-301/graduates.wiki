# SQL Wiki Documentation

## Introduction

### Project outline
For this year, the COS 301 department has decided to start a new method of mini project assessment by giving the students a great opportunity to create something they can themselves one day use. The Graduates Portal is a website that allows CS and IT graduates of the University of
Pretoria to find, link with and communicate to prospective companies looking for qualified students and for the graduates themselves to find jobs. The project itself is a multiyear project and each final year group of subsequent students will build on that which was done by the previous year’s students. The project is made up of multiple teams each tackling a separate feature simultaneously and each
team is made up of the same nine roles. These roles communicate across feature groups so that there is cohesion and minimal confusion to execute a smooth project.

### Timeline
The project itself is 8 weeks in duration split into two phases or “sprints/splints” to allow students
the opportunity to change roles and have a different experience. By the end of the first 4 weeks, we
will demo to the project owners what we have completed. 

### Team Roles
Phase/sprint 1:
* Project Manager – Dhashin Reddy
* Business Analyst – Maryam Mohamad Al Mahdi
* Designer – Matthew Marsden
* UI Engineer – Matthew Marsden
* API Engineer – Unaizah Mahomed
* Data Engineer – Markus van Tubbergh
* Back-end/service Engineer – Emmanuel Khoza
* Testing – Jade Peche
* Dev Ops – Keelan Cross

### Feature
The feature that the SQL group is in charge of is the UI Kit for the new UP graduate’s portal. The creation of a UI kit means developing a library of general UI elements that the teams across the Graduate Portal project, that are managing any type of front-end development, can access to add onto their client-side web pages. The goal of this feature is to ensure that each team can free up their creativity to focus on their perspective unique features rather than general components, as well as to ensure a consistent design logout throughout the Graduate Portal.

The other feature teams can apply the components in the UI Kit as they see fit and can even change what they deem necessary. Our goal for the project is to design, implement and manage the UI Kit for the portal and not every single UI component that every team comes up with.

## Functional requirements

### Requirements:
* The UI kit will require/contain the following UI components:

   * Navigation bar
     * Functional requirement(s)
       * Display tabs to different webpages
       * Indicate a way to show that a mouse is currently hovering a tab

   * Header
     * Functional requirement(s)
       * Display introductory content (e.g. logo)
       * Display any navigational aids

   * Footer
     * Functional requirement(s)
       * Display links to webpages
       * Display any copyright data

    * Buttons
      * Functional requirement(s)
        * Clickable
        * Display a possible action name
        * Deliver an event once clicked on

    * Dropdown menu
      * Functional requirement(s)
        * Clickable
        * Display a list of options
        * The items on the list once clicked should lead to either new webpages o non-functional requirementsr an event.

   * Cards
     * Functional requirement(s))
       * Display a descriptive image related to its purpose
       * Provide any necessary text to further describe its purpose
       * Clickable
       * Indicate a way to show that a mouse is currently hovering over it
       * Once clicked an event/action should be delivered.

    * Tabs
      * Functional requirement(s)
       * Clickable
       * Lead to different webpages once clicked
       * Display a descriptive name of a webpage it will lead to once clicked

   * Notifications
     * Functional requirement(s)
       * Clickable
       * Display a number symbolizing the number of unread notifications
       * Once clicked must lead to a webpage where the unread notifications are situated. 

### Use case diagram
![Screenshot from 2022-03-24 15-45-28](https://user-images.githubusercontent.com/100767058/159931359-386e42da-b992-4ae8-a86a-24a8ec5f54db.png)

#  Non-Functional Requirements
### Quality requirements
  * The UI kit will be lightweight, considering it will only contain a few general UI elements. The fact that the UI kit is lightweight 
    makes it easier to manage, ensuring that it will perform fast and reliably.
 * The UI kit will be easily integrable and accessible. The kit will be a single file of code that will be uploaded into the developer's 
   branch once released. Once each team updates their branch after the release of the UI kit, they will have to access the library and be 
   able to use it as needed. Access is achieved by simply including the file.



