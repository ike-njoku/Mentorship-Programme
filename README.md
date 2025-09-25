# TABLE BACKEND PROJECT
This project is to help you have more interractive activity around tables

## DEVELOPMENT ENVIRONMENT
A development environment is a specialized workspace, including software tools and procedures, where developers write, build, test, and debug code for an application without affecting the live, production environment. Javascript normally would run on your browser. But when we need a backend system, or a system that runs outside of a web browser, we need to actively install an environment to run our javascript on.
That environment will be Nodejs.
Click this link to install it: https://nodejs.org/dist/v22.20.0/node-v22.20.0.pkg and then follow the prompts to install.

## DEPENDENCIES
Software engineers are some of the laziest (or efficient, depending on how you look at it) people on the planet. They don't like to write code that already exists.  So, if I were building a car racing game, I need to be able to detect when a car slams into a wall or into another car. It takes time, but i evenutally write. I call it a "collision-detection algorithm"

When you, another software engineer is building on a first person shooter game like Call of Duty, or maybe even GTA 5, you understand that writing your own collision-detection algorithm can be intensive, so you go online to something called a package manager and install the algorithm that I wrote.

So, your game depends on the software that I wrote. 
In other words, my collision-detection algorithm is a dependency for your game.

Most (if not all) programming languages have their own dependency/package managers. In Python, there's "Pip" and "Conda". In Javascript, there is "Npm"

NPM is short for Node Package Manager. 

Usually, these package/dependency managers have web user interfaces (websites) that can be accessed (https://www.npmjs.com/ for NPM), but because we are it can be tiring switching shuttling between websites and your work window, we install them in our terminal.

so in our example, we can run 'npm install collision-detection-algorithm' and it will be added to our project even though we did not write the code by ourselves.

Having installed nodejs in the previous step, NPM is automatically installed

- Clone this Repo from github 
### Install all the Dependencies
- Run `npm install`

### PACKAGE.JSON FILE
When you run Npm install, you will have two files and one folder added to your project by default. 
You do not need to touch these files or folders. You just need to understand what they are.

- Package.json: This file contains a list of all the dependencies you have installed
- Package-lock.json: This file keeps track of all your dependencies, as well as all the dependencies of those dependencies and the versions that they need to run.
- Node Modules

### Starting the Server: 
Run `npm run start:dev` and this should `Server is running at http://localhost:3000`

