This is a step-by-step guide to kickstart and setup the initial React project for deployment to GitHub Pages.

## Requirements
Before we begin, let's make sure that you have the necessary tools on your machine.
* Node Package Manager (npm) which comes with installation of Node.js found [here](https://nodejs.org/en/)
* Git

## Initial Setup
The below steps setup GitHub repository similar to mine, where both source code and static files reside on different branches within same repo. Assumed that above requirements are met. Most commands in `code blocks` are meant for your machine's terminal. 
1. If you use npm 5.1 or earlier, install Create React App (CRA) utility globally using npm. Otherwise, skip this step.
```
npm install -g create-react-app
```
2. Go to the folder where you want to store your project, and create base React application using CRA.

For npm 5.1 or earlier:
```
create-react-app my-app
``` 
For npm 5.2+ and higher:
```
npx create-react-app my-app
```
Note: This will create a directory called `my-app`; this will be where your React project reside. `my-app` will be the name of your application; change it to whatever you want. More info on `create-react-app` can be found [here](https://github.com/facebook/create-react-app).

3. Head over to GitHub and [create a new repository](https://github.com/new) named **username**.github.io, where **username** is your username of GitHub. This will not work if the first part of repo name does not match your username.
4. Go into your React project directory and initialize your GitHub repo.
```
git init
git add .
git commit -m "First commit"
git remote add origin https://github.com/username/username.github.io.git
git push -u origin master
```
5. Now your GitHub project is initialized on the `master` branch. We want to store your React source code in a separate branch so `master` can be used for your static files.
Note: For personal GitHub pages, only the `master` branch of your repo can be referenced by the service for deployment. 