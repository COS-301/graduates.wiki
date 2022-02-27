Welcome to the Requirements Wiki!

# The client wants:

* A graduates portal where students and industry come together. It is meant to be a platform that gives graduates and industry a chance to find potential talent with the intent of getting job opportunities.
* Solve for me this problem: Towards the end of the final year, when students do their COS 301 projects, industry starts scouting for talent. After the students have shown promise in the capstone projects, industry starts inviting them to interviews. These interviews always require some form of request for CV, academic record, portfolio project or anything recruiters deem necessary. I find this to be incredibly tedious, because I need to email everybody, collate the feedback and organise everything from scratch. The process is so tedious and manual. Can I please get a portal where my company can register, to get to meet you. Think of it as a "LinkedIn for Graduates" where you can have a profile that gives this information (CV, academic record etc.) upon request. Say I meet John, and he is a graduate, I just ask for/request a view of his graduates profile. He accepts my request and I get to see a nice profile that serves the same purpose as a formal CV, with all these additional requests. I would like to see: All information you would generally see on a CV. Links to Github page, portfolio project, small video about yourself? Then share your academic record (later we can integrate), golden key membership, COS 301 Project, Interests, etc.
* Notice the sensitivity of the information. Security is #1 priority.
* Eventually a blockchain degree verification like this: https://news.mit.edu/2017/mit-debuts-secure-digital-diploma-using-bitcoin-blockchain-technology-1017 would be cool.
* This is a project that is for you, by you. I hope it helps to find jobs easily. There should also be a fun "social component". Think about Alumni, etc. Perhaps graduates stories or something like that.
* I leave you with just the above, the rest is for you to come up with.

# More Technical Requirements:

* Please make use of (most of these have already been added for your convenience):
    * Angular: For client side framework (https://angular.io)
    * Angular Material: For client side component library (https://material.angular.io)
    * Angular Flex: An Angular library that implements flex layouts (https://github.com/angular/flex-layout)
    * Angular PWA: Angular PWA (https://angular.io/guide/service-worker-getting-started)
    * NGXS: For client side, global and feature state management (https://www.ngxs.io)
    * NestJS: Server-side framework (https://nestjs.com)
    * Narwhal (Nx): Mono-repo management tool. (https://nx.dev)
    * Git Flow strategy: See (https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow)
    * Prisma: An ORM to interact with Postgres (https://www.prisma.io)
    * Postgres: Application database (https://www.google.com/search?client=safari&rls=en&q=postgres&ie=UTF-8&oe=UTF-8)
    * GraphQL: A graph-based API standard (https://graphql.org). Please follow NestJS's implementation using the code-first approach, but generate client side interfaces using the schema that is generated.
    * CQRS: Command and Query Request Segregation (https://docs.nestjs.com/recipes/cqrs). Please follow this NestJS implementation.
* Most of these come directly from the NestJS documentation: https://docs.nestjs.com
* Make the architecture client-server and implement a layered design. This means that there are layers for:
    * UI: This is the client, and even the client has a hierarchical feature structure, with layers for services, state, shared modules, etc.
    * API: This is the GraphQL layer and determine the interface with which the client and server communicate.
    * Services: This is where the business logic lies. This will make use of NestJS + CQRS.
    * Repository: This is the database interfacing layer. This layer provides the interaction with the db.
    * DB: The application database itself.
* All documentation to be added to the Wiki: https://github.com/COS-301/graduates/wiki
* Project Boards used for planning and project management: https://github.com/COS-301/graduates/projects?type=beta