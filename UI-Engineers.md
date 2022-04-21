# UI Engineers Wiki
## Student-Explore
The student-explore page consists of a few components, each performing some sort of basic functionality. Components that you will find on this page are:
* Header (Provided by the UI Kit)
* NavBar (Provided by the UI Kit)
* Filter
* Search Bar
* Student Cards
* Mobile Student Cards
* Footer (Provided by the UI Kit)
### Overview of Components
#### Mobile Student Cards
* This component was created to replace the desktop version of the Student Cards when the screen size changed to mobile dimensions
* This component was not used in this iteration of the Graduates Portal, but we are hoping that they might be useful for future iterations.
#### Student Cards
* The student cards were placed in the grid to make it easier for us to make the cards responsive
* An API was used to dynamically populate the information within each card
#### Filter Component
* This component was created using data retrieved from the API
* This component provides the functionality to filter students by a single field or multiple fields. When the filter functions execute, student cards are dynamically reloaded with the returned data from the API
#### Search Bar Component
* This component provides the functionality of retrieving a "Best-Match" list of students from the database using an API call
* Student cards would be dynamically reloaded when the search bar function executes
