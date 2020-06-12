### Introduction

**What is ReactJS?** It's a javascript library written by engineers at Facebook

**First Line of code**
`const x = <h1> ReactJS <h1>`.<br /> Statement is neither html nor javascript, it combination of both.
Its called JSX (javascript extension). It's written inside .js file.

**What is JSX?** JSX is syntax extension for javascript.It was written to be used with react. JSX looks a lot like HTML.

**What does "syntax extension" mean?** In this case, it means that JSX is not valid javascript, web browsers can't read it. If the javascript file contains JSX code, then that file will have to be compiled. That means that before the file reaches a web browser, a JSX compiler will translate a JSX into a regular javascript.

### **Environment setup for running hello world program**

For setup we will install npm (Node Package Manager) ( we will discuss later what npm is )
Go to URL - https://nodejs.org/en/download/

Download Windows Intaller and flow instructions on react page

![](https://phoenixnap.com/kb/wp-content/uploads/2019/06/donwload-nodejs-installer-windows-1.png)

**To verify the download, in cmd try** <br />
node -v<br />
npm -v<br />


**There are two common ways to set up a React development environment**: create-react-app and webpack. Both uses
npm.

**Create React App?**
Facebook provides a command-line utility called create-react-app which automatically sets up a new React project with a sensible default project structure and feature set. This is the best way to get started as a beginner. we will discuss about webpack and other things later

### Lets setup a new app with create react app

Let's set up a new app with the create-react-app command-line utility.

**Installation**<br/>
To install create-react-app with npm, run:
```
npm install -g create-react-app
```

**Create an app**
To initialize a new app, run:
```
create-react-app hello-world
cd hello-world/
npm start
and then navigate to http://localhost:3000/ in your browser.
```


