# Release Date: April 9th 2024

| Name | Title | GitHub Id | Desc |
| :- | :- | :- | :- |
|<p>Simon</p>|CSS Wizard|[swermie1](https://github.com/swermie1)|Project Lead. Led meetings, planned sprints, and prepared wiki documentation. Handled work for Homepage core feature.|
|<p>Om</p>|Azure Astronaut|[Om Sevak](https://github.com/Om-Sevak)|Infrastructure Specialist. Managed repos and web-based architecture. Handled work for Authentication core feature.|
|<p>Eyal</p>|Full Stack Ninja|[EyalZingerman](https://github.com/Eyal-Zin)|Full Stack Technician. Worked on developing MERN stack and related tests. Handled work for Events and Posts core feature.|
|<p>Meshvi</p>|MERN Maestro|[meshvii](https://github.com/meshvii) |Business manager. Created presentations and documents. Handled work for Club page core feature.|
|<p>Itay</p>|Docker Dude|[nudeli](https://github.com/nudeli)|DevOps Engineer. Worked on GitHub actions and docker workflows. Handled work for setting up databases and DevOps routines.|

## Overview
ClubHub is a comprehensive online tool that is meant to be the main place where University of Manitoba students can meet people that share the same interests as them. The site is meant to make it easier to find clubs and join them. It also has tools for making and running new clubs.

Few differences arose from the original proposal to the finished product. One minor change is the choice to not have exec club members listed for clubs and a larger change involved our authentication flow to allow not logged in users to access different features. An added feature was Posts and Posters for clubs, harnessing an already common place communication method in our design.
## Git Link
<https://github.com/Om-Sevak/ClubHub> 
## Docker Link
Docker hub server image repository: <https://hub.docker.com/repository/docker/nudeli/clubhub-server/general>

Docker hub client image repository: <https://hub.docker.com/repository/docker/nudeli/clubhub-client/general>

Instructions for running image:

1) Pull both the images: 
   1. Server: `docker pull nudeli/clubhub-server `
   1. Client: `docker pull nudeli/clubhub-client:latest `
1) Run both containers: 
   1. Server: `docker run -p 5000:5000 nudeli/clubhub-server `
   1. Client: `docker run -p 3000:3000 nudeli/clubhub-client `
1) Access the app on <http://localhost:3000/>
## Sprint Structure
### Sprint 1: 
<https://github.com/Om-Sevak/ClubHub/milestone/1> 

- Primarily Planning Stage. See: 
  - <https://github.com/Om-Sevak/ClubHub/wiki> 
  - <https://github.com/Om-Sevak/ClubHub/wiki/Our-Git-Project-Use-Guide>
  - <https://github.com/Om-Sevak/ClubHub/wiki/Roadmap>
  - <https://github.com/Om-Sevak/ClubHub/wiki/System-Architecture> 
### Sprint 2:
<https://github.com/Om-Sevak/ClubHub/milestone/2> 

1) Core Feature 1: [Login as guest/user or admin](https://github.com/Om-Sevak/ClubHub/issues/3)
1) Core Feature 2: [Create a page for each club, including calendar and general info](https://github.com/Om-Sevak/ClubHub/issues/1)
1) Core Feature 5: [Concurrency Validation](https://github.com/Om-Sevak/ClubHub/issues/7)

User Stories

- [As user, be able to view the homepage feed with posts of clubs I follow](https://github.com/Om-Sevak/ClubHub/issues/14)
- [As admin, be able to view and edit club members](https://github.com/Om-Sevak/ClubHub/issues/13) [User Story](https://github.com/Om-Sevak/ClubHub/issues?q=is%3Aissue+is%3Aclosed+label%3A%22User+Story%22)
- [As an Admin, be able to edit club information](https://github.com/Om-Sevak/ClubHub/issues/12)
- [As admin, be able to create club events](https://github.com/Om-Sevak/ClubHub/issues/11)
- [As user, be able to create a club](https://github.com/Om-Sevak/ClubHub/issues/10)
- [As user, be able to search for clubs and join them](https://github.com/Om-Sevak/ClubHub/issues/9) 
- [View club events and general information on club page](https://github.com/Om-Sevak/ClubHub/issues/6)

### Sprint 3:
<https://github.com/Om-Sevak/ClubHub/milestone/3> 

1) Core Feature 3: [Find clubs based off interests](https://github.com/Om-Sevak/ClubHub/issues/5)
1) Core Feature 4: [Create a home feed, that shows off the club feed](https://github.com/Om-Sevak/ClubHub/issues/4)

User Stories:

- [As user, get club recommendations based off interests](https://github.com/Om-Sevak/ClubHub/issues/20)
- [As admin, be able to associate interests with my club](https://github.com/Om-Sevak/ClubHub/issues/19)
- [As a User, be able to edit my interests](https://github.com/Om-Sevak/ClubHub/issues/18)
- [As user, be able to enter my interests](https://github.com/Om-Sevak/ClubHub/issues/17)
- [As guest, be able to view a generic homepage feed](https://github.com/Om-Sevak/ClubHub/issues/16)
- [As user, be able to view posts that may be interesting to me on the homepage feed](https://github.com/Om-Sevak/ClubHub/issues/15)
### Sprint 4:
<https://github.com/Om-Sevak/ClubHub/milestone/4>

- Primarily Bug Fixes and Refactoring, as well as Security Scanning and Load Testing. See:
  - [Edit Events/Posts Borken](https://github.com/Om-Sevak/ClubHub/issues/175)
  - [Interests club edit broken](https://github.com/Om-Sevak/ClubHub/issues/174)
  - [Carousel scroll speed adjustement dynamic change](https://github.com/Om-Sevak/ClubHub/issues/173)
  - [Review Card formatting](https://github.com/Om-Sevak/ClubHub/issues/172)
  - [Show hover on icons on cards (edit, poster, delete)](https://github.com/Om-Sevak/ClubHub/issues/152)
  - [Add some missing env variables in docker](https://github.com/Om-Sevak/ClubHub/issues/151)
  - [Add footer space on some pages (find a club, events, clubs)](https://github.com/Om-Sevak/ClubHub/issues/150)
  - [Refresh page if logging out on homepage](https://github.com/Om-Sevak/ClubHub/issues/149)
  - [Refactor code based on styling documentation](https://github.com/Om-Sevak/ClubHub/issues/163)
  - [Commenting](https://github.com/Om-Sevak/ClubHub/issues/162)
  - <https://github.com/Om-Sevak/ClubHub/wiki/ClubHUB-Naming-&-Structure> 
  - <https://github.com/Om-Sevak/ClubHub/wiki/Load-Testing> 
## User Manual
See: <https://umanitoba-my.sharepoint.com/:b:/g/personal/wermies_myumanitoba_ca/EZipiM6K_BVBh6qgGpLkjaUBqaPbRniUcuvI5H9WLrdzqg?e=74KmI6>.

**App is fully deployed and active at:** <https://agreeable-stone-0a547f410.4.azurestaticapps.net/>

Core Feature 1: Simply Login or Register for an Account

Core Feature 2: Select any of the cards on the Homepage or search for clubs in the header or when logged in, press the plus sign in the header to Create a Club.

Core Feature 3: Being logged in, select the “Find A Club” button on the top header.

Core Feature 4: Navigate the initial landing page. Notice changes in shown clubs when logged in vs. not.

Core Feature 5: Implemented via session management in Sprints 2 & 3. For technical details, see: <https://github.com/Om-Sevak/ClubHub/blob/main/server/app.js> 
## Overall Architecture and Design
See: 

- <https://github.com/Om-Sevak/ClubHub/wiki/System-Architecture>
- <https://github.com/Om-Sevak/ClubHub/wiki/ClubHUB-Naming-&-Structure> 
## Infrastructure
- Version Control with GitHub
- Project Management with GitHub Projects/Issues
- CI/CD with GitHub Actions
- Front-End with ReactJS
- Middleware with ExpressJS
- Back-End with NodeJS
- Database with MongoDB
- Testing Library with Jest
- Containerization with Docker
- Load Testing with Jmeter
- Security Scanning with Sonar Cloud
- Deployment with Microsoft Azure
## Framework Reasoning
Used MERN framework coupled with Github suite for a few reasons. For GitHub, we were all familiar with that version control system, and the onboard Actions and Issues aspects were very handy given their proximity to the code. Using something like Jenkins or Trello for these things would have required an extra interface as well as a steeper learning curve. Additionally for Actions specifically, there are lots of resources online to learn from. For MERN, we choose MongoDB because none of us had tried it before and wanted to learn. Additionally, it was far cheaper and easier to setup than a SQL server of some kind, and our database structure wasn’t very relational. We chose React because we were very familiar with it, and it is easy to learn. Furthermore, like NodeJS and ExpressJS there are lots of resources available online for help, and keeping everything in JS made it easier to move from one side of the framework to the other.
## Naming Conventions
See: <https://github.com/Om-Sevak/ClubHub/wiki/ClubHUB-Naming-&-Structure> 

## Code
| File | Desc |
| :- | :- |
|<p>[**authController.js**](https://github.com/Om-Sevak/ClubHub/blob/main/server/controllers/authController.js "authController.js")</p><p>*server\controllers\authController.js*</p><p> </p>|Back-End controller for login, account management.|
|<p>[**clubController.js**](https://github.com/Om-Sevak/ClubHub/blob/main/server/controllers/clubController.js "clubController.js")</p><p>*server\controllers\clubController.js*</p><p></p>|Back-End controller for club API requests. Relates to all core features.|
|<p>[**Header.jsx**](https://github.com/Om-Sevak/ClubHub/blob/main/client/src/components/Header.jsx "Header.jsx") </p><p>*client\src\components\Header.jsx*</p><p></p>|Component used for navigation across all webpages. Changes based on logged-in status.|
|<p>[**clubPage.js**](https://github.com/Om-Sevak/ClubHub/blob/main/client/src/pages/clubPage.js "clubPage.js")</p><p>*client\src\pages\clubPage.js*</p>|Core page with editing, creating, and deleting for Clubs, their Interests, Events and Posts.|
|<p>[**homePage.js**](https://github.com/Om-Sevak/ClubHub/blob/main/client/src/pages/homePage.js "homePage.js")</p><p>*client\src\pages\homePage.js*</p>|Landing page of the site, sets the tone for the rest of the site and attempts to highlight all features.|
## Continuous Integration and Deployment
5 Primary Workflows:

- <https://github.com/Om-Sevak/ClubHub/blob/main/.github/workflows/build.yml> 
  - Used for Security Scanning on Main Branch
- <https://github.com/Om-Sevak/ClubHub/blob/main/.github/workflows/clientCICD.yml>
  - Build and deploys webpage on Azure Static Web App
  - Example: <https://github.com/Om-Sevak/ClubHub/actions/runs/8625071018>
![image](https://github.com/Om-Sevak/ClubHub/assets/92826809/ef4ace63-cb54-4fbe-9c1a-564968af91d3)

- <https://github.com/Om-Sevak/ClubHub/blob/main/.github/workflows/serverCICD.yml> 
  - Builds, tests and deploys on Azure Web App
  - Example: <https://github.com/Om-Sevak/ClubHub/actions/runs/8624587375/job/23639809009>
![image](https://github.com/Om-Sevak/ClubHub/assets/92826809/46c1dfcd-26d8-444e-9dfd-42d303a9ee6d)

  - Example: <https://github.com/Om-Sevak/ClubHub/actions/runs/8624587375/job/23639831653>
![image](https://github.com/Om-Sevak/ClubHub/assets/92826809/61d6da80-6b49-46bc-833b-3cc9248137fa)
 
- <https://github.com/Om-Sevak/ClubHub/blob/main/.github/workflows/dockerPublish.yml> 
  - Build docker images for development
  - Example: <https://github.com/Om-Sevak/ClubHub/actions/runs/8624074577/job/23638442927> 
![image](https://github.com/Om-Sevak/ClubHub/assets/92826809/0cb2a183-f222-48a4-9d7f-9a123034ae14)

- <a name="_hlk163597433"></a>[https://github.com/Om-Sevak/ClubHub/blob/main/.github/workflows/test.yml]() 
  - Triggers Unit and Integrations Tests for back-end on all PRs
  - Example: <https://github.com/Om-Sevak/ClubHub/actions/runs/8625071019/job/23641078717> 
![image](https://github.com/Om-Sevak/ClubHub/assets/92826809/35ebcb50-3312-40cb-bb96-aa0b73a4e77d)

## Testing
Unit Tests: <https://github.com/Om-Sevak/ClubHub/tree/4200ac13728cab17689f984883b4deed4f9717e2/server/test/unit> 

Integration Tests: <https://github.com/Om-Sevak/ClubHub/tree/4200ac13728cab17689f984883b4deed4f9717e2/server/test/integration> 

Acceptance Tests: <https://umanitoba-my.sharepoint.com/:b:/g/personal/wermies_myumanitoba_ca/EZipiM6K_BVBh6qgGpLkjaUBqaPbRniUcuvI5H9WLrdzqg?e=74KmI6>


### Unit Tests
| File | Desc |
| :- | :- |
|<p>[**authAPI.test.js**]</p><p>*server\test\unit\authAPI.test.js*</p><p>Test: 'Should log in existing user with correct credentials'</p>|Testing for successful login attempts. Crucial for Account Management.|
|<p>[**authAPI.test.js**]</p><p>*server\test\unit\authAPI.test.js*</p><p>Test: 'Should register a new user'</p>|Testing for new user creation. Crucial for Account Management.|
|<p>[**authAPI.test.js**]</p><p>*server\test\unit\clubAPI.test.js*</p><p>Test: 'Should create a new club successfully'</p>|Testing for successful creation of new clubs. Crucial to Club Page.|
|<p>[**clubAPI.test.js**]</p><p>*server\test\unit\clubAPI.test.js*</p><p>Test: 'Should fail to create a new club if a user is not signed in'</p>|Testing that non signed in users cannot create a club. Crucial to Account Management and Club Page.|
|<p>[**clubAPI.test.js**]</p><p>*server\test\unit\clubAPI.test.js*</p><p>Test: 'Should get club successfully'</p>|Testing that clubs can be fetched successfully. Most basic/important endpoint. Crucial across whole app.|
|<p>[**clubAPI.test.js**] </p><p>*server\test\unit\clubAPI.test.js*</p><p>Test: 'Should fail to edit if the user is not signed in'</p>|Testing that non signed in users cannot edit a club. Crucial to Security and Club Page.|
|<p>[**clubAPI.test.js**]</p><p>*server\test\unit\clubAPI.test.js*</p><p>Test: 'Should fail to edit if the user is not an admin'</p>|Testing that unauthorized users cannot edit a club. Crucial to security and Club Page|
|<p>[**clubroleAPI.test.js**] </p><p>*server\test\unit\clubroleAPI.test.js*</p><p>Test: 'Should return 200 and delete the role successfully'</p>|Testing that correct roles can be fetched for a club. Crucial in determining who can edit and who not.|
|<p>[**clubroleAPI.test.js**] </p><p>*server\test\unit\clubroleAPI.test.js*</p><p>Test: 'Should return 400 if trying to create an admin role where an admin already exists'</p>|Testing to make sure someone can’t just make themselves the admin of a club. Crucial for Club Page and Security.|
|<p>[**browseAPI.test.js**](https://github.com/Om-Sevak/ClubHub/blob/main/server/test/unit/browseAPI.test.js "browseAPI.test.js")</p><p>*server\test\unit\browseAPI.test.js*</p><p>Test: 'Should Return 200, and all 5 Clubs'</p>|Testing that the correct clubs are returned per the algorithm. Crucial for Homepage, Find a Club and Clubs Page.|

### Integration Tests

| File | Desc |
| :- | :- |
|<p>[**clubEventModel.test.js**](https://github.com/Om-Sevak/ClubHub/blob/main/server/test/integration/clubEventModel.test.js "clubEventModel.test.js")</p><p>*server\test\integration\clubEventModel.test.js* </p><p></p><p></p>|Tests MongoDB to Server seam for Event Get, Post, Put and Delete.|
|<p>[**clubMembershipModel.test.js**](https://github.com/Om-Sevak/ClubHub/blob/main/server/test/integration/clubMembershipModel.test.js "clubMembershipModel.test.js")</p><p>*server\test\integration\clubMembershipModel.test.js*</p><p></p><p></p>|Tests MongoDB to Server seam for Club Role’s Get, Post, Put and Delete.|
|<p>[**clubModel.test.js**](https://github.com/Om-Sevak/ClubHub/blob/main/server/test/integration/clubModel.test.js "clubModel.test.js")</p><p>*server\test\integration\clubModel.test.js*</p>|Tests MongoDB to Server seam for Club Get, Post, Put and Delete. This is the most important integration test. Failure would be catastrophic.|
|<p>[**clubPostModel.test.js**](https://github.com/Om-Sevak/ClubHub/blob/main/server/test/integration/clubPostModel.test.js "clubPostModel.test.js")</p><p>*server\test\integration\clubPostModel.test.js*</p><p></p><p></p>|Tests MongoDB to Server seam for Post Get, Post, Put and Delete.|
|<p>[**userModel.test.js**](https://github.com/Om-Sevak/ClubHub/blob/main/server/test/integration/userModel.test.js "userModel.test.js")</p><p>*server\test\integration\userModel.test.js*</p>|Tests MongoDB to Server seam for Authentication Get, Post, Put and Delete. This is the second most important integration test. Failure would be catastrophic.|

### Acceptance Tests
**NOTE**: For Acceptance tests, we choose to do tests manually and perform testing on major changes such as Sprint endings or larger branch merges. UI does not exactly match for acceptance testing, but the results and flow of operations is identical to current implementation.

See: <https://umanitoba-my.sharepoint.com/:b:/g/personal/wermies_myumanitoba_ca/EZipiM6K_BVBh6qgGpLkjaUBqaPbRniUcuvI5H9WLrdzqg?e=74KmI6>

| File | Desc |
| :- | :- |
|<p>View Club Information</p><p>Acceptance Test #1 *(pg.1)*</p><p></p><p></p><p></p>|<p>User-story: As a user, I want to view the club's name, description, interests, and contact</p><p>email</p>|
|<p>Editing Club Details</p><p>Acceptance Test #3 *(pg.4)*</p><p></p><p></p><p></p>|User-story: As an admin, I want to edit the club's description and contact email|
|<p>Customized Homepage feed, Find Clubs according to Match %, Join Club, </p><p>Change Interests</p><p>Acceptance Test #7 *(pg.12)*</p><p></p>|User-story : As a User I should be able to search for and follow clubs or join them so that I would I have a customized feed based of my interests.|
|<p>Find clubs based off interests</p><p>Acceptance Test #8 *(pg.16)*</p><p></p><p></p>|<p>As a User, I should be able to enter my interests when creating an account so I could find</p><p>clubs that are aligned with my interests</p>|
|<p>Viewing Club Events and General Information</p><p>Acceptance Test #6 *(pg.10)*</p>|<p>As a User or guest, I should be able to view club events and general club information </p><p>so that I can choose to join different social circles and explore common interests. (This applies to Posts as well)</p>|
## Regression Testing
Due to acceptance tests being done manually, developers were charged with executing regression testing themselves. This involved executing core features and user stories related to their changes. The *test.yml* also ran our integration and unit tests for Pull Requests, automating those parts of the regression testing.

See: <https://github.com/Om-Sevak/ClubHub/blob/main/.github/workflows/test.yml> 
## Load Testing
See: <https://github.com/Om-Sevak/ClubHub/wiki/Load-Testing> and <https://github.com/Om-Sevak/ClubHub/tree/main/server/test/load>


## Security Scanning 
**Analysis Report:** 

- <https://sonarcloud.io/project/overview?id=Om-Sevak_ClubHub>



**Five Issues:**

1) Security with Injection

*File: server/controllers/authController.js*

![image](https://github.com/Om-Sevak/ClubHub/assets/92826809/da01fc75-0584-419b-9a16-8ebee52942fd)

There is an issue here because, NoSQL injections occur when an application retrieves untrusted data and inserts it into a database query without sanitizing it first.
- After discovering the injection point, attackers insert data into the vulnerable field to execute malicious commands in the affected databases.
- We can improve it by:

![image](https://github.com/Om-Sevak/ClubHub/assets/92826809/9c82ad2f-3baf-4ccf-93b9-25ca182b90bf)

2) High impact on the maintainability of the software

*File: client/src/components/EventCarousel.jsx*

![image](https://github.com/Om-Sevak/ClubHub/assets/92826809/f62b2749-72b9-43d0-ba23-c87f828f066e)

- There is an issue because, we used var instead of let or const, since it was global, it could been used anywhere in the code and updated.
- This can be improved by using let or const as stated below, which make it easier to maintain:

![image](https://github.com/Om-Sevak/ClubHub/assets/92826809/4add64ab-b329-41a4-a68f-8de017399a2b)

3) Reliability and Maintainability are affected

*File: client/src/components/ClubCard.jsx*

![image](https://github.com/Om-Sevak/ClubHub/assets/92826809/994f2201-252a-4173-b49b-eeb371bd5d68)

- In JavaScript, props are typically passed as plain objects, which can lead to errors and confusion when working with components that have specific prop requirements. However, it lacks type safety and clarity when passing props to components in a codebase.
- We can improve it by:

![image](https://github.com/Om-Sevak/ClubHub/assets/92826809/c6e5c599-997d-43f9-aae9-e09b4e917a6d)

4) Code Smell and Maintainability

*File: client/src/components/PostCarousel.jsx*

![image](https://github.com/Om-Sevak/ClubHub/assets/92826809/ecafe35a-bf74-4b78-ab87-bf50a3477c61)

- There is an issue here, because there is a lot nesting (4 levels)
- This can make it difficult, to maintain the code.
- By reducing the number of nested code levels, we could split them into functions to have better maintainability.

5) Maintainability and Code Smell

*File: client/src/components/ClubCard.jsx*

![image](https://github.com/Om-Sevak/ClubHub/assets/92826809/8803b655-d0e8-4c68-ad9b-d340ef935bc7)

- Nested ternary operations, although compact, can hinder code readability, maintenance, and debugging due to their complex structure and potential for misunderstanding. Their use can obscure the programmer's intent and make it challenging for others to understand the logic flow. 
- Prioritizing clear and understandable code structures, such as if-else statements or refactoring nested ternaries, enhances code readability and maintainability.
- This could be improved by something like this:

![image](https://github.com/Om-Sevak/ClubHub/assets/92826809/edf5bff3-ce83-421b-9172-0a7a94bea8b4)

[**authAPI.test.js**]: https://github.com/Om-Sevak/ClubHub/blob/main/server/test/unit/authAPI.test.js "authAPI.test.js"
[**clubAPI.test.js**]: https://github.com/Om-Sevak/ClubHub/blob/main/server/test/unit/clubAPI.test.js "clubAPI.test.js"
[**clubroleAPI.test.js**]: https://github.com/Om-Sevak/ClubHub/blob/main/server/test/unit/clubroleAPI.test.js "clubroleAPI.test.js"


