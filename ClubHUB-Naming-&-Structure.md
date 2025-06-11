#	ClubHUB Naming & Structure

##	React Structure (Client)

*	React front-end uses Pages and Components. Components are decided on as components if there is a chance they will be reused on multiple pages in the future. Styling files are found in the same folder as the related component/page. We also use an API wrapper for Axios fetching, in order to handle any middle errors. 

##	API Structure (Server)

*	API is a layered structure with express routing middleware. The running program is on `app.js` which then routes to the `\routes` which based on the extended route calls the controller found in `\controllers`. The controller then calls data from the models as well as handles requests and responses.

##	File Structure

### Client

*	Folders and files not included below are related to devops (docker, github, package etc...) Below only references files and folders in the `\src` folder of the client  

####	`\api`
*	Folder contains an Axios API wrapper as well as abstracted calls for api endpoints for a specific controller. `client.js` is the wrapper and all files are related to a controller that exists in the server. As an example `events.js` uses endpoints from `eventController.js`. This is done to make it easier for pages and components to call API endpoints and not have "random" URLs through-out our code. ***This folder should only contain `.js` files that relate to the client side of API requests.***

####	`\assets`
*	Folder contains images and atypical files that are used through-out the app, such as our logo and related assets. ***This folder should only contain files that supplement the app and do not match the folder inclusion requirements of other src folders.***

####	`\components`
*	Folder contains React custom made React components that are used in other pages or could be used in other pages. An example would be the ClubCard component, which is used on the Homepage, Clubs page and Find-A-Club page. The components styling file is also contained in this folder.  ***This folder should only contain custom React components of the type `.jsx` and `.css` files which are used in 1+ pages.***

####	`\pages`
*	Folder contains pages for features highlighted in planning stages. The page's styling file is also contained in this folder. ***This folder should only contain `.js` and `.css` files for pages used on the front-end.***

###	Server

*	Folders and files not included below are related to devops (docker, github, package etc...) There are exceptions for 2 crucial files:

	1. `app.js`: Begins the express session, sets intial settings for session management and cors. First part of routes defined here.

	2. `server.js`: The intial file called for the server. Connects to the mongoDB using `app` 

####	`\config`
*	Folder is initially empty, but contains a `.env` on local development. See below. ***This folder should contain nothing, but for local development there should be a `.env` file.***

####	`\controllers`
*	Folder contains controllers that interface with the database, request and response made by the client. Controllers are added losely based off of Data Models, but may be more specified depending on reuse context and needs. These are considered the bread and butter of the server ***This folder should only contain `.js` files that are used as controllers.***

####	`\error`
*	Folder contains contains files related to error handling on the back end, abstracting response formating based of of HttpCode. ***This folder should only contain `.js` files that are related to error handling.***

####	`\models`
*	Folder contains MongoDB models that the controllers interface with. See below. ***This folder should only contain `.js` files that are used as models in the back-end.***

####	`\routes`
*	Folder contains express routing commands that are used in middleware. The files are related 1:1 with a controller file in `/controllers`. ***This folder should only contain `.js` files that are used in Express middleware routing.*** 

####	`\test`
*	Folder contains `\unit` and `\integration` tests for the back end. Tests are described in the files as well. ***This folder should only contain `.test.js` files that test our back-end.***

####	`\utils`
*	Folder contains a `utils.js` file that is used through-out more than one controller. ***This folder should only contain files that supplement the server and do not match the folder inclusion requirements of other back-end folders.***

##	Database Structure

![image](https://github.com/Om-Sevak/ClubHub/assets/92826809/d0fb1cd6-6e6f-43ca-b3e2-b3358f9f8ba4)

##	Naming Conventions

###	Files

#### Client
*	`\api` files are named after their related controller.
*	`\components` files are named after the component they contain. Should end with related component type (multiselect, carousel etc...) Files are PascalCase. The `.jsx` file and `.css` file must match name. 
*	`\pages` files are named after the component they contain. Should end with the word "Page" Files are camelCase. The `.jsx` file and `.css` file must match name.

#### Server
*	`\controller` files are named related to the model they primarily interact with. Should end with the word "Controller". Files are camelCase.
*	`\models` files are named after the related content. Should end with the word "Model". Files are camelCase.
*	`\routes` files are named after the controller they interact with. Should end with the word "Routes". Files are camelCase.
*	`\test` files should be named after the model/controller they primarily interact with. If it's an integration test, it should end with "Model" and unit tests should end with "API". Files are camelCase.

###	Objects
*	Should be a noun. Should be simple/short yet descriptive. camelCased

###	Functions
*	Should contain a verb and usually a noun, such as "fetchData". This should simply describe what the function does. camelCased.

### Styles
*	Should be prefixed with the name of the related component or page, followed by the style specific descriptor. kebab-case. 

###	Variables
*	Variable names should be brief and clear. They are ideally composed of a concise noun indicating their origin (e.g., user, club) and an indication of their type (e.g., list, string, count). A variable name should be mnemonic, aiming to convey its purpose. Single-character variable names are not used often, except for transient "throwaway" variables. Typical choices for such variables include i, j, k and m. camelCased.

###	Constants
*	Constants should descriptive and "final" in nature and naming. Should convey the purpose of the variable and where it is used. Environment variables are considered constants. SCREAMING_SNAKE_CASE.


##	Environment Variables
*	Environment variables are named identially to constants. For local development, one can look at `LocalEnvExample.txt` for `.env` files locations and values found in those files. Both client and server have `.env` files although back-end has far more. Within the example file, "...(this is a secret!)" means that it is a developmental secret and has information that should not be exposed in our repository at any point. On Azure, these environment variables are named identically, but are set within the Azure interface. They may not always be identical in value.


##	Comments
*	Comments should be descriptive where needed. We favour pre-commenting groups of code instead of inline commenting multiple lines, unless it really is not clear what is happening. Back-end has far more commenting, given there is far more logic involved. No commenting is expected withing HTML strings, but can be found in some front-end sections/functions do have some explanation.
*	Additionally there are expected comment headers:

	1.	***For `.js` and `.jsx` Files:*** 
	```
	/*********************************************************************************
		FileName:
		FileVersion:
		Core Feature(s):
		Purpose: (1-3 sentences)
	*********************************************************************************/
	```
	
	2.	***For API Endpoints (/controller):***
	```
	/*
	----
	Core Feature(s):
	Expected Input Type: (body or URL)
	Expected Input:
	Expected Output Structure: (js object structure, names of returned data)
	Expected Errors:
	Purpose:
	----
	*/
	```
	