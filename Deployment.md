# Deployment Documentation
## 1. Introduction
This feature is about making sure and taking responsibility for the overall hosting of the application, choosing the suitable platform for hosting and working closely with the DevOps team for continuous deployments from development, staging to production. Document delivery process and manage the environments (development, QA and staging). After conducting in-depth research we have decided upon using AWS (Amazon web services) as our hosting platform. This decision was based on various factors from pricing, free trial length, to which features are available for a free version. AWS has the best features available for use in their free tier as well as offer substantial hosting time, whereas other platforms would only offer a week for example.

Since the project will be dockerised and hosted as such we needed to look into various features for AWS. The first thought would be to run a VPS (Virtual Private Server), however, our main concern for this would be the processing power would not be strong enough to be able to run numerous docker containers (for the various servers such as postgress, Prisma and the API) as well as have a second collection of containers for a testing environment as well.

The current decision is to use AWS _ECS_ (Elastic Container Service) paired with _CodeDeply_ to run the containers on independent instances as well as try and automate docker deployment. Access to the made docker containers has been granted to us now the next phase is testing and doing further into _ECS_ to see if it meets our requirements.


## 2. Requirements  

 ### Functional requirements:
  * Be able to host all technologies and systems required to deliver
  * Set up the different environments for testing as well as final delivery
  * Make sure UP integrations work on the hosting platform

 ### Non-functional requirements:
  * Ensure enough storage space to accommodate for media and userbase
  * Allow room for scalability

 ### Acceptance criteria
  * The website can be accessed and used as per expected
  * All features implemented work and are accessible
  * Testing environment is accessible and useable by all teams for development
 ## 3. Components/services

