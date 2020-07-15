## **Javascript?**

Javascript is the programming language for the web. It creates and controls dynamic features on websites such as anything that moves on website page like slide show without manually reloading the page, autocomplete text suggestions etc.

Javascript is basically a **scripting language**, scripting language are the programming languages which are used to automate tasks that otherwise users have to do manually step by step.

## **Javascript compilers?**
Javascript compilers are commonly referred to as **Javascript Engine**.
Javascript engine is a program that executes javascript code.

### **Popular Javascript engines**
* V8 — open source, developed by Google, written in C++
* Chakra (JScript9) — Internet Explorer
* Chakra (JavaScript) — Microsoft Edge
* Rhino — managed by the Mozilla Foundation, open-source, developed entirely in Java
* SpiderMonkey — the first JavaScript engine, which back in the days powered Netscape Navigator, and today powers Firefox
* JavaScriptCore — open source, marketed as Nitro and developed by Apple for Safari etc

**V8 Engine**
The V8 Engine which is built by Google is open source and written in C++. This engine is used inside Google Chrome browser. V8 was first designed to increase the performance of JavaScript execution inside web browsers. In order to obtain speed, V8 translates JavaScript code into more efficient machine code.(will come back to V8 uses later)

## Difference between client side and server side javascript
Client side programming involves any code that interacts with the user on website via browser only. Few years ago JavaScript compilers were available only on the client machine (browsers). So java script was called as a **client-side scripting language**. On the client side JavaScript is run by v8 engine if used Google chrome browser.

Server side programming is that which performs all the task in the server only. So the user is unaware of that. Now javascript can be used on server only.The v8 engine (with some modifications to provide the server functionality) is also used in the servers to run js codes.

**Client Side Javascript**
Client-side javascript runs on the browser, it only has access to the resources provided by the browser, like document object for the current page, window, alert, popup. The main task of client-side javascript is validating inputs, manipulating UI elements, some calculations without reloading the page. It will be the browser that runs the javascript code.

**Server Side Javascript**
Server-side javascript is the javascript that runs on the server, it has all the access to the server resources like database, file systems and server. Server-side code can send javascript to the client-side, but there is a great difference between both because the client-side code is restricted to the clients machine resources, in terms of computing power and permissions. 

## What is Node.js?
Node.js is a server-side platform built on Google Chrome's JavaScript Engine (V8 Engine). Node.js is an open source, cross-platform runtime environment for developing server-side. Node.js also provides a rich library of various JavaScript modules which simplifies the development of web applications using Node.js to a great extent.

**Terminology**<br/>
**Module**- Modules are JavaScript libraries you can include in your project.<br/>
**Package**- A package in Node.js contains all the files you need for a module.

**Node JS can be downloaded from URL**
https://nodejs.org/en/download/current/ <br/>

**To check whether node is installed:** node -v

# What is npm?
npm **Node Package Manager** is the package manager for the JavaScript programming language. It is the default package manager for the JavaScript runtime environment Node.js[1].

**Package Manager** - a collection of software tools that automates the process of installing, upgrading, configuring, and removing computer programs

**Node Package Manager consist of two components**
1. Command Line Tool - Commandline tool also called as npm
2. Online Repository - an online repository of public and paid-for private packages, called the npm registry.

**Install npm**: When we install node js, npm gets installed with it<br/>
**Check if npm is installed or not**: `npm -v`

A lot of node js libraries are published on npm. These libaries can be searched for on http://npmjs.org/. Once you have a package you want to install, it can be installed with a single command-line command.
`npm install <package-name>` and the specified module will be installed in the current directory under **./node_modules/**. 

Install package globally Use: `npm install <package-name> -g`. This will typically install the program and put a symlink to it in /usr/local/bin/ (on mac). This will then allow you to run the program from the console just like any other CLI tool. 

## Dependency Management with npm
All the dependencies are specified in package.json file.<br/>
When you have a node project with a package.json file, you can run npm install from the project root and npm will install all the dependencies listed in the package.json. This makes installing a Node.js project from a git repo much easier
```
git clone <project-url>
cd <project>
npm install
```
After running those commands, you will see a node_modules folder containing all of the project dependencies specified in the package.json.

**Alternative to npm**
There are a number of open-source alternatives to npm for installing modular JavaScript, including ied, pnpm, npmd, and yarn, the last of which was released by Facebook in October 2016.

1. https://en.wikipedia.org/wiki/Npm_(software)