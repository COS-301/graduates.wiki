# Welcome to the Architecture Wiki!

## Table Of Contents
1. [Project Layout](#Test-Heading)
    - 1.1 [High Level Overview](#high-level-overview)
    - 1.2 [Apps](#apps)
    - 1.3 [Libs](#libs)
    - 1.4 [Prisma](#prisma)
    - 1.5 [Tools](#tools)
2. [Design Architecture](#design-architecture)
3. [UI Architecture](#ui-architecture)
4. [Service Architecture](#service-architecture)
    - 4.1 [NestJS CQRS](#nestjs-cqrs)
        - 4.1.1 [Commands](#commands)
        - 4.1.2 [Events](#events)
        - 4.1.3 [Queries](#queries)
        - 4.1.2 [Putting it all together](#putting-it-all-together)
    - 4.2 [File Structure](#file-structure)
5. [Data Architecture](#data-architecture)
6. [API Architecture](#api-architecture)
7. [DevOps Architecture](#devops-architecture)
8. [Testing Architecture](#testing-architecture)

## Project Layout
### High Level Overview
There are four top level folders where most of the application development will take place.
 
### Nx Structure approach
We will be using the micro libs approach, meaning our library types would fall under feature/data-access/UI/util categories which will be further explained below, but if more information is need you can access it at: https://nx.dev/structure/library-types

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
The Apps folder will be responsible for any dependency configuration and library linking needed by the application. It should not contain any code relating to any services or business logic.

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
The libs folder will contain the controllers, services and utilities used by the application.

The libs folder will have the following structure:
Note for team, it is important we enforce this structure well, and also maybe communicate this to other teams to reduce confusion and rework if work is being done in the wrong directories. If we can enforce this from the start we will have a solid base structure.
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
│               ├── feature-name
│                   ├── api
│                       ├── feature
│                           ├── src
│                               ├── lib
│                                   ├── feature-name.spec.ts // Feature related testing
│                                   ├── feature-name.controller.ts // Feature related API endpoints go here
│                                   ├── feature-name.module.ts // Used to import controller and export library
│                       ├── shared // For libraries that might be reused by other developers (can go on any level that you feel makes sense)
│           ├── repository // Repositories for database data 
│               ├── data-access
│                   ├── src
│                       ├── lib
│                           ├── data-access.spec.ts // Data access related testing
│                           ├── data-access.ts // Data access logic goes here
│               ├── shared // For libraries that might be reused by other developers
│           ├── services // Responsible for data access and retrieval, also responsible for business logic 
│               ├── feature
│                   ├── src
│                       ├── lib // Service Architecture File Structure Section
│                           ├── commands
│                           ├── queries
│                           ├── events
│                           ├── models
│                           ├── interfaces
│                           ├── name.service.ts // Responsible for executing the Commands and Queries
│               ├── shared // For libraries that might be reused by other developers
│   ├── client
│       ├── section-within-application
│           ├── feature-related-to-section // Indicate feature name
│               ├── src
│                   ├── lib
│                       ├── feature.component.scss
│                       ├── feature.component.spec.ts
│                       ├── feature.component.ts
│                       ├── feature.component.html
│                       ├── feature.module.ts
│                       ├── feature-routing.module.ts
```

### Working in Shared Directories
Shared libraries should contain who owns that code. It is the owners of the code's responsibility to maintain and make their service available under the shared libs for others to make use of it. 

### Prisma
The Prisma folder will be responsible for the configurations and structure relating to the database. It contains the relevant database schemas.

The prisma folder will have the following structure:

```
├── prisma
│   ├── migrations
│       ├── 20220227164227_initial_user_entity
│           ├── migration.sql //Contains code that functions as client-side delegate layers to server tier APIs.     
|	├── 20220311085616_adding_test_entity
│           ├── migration.sql //Contains code that functions as client-side delegate layers to server tier APIs.
```

### Tools
The Tools folder will contain generation and other utility scripts.

The tools folder will have the following structure:

```
├── tools
│   ├── generators
│   ├── scripts 
│       ├── //Contains client and api libs
```

## Design Architecture

## UI Architecture

## Service Architecture
The service layer for this project is where all the relevant business logic will live and will also be responsible for bridging the gap between the controllers(API) level and the database repositories. This layer will follow the **CQRS** pattern, also known as the Command and Query Responsibility Segregation pattern. The main goal of this pattern is to separate read and update operations on some data store, in the context of our application this will be our database. The read operations on the data store will be represented by queries and the update operations will be represented as commands. Queries are responsible for generating so called DTO entities, also known as Data Transfer Objects. To make these queries and commands more reactive these will then be used in the context of events.

### NestJS CQRS
The NestJS framework provides a module to aid in the implementation of this pattern. This is module allows us to create commands and queries which can then be dispatched from the services layer or directly from the controllers if needed. 

#### Commands
Each action to be performed by the system is captured in a command. A command will then in turn be consumed by a command handler which is responsible for executing the command. To create a command we need the following:

1. Command - Capture the data that will be extracted when the command is dispatched. (has a 1-1 relationship with a command handler)
2. Command Handler - This is where the logic will live when handling the specific command. (has a 1-1 relationship with a command)
3. Controller/Service - Responsible for dispatching the command.

This will be illustrated at the hand of an example:
Our command will be a create user command, which will cause a new item to be added to our users repository. 

```typescript
/*
users.service.ts
*/
@Injectable()
export class UsersService {
  constructor(private commandBus: CommandBus) {} // Constructor takes the command bus(responsible for consuming commands)

  async createUser(userDto: UserDto) {
    return this.commandBus.execute(
      new CreateUserCommand(userDto.name, userDto.email, userDto.password)
    );
  }
}
```
The above service will dispatch a createUserCommand when called. Let's take a look at how the command looks:

```typescript
/*
create-user.command.ts
*/
export class CreateUserCommand {
  constructor(
    public readonly userName: string,
    public readonly userEmail: string,
    public readonly userPassword: string
  ) {}
}
```
The **Command Bus** was said to execute a command, the execution is delegated to a **Command Handler**. So now we need to write a command handler for our Create User Command which is where the actual data manipulation will happen.

```typescript
/*
create-user.handler.ts
*/
@CommandHandler(CreateUserCommand)
export class CreateUserHandler implements ICommandHandler<CreateUserCommand> {
  constructor(private repository: UserRepository) {} 

  async execute(command: CreateUserCommand) : Promise<User> {
    // Destruct data from command object
    const { userName, userEmail, userPassword } = command; 
    
    // Create new user object from User model
    const user = new User();
    user.name = userName;
    user.email = userEmail;
    user.password = userPassword;
    
    return this.repository.save(user);
  }
}
``` 
The decorator at the top of the file(@CommandHandler) tells NestJS that this handler is available to execute any create user commands. We use the user repository to insert our new user. 

Furthermore we might need to react to any changes caused by commands so this is where we introduce events.

#### Events
Events allow us to make our application more reactive, by *reacting* to changes. Much like how commands are dispatched by the service layer or sometimes even the controllers layer, events are dispatched by either Models or the EventBus. To continue using our above example for commands, we already have the User model available to us. In order for a model to dispatch an event, it needs to inherit from the _AggregateRoot_ class. 

```typescript
/*
user.model.ts || user.entity.ts
*/
export class User extends AggregateRoot {
  constructor() {
    super();
  }
}
```
Now that our User model has been setup to work with events, it is now possible for our command to emit an event. To create an event we need the following:

1. **Event Class** - Holds our data that we want to extract when handling the event (has a 1-1 relationship with an event handler)
2. **Event Handler Class** - This is where the logic will live when handling the specific event. (has a 1-1 relationship with an event)
3. **Event Publisher || Model** - Something that will dispatch the events, this is usually done in the model class, but can be manually executed by the EventBus class. (1-n relationship with events)

We want to emit a createUser event so we can react to that event and send the user an email welcoming them to our imaginary application. To allow for this we will make some modifications to our CreateUserHandler.

```typescript
/*
create-user.handler.ts
*/
@CommandHandler(CreateUserCommand)
export class CreateUserHandler implements ICommandHandler<CreateUserCommand> {
  constructor(
     private repository: UserRepository,
     private publisher: EventPublisher
   ) {} 

  async execute(command: CreateUserCommand) : Promise<User> {
    // Destruct data from command object
    const { userName, userEmail, userPassword } = command; 
    
    // Link our User Model type with the EventPublisher to allow for it to respond to the user events
    const UserModel = this.publisher.mergeObjectContext(
        await this.repository.save(User); 
    );

    // Create new user using the type reference returned by merging the EventPublisher and User type
    const user = new UserModel();    
    user.name = userName;
    user.email = userEmail;
    user.password = userPassword;
    
    // Link create user event with the object 
    user.apply(new CreateUserEvent(user.name, user.email));
    
    // Commit the event, will publish all registered events
    user.commit();
    
    return user;
  }
}
```
Now we need to create an actual Create User Event to capture our user data such as their name and email.

```typescript
/*
create-user.event.ts
*/
export class CreateUserEvent {
  constructor(
    public readonly userName: string,
    public readonly userEmail: string,
  ) {}
}
```

Now we need to add the logic to handle the event:
```typescript
/*
create-user-event.handler.ts
*/

@EventsHandler(CreateUserEvent)
export class CreateUserEventHandler
  implements IEventHandler<CreateUserEvent> {
  handle(event: CreateUserEvent) {
    const { userName, userEmail } = event;
    sendWelcomeEmail(userName, userEmail);
  }
}
```

This should make it clear of how to implement a reactive system using the NestJS event system.

#### Queries
Queries will be used when data needs to read from the data store. Queries follow a similar architecture to **Commands** and **Events**.

To create a query we need the following:

1. Query - Capture the data that will be extracted when the query is dispatched. (has a 1-1 relationship with a command handler)
2. Query Handler - This is where the logic will live when handling the specific query. (has a 1-1 relationship with a command)
3. Controller/Service - Responsible for dispatching the query.

This will be illustrated using an example, where we will implement a query to get a user by their email from our data store.

```typescript
/*
get-user.query.ts
*/
export class GetUserByEmailQuery {
    constructor(
      public readonly userEmail
    ) {}
}
```

```typescript
/*
get-user-by-email.handler.ts
*/

@QueryHandler(GetUserByEmailQuery)
export class GetUserByEmailHandler implements IQueryHandler<GetUserByEmailQuery> {
  constructor(private readonly repository: UserRepository) {}

  async execute(query: GetUserByEmailQuery) {
    const { userEmail } = query;
    return this.repository.find(userEmail);
  }
}
```
This now allows us to call this query in the service/controller level.

#### Putting it all together
Now all of these different commands, queries and events need to be registered in a module file so NestJS can construct its dependency graph.

```typescript
/*
registration.module.ts // Responsible for user login and signup
*/

// ...other imports
import { CommandHandlers } from './commands/handlers'; // For our commands
import { EventHandlers } from './events/handlers'; // For our events
import { QueryHandlers } from './queries/handlers'; // For our queries

@Module({
  imports: [CqrsModule],
  controllers: [RegistrationController],
  providers: [
    UserRegistrationService,
    UserRepository,
    ...CommandHandlers,
    ...EventHandlers,
    ...QueryHandlers,
  ],
})
export class RegistrationModule {}
```
This is where we register our command, query and event handlers and bundle them in to a module for organisation.

These functions can now be called from the controller layer:
```typescript
/*
registration.controller.ts
*/

@Controller('registration')
export class RegistrationController {
  constructor(
    private userRegistrationService: UserRegistrationService
  ) {}

  @Post('/signup')
  async createNewUser(@Body() dto: NewUserDto) {
    return this.userRegistrationService.createUser(dto);
  }

  @Get('/user/:email')
  async findUserByEmail(@Param('email') email: string): Promise<User> {
    return this.userRegistrationService.getUserByEmail(email);
  }
}
```

This is the service layer which will fire the commands and queries to the handlers.
```typescript
/*
user-registration.service.ts
*/

@Injectable()
export class UserRegistration {
  constructor(
     private readonly commandBus: CommandBus,
     private readonly queryBus: queryBus
   ) {}

  async createUser(dto: NewUserDto) {
    return this.commandBus.execute(
      new CreateUserCommand(dto.userName, dto.userEmail, dto.userPassword)
    );
  }

  async getUserByEmail(email: string) {
    return this.queryBus.execute(
      new GetUserByEmailQuery(email)
    );
  }
}

```

### File Structure
Each service layer file will have three directories for each of the CQRS pattern participants.

```
├── lib
│   ├── commands
│       ├── handlers // Contains the command handlers
│       ├── impl // Contains the command objects 
│   ├── queries
│       ├── handlers // Contains the query handlers
│       ├── impl // Contains the query objects 
│   ├── events 
│       ├── handlers // Contains the event handlers
│       ├── impl // Contains the event objects 
│   ├── models // Used for events, will inherit from the Aggregate Root class
│   ├── interfaces // Contains DTO entities if necessary 
```
These services will then be called by the controller layer, the controller layer will directly interact with the commands and queries which will then be executed by the api endpoint function.

## Data Architecture

## API Architecture

## DevOps Architecture

### Guide for Github actions
https://nx.dev/ci/monorepo-ci-github-actions


## Testing Architecture
