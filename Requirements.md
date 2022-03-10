Welcome to the Requirements Wiki!

# Release 1.0.x

## The client wants:

* A graduates portal where students and industry come together. It is meant to be a platform that gives graduates and industry a chance to find potential talent with the intent of getting job opportunities.
* Solve for me this problem: Towards the end of the final year, when students do their COS 301 projects, industry starts scouting for talent. After the students have shown promise in the capstone projects, industry starts inviting them to interviews. These interviews always require some form of request for CV, academic record, portfolio project or anything recruiters deem necessary. I find this to be incredibly tedious, because I need to email everybody, collate the feedback and organise everything from scratch. The process is so tedious and manual. Can I please get a portal where my company can register, to get to meet you. Think of it as a "LinkedIn for Graduates" where you can have a profile that gives this information (CV, academic record etc.) upon request. Say I meet John, and he is a graduate, I just ask for/request a view of his graduates profile. He accepts my request and I get to see a nice profile that serves the same purpose as a formal CV, with all these additional requests. I would like to see: All information you would generally see on a CV. Links to Github page, portfolio project, small video about yourself? Then share your academic record (later we can integrate), golden key membership, COS 301 Project, Interests, etc.
* Notice the sensitivity of the information. Security is #1 priority.
* Eventually a blockchain degree verification like this: https://news.mit.edu/2017/mit-debuts-secure-digital-diploma-using-bitcoin-blockchain-technology-1017 would be cool.
* This is a project that is for you, by you. I hope it helps to find jobs easily. There should also be a fun "social component". Think about Alumni, etc. Perhaps graduates stories or something like that.
* I leave you with just the above, the rest is for you to come up with.

## More Technical Requirements:

* Please make use of (most of these have already been added for your convenience):
    * Angular: For client side framework (https://angular.io)
    * Angular Material: For client side component library (https://material.angular.io)
    * Angular Flex: An Angular library that implements flex layouts (https://github.com/angular/flex-layout)
    * Angular PWA: Angular PWA (https://angular.io/guide/service-worker-getting-started)
    * NGXS: For client side, global and feature state management (https://www.ngxs.io)
    * NestJS: Server-side framework (https://nestjs.com)
    * Narwhal (Nx): Mono-repo management tool. (https://nx.dev). Please take a look at: https://www.youtube.com/watch?v=2mYLe9Kp9VM&list=PLakNactNC1dH38AfqmwabvOszDmKriGco. Also follow the library conventions: https://nx.dev/structure/library-types. This means that all libraries with end with `-feature`, `-data-access`, `-ui`. Anything that needs to be shared is contained in a `shared` folder i.e. `libs/client/shared/components/navbar/feature`
    * Git Flow strategy: See (https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow)
    * Prisma: An ORM to interact with Postgres (https://www.prisma.io)
    * Postgres: Application database (https://www.google.com/search?client=safari&rls=en&q=postgres&ie=UTF-8&oe=UTF-8)
    * GraphQL: A graph-based API standard (https://graphql.org). Please follow NestJS's implementation using the code-first approach, but generate client side interfaces using the schema that is generated.
    * CQRS: Command and Query Request Segregation (https://docs.nestjs.com/recipes/cqrs). Please follow this NestJS implementation.
    * Docker: Please "Dockerise" both the client and the api. (https://www.docker.com)
* Most of these come directly from the NestJS documentation: https://docs.nestjs.com
* Make the architecture client-server and implement a layered design. This means that there are layers for:
    * UI: This is the client, and even the client has a hierarchical feature structure, with layers for services, state, shared modules, etc.
    * API: This is the GraphQL layer and determine the interface with which the client and server communicate.
    * Services: This is where the business logic lies. This will make use of NestJS + CQRS.
    * Repository: This is the database interfacing layer. This layer provides the interaction with the db.
    * DB: The application database itself.
* All documentation to be added to the Wiki: https://github.com/COS-301/graduates/wiki
* Project Boards used for planning and project management: https://github.com/COS-301/graduates/projects?type=beta
* Please make use of the micro-lib approaches for Nx: https://nx.dev/structure/library-types. The clients need to be a think runner of the configured modules. i.e. the only load shell modules.
* Please add a code-of-conduct, there are a lot of people working on this. Lets respect each other.
* For DevOps: Please follow: https://nx.dev/ci/monorepo-ci-github-actions
* Please make use of forks, this is the only way feature PRs will be accepted.

## Challenges:

* Doesn't have to be initial approach, but eventually we want students to log in with their CS account (LDAP). But find out and document how to do this.
* Industry Members log in using traditional email/password authentication.
* There has to be a GREAT user experience for both Students and Industry Members.
* Integration with UP's systems are challenging. So something like retrieval of academic record would be challenging. At first, we can just allow students to upload a PDF of their academic record they downloaded themselves. But find out and document how to do this.
* Degree verification by Blockchain is a challenge on its own. We do not expect a full implementation here, but something towards this goal of verifying the degree. Some up with something creative for this round (release 1.0.x). Nonetheless, a blockchain approach would be cool. At the very least find out and document how to do this.
* Management: Managing 160 people working on a project is no easy task. Let's delegate this responsibility. Project Owners will work with Project Managers. These Project Managers will manage their own feature teams.
* Communication: To ensure that there is clarity and good communication, use the GitHub features extensively. This include project boards, issues, discussion boards, teams etc.
* Hosting: We have not figured out hosting as of yet. We do know that we will be using a containerised approach using Docker. Please investigate options for us. Consider UP requirements such as VPNs, Firewalls, etc.

## Features: 

* Authentication (Domain: Identity) : 
    * Project Manager: Reece Stephenson
    * Featured Group: Delphi 
    * Users will sign up and the program will ensure emails and passwords are valid. If valid, the email and passwords will be salted, hashed and stored to be used for log in. Logging in, the user will use their email and password to access the graduate portal, the program will check that the email is valid and the password is correct. Users will now have a cookie stored to validate that they have permission to access the portal. Users will be logged out after inactivity after a certain period of time or if they log out themselves.

* Authorization (Domain: Identity, Role-Bases, Policy Driven):
    * Project Manager: Phumudzo Ndou
    * Featured Group: C++
        * Once a user has logged in, the user will have permission to add a profile, edit their profile and delete their profile. User will not have permission to do the above mentioned to another user's profile.If company profile wants to view a students/graduates profile, the system will check if the account is authorized to do so(if the request to view the students profile has been accepted by the student/graduate). Admin rights will be given to admin users only.

* Student Profiles (Domain: Students):
    * Project Manager: Adir Miller
    * Featured Group: Pascal
        * The Profile Page is the user's display of personal information, accessible by other users and recruiters.
This includes:
            - User's name
            - Contact information
            - Academic record
            - Qualifications
            - Interests
            - Employment Preference 
            - COS 301 Project

* Company Profiles:
    * Project Manager: Thashil Naidoo
    * Feature Group: SAS
        * The graduate portal shall allow companies to register and create a profile page. This profile page should contain the relevant information pertaining to the company namely, the company name, logo, bio, office location as well as links to their website/recruitment page. The company page will be referenced on a company representative’s personal page. Company pages shall be made public access to the graduates. Company admins shall have rights to edit the company page and update any of the information as required.

* Company Rep Profiles (Domain: Companies):
    * Project Manager: Isheanesu Joseph Dzingirai
    * Featured Group: Ada
        * Company representatives will sign up and have access to their profile where they are able to update and change the data they want on it.
The goal is to create a company representative profile that will consist of a company page view, where the representative is able to upload media, profile information, company requirements, as well as have access to registration and login.
Company representatives will also be able to access graduate profiles when in need to view a graduates information

* Notifications (Email and Push, in-app and native?):
    * Project Manager: Thabo Chesane
    * Featured Group: R
        * Notifications will be used in different aspects such as signup and email validation through the use of emails. A notifications tab where students can view posts by other student profiles.(in-app) A cv request notification for when a company requests to view the profile of the student. An upload notification to confirm the success of an upload by a user for example a document, photo or post.

* Mobile Feature (Domain: Mobility, Progressive Web App):
    * Project Manager: Andrey Omeltchenko
    * Featured Group: JavaScript
        * The mobile application feature will provide users with a pleasant user experience when interacting with the Graduates platform on a mobile device, as well as allowing users to access certain functions of the platform without requiring a constant internet connection (ie. offline activity).
The 1.0 version release will be focused on implementing the UI and basic infrastructure of the application while keeping the key principles of a Progressive Web App (PWA) in mind.
Consecutive release versions could focus on integrating the features that are not ready for a mobile release at the time of the 1.0 version release.
