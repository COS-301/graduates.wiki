# Welcome to the Architecture Wiki!

## Table Of Contents
1. [Project Layout](#Test-Heading)
    - 1.1 [High Level Overview](#high-level-overview)
    - 1.2 [Apps](#apps)
    - 1.3 [Libs](#libs)
    - 1.4 [Prisma](#prisma)
    - 1.5 [Tools](#tools)

## Project Layout
### High Level Overview
There are four top level folders where most of the application development will take place.
 
1. **Apps**
    - Should configure any dependencies and are responsible for linking libraries.
    - This folder should not contain any components, services, controller or 
      any other backend logic.
2. **Libs**
    - Will contain components, services, controllers and other utilities.
3. **Prisma**
    - Configurations relating to the database and contains the relevant database schemas.
4. **Tools**
    - Contains generation and other utility scripts.

### Apps
As mentioned before in the high level overview, the Apps folder will be responsible for any dependency configuration and library linking needed by the application. It should not contain any code relating to any services or business logic.

The apps folder will have the following structure:

```
├── apps
│   ├── api 
│       ├── src
│           ├── app
|               ├── app.module.ts // API related features will be imported here
│           ├── assets
│           ├── environments
│   ├── client 
│       ├── src
│           ├── app
|               ├── app.module.ts // Client related features will be imported here
│           ├── assets
│           ├── environments
│   ├── client-e2e // end-to-end testing
```

### Libs
As mentioned before in the high level overview, the libs folder will contain the controllers, services and utilities used by the application.

The libs folder will have the following structure:
Note for team, it is important we enforce this structure well, and also maybe communicate this to other teams to reduce confusion and rework if work is being done in the wrong directories. If we can enforce this from the start we will have a solid base structure
```
├── libs
│   ├── api 
│       ├── shell
│           ├── src
│               ├── feature
│                   ├── lib
│                       ├── api-shell-feature.module.ts // Used to export feature libraries, which will be accessed by files in the apps folder
│       ├── example-section // Section within the application ex. Registration which encapsulated both Login and Signup Features
│           ├── api 
│               ├── feature-related-to-section
│                   ├── lib
│                       ├── feature-name.spec.ts // Feature related testing
│                       ├── feature-name.controller.ts // Feature related API endpoints go here
│                       ├── feature-name.module.ts // Used to import controller and export library
│               ├── shared // For libraries that might be reused by other developers
│           ├── repository // Repositories for database data 
│               ├── data-access-for-feature-related-to-section
│                   ├── lib
│                       ├── src
│                           ├── data-access.spec.ts // Data access related testing
│                           ├── data-access.ts // Data access logic goes here
│               ├── shared // For libraries that might be reused by other developers
│           ├── services // Responsible for data access and retrieval, also responsible for business logic 
│               ├── service-for-feature-related-to-section
│                   ├── lib
│                       ├── src
│                           ├── service-feature.spec.ts // Service related testing
│                           ├── service-feature.ts // Service logic goes here
│               ├── shared // For libraries that might be reused by other developers
│   ├── client 
```

