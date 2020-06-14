### Prerequisite

**What is DOM?** DOM stands for Document Object Model. In the world of web, all HTML webpages are referred to as documents. The Document Object Model represents each of these web pages in a tree-like structure to make it easier to access and manage the elements[1].

**How is a DOM created?**  
DOM contains a bunch of nodes where each node represents an HTML element. The <HTML> tag always comes at the top and hence is called the “root node”. The rest of the nodes come under it and hence are called “children nodes”. The nodes present at the bottom are called “leaves” and are usually filled with elements’ attributes, values and events.


### Introduction

**What is ReactJS?** It's a javascript library written by engineers at Facebook

**First Line of code**
`const x = <h1> ReactJS </h1>`.<br /> Statement is neither html nor javascript, it combination of both.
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

hello-world directory will have below content
```
Mode                LastWriteTime         Length Name
----                -------------         ------ ----
d-----        6/13/2020  12:12 AM                node_modules
d-----        6/13/2020  12:11 AM                public
d-----        6/13/2020  12:11 AM                src
-a----       10/26/1985   1:45 PM            310 .gitignore
-a----        6/13/2020  12:11 AM         581414 package-lock.json
-a----        6/13/2020  12:11 AM            747 package.json
-a----       10/26/1985   1:45 PM           2891 README.md
```

cd src directory above, contents will look like below
```
Mode                LastWriteTime         Length Name
----                -------------         ------ ----
-a----       10/26/1985   1:45 PM            564 App.css
-a----       10/26/1985   1:45 PM            555 App.js
-a----       10/26/1985   1:45 PM            280 App.test.js
-a----       10/26/1985   1:45 PM            366 index.css
-a----       10/26/1985   1:45 PM            503 index.js
-a----       10/26/1985   1:45 PM           2671 logo.svg
-a----       10/26/1985   1:45 PM           5086 serviceWorker.js
-a----       10/26/1985   1:45 PM            255 setupTests.js
```

### Writing first Hello world program
index.js is the main file. we will edit this file to write hello world program as below
```
import React from 'react';
import ReactDOM from 'react-dom';

ReactDOM.render(<h1>Hello World</h1>, document.getElementById('root'));  
```
again run "npm start" and got to http://localhost:3000/ in browser

**What is ReactDOM?** ReactDOM is a javascript library. This library contains several react specific methods,
all of which deals with the DOM in some way or another.

ReactDOM.render() is the most common way to render JSX.It takes a JSX expression, and creates corresponding tree of DOM nodes and adds that tree to the DOM. This is the way to make JSX expression appear onscreen. Second Argument act as a container to render first argument.

Lets say index.html is suppose to be shown on screen
```
app.js
ReactDOM.render(<h1></h1>, document.getElementById('top_container'));

index.html
<html>
<body><span id = "top_container"</body>
</html>
```

### JSX Element and their surrounding
Basic JSX element looks like below<br/>
`<h1> Hello world <h1>`. This JSX element looks exactly like HTML. The only noticeable difference is that you would find it in a javascript file, instead of in an HTML file.

JSX Elements are treated as Javascript expressions. They can go anywhere that Javascript expression can go. That means that a JSX element can be saved in a variable, passed to a function, stored in an object or array.
```
const NavBar = <nav> I am a nav bar </nav>

const MyTeam = {
   center: <li> Benzo </li>
   powerForward: <li> Rash Lao </li>
   smallForward: <li> Tauyshaon </li>
};
```

### Common mistakes
**Nested JSX** - Nested JSX element takes more than one line of must be wrapped inside **()**.

```
 const myDiv = (<div>
                <h1> Hello </h1>
                </div>
                )
```
**Note**: If there are multiple JSX element, it must be enclosed  inside a exactly one outermost element

### Advanced JSX

**class v/s className**<br/>
In HTML, it's common to use the class as an attribute name.
` <h1 class="big"> hello </h1> => html element`
But in JSX we cant use the word class we have to use **className** instead, as JSX gets translated into java script where class is reserved word
`<h1 className="big"> hello </h1> => JSX element`

**Self Closing tags**<br/>
In HTML, self closing tags like `<img> , <br>` is optional. In JSX, you have to include the slash else it will raise an error `<img /> <br />`

**JavaScript inside JSX**<br/>
If we want to write javascript inside the JSX element, we have to write it in curly braces {}.
```
ReactDOM.render(<h1>{2+3}</h1>, document.getElementById('root'));
``` 

**Variable in JSX**<br/>
```
const name = 'React' => normal JS variable
const name = <p> Hello {name} </p> => JSX variable
```

### **Event Listeners in JSX**
JSX Elements can have event listeners just like html element. Programming in react means constantly working with event listeners.
We can create an event by giving a JSX element a special attribute. 
```
<img onClick = {myFunc} />
function myFunc() {
 alert ("We are learning React");
}
```
In React, event listeners names are camelCase.

### React Component

A component is a small, reusable chunk of code that is responsible for one job
**React.Component** is a javascript class to create our own component we must subclass React.Component.

```
import React from 'react'
import ReactDOM from 'react-dom'

class MyComponentClass extends React.Component {
  render() {
    return <h1>Helloworld </h1>;
  }
}

ReactDOM.render(<MyComponentClass/>, document.getElementByID('app'));
```

**this Usage**<br/>

```
import React from 'react'
import ReactDOM from 'react-dom'

class PizzaShopClass extends React.Component {
  getPizza() {
    return 'vegiedelight';
  }

  render() {
    return <h1>I like {this.getPizza} </h1>;
  }
}

ReactDOM.render(<PizzaShopClass/>, document.getElementByID('app'));
```

**Use Event Listeners inside a Component**

```
import React from 'react'
import ReactDOM from 'react-dom'

class MyClass extends React.Component {
  getFunc() {
    alert('Stop iit');
  }

  render() {
    return (<div onHover={this.getFunc}> Hover Here </div>);
  }
}

ReactDOM.render(<MyClass/>, document.getElementByID('app'));
```
**Component Interaction**
We can use one component class inside another component. For example lets consider we have two js Files: Profile_page.js and NavBar.js. Profile_page wants to use a navigation bar. NavBar.js is having a class that it must export in order to be used by another component. Profile_page must import NavBar in order to use it.
Lets see below code

**NavBar.js**
```
import React from 'react'

export class NavBar extends React.Component {
  render() {
    return <h1> NavBar </h1>;
  }
}
```
**Profile_Page.js**
```
import React from 'react';
import ReactDOM from 'react-dom';
import {NavBar} from './NavBar.js';

class ProfilePage extends React.Component {
  return (
    <div> <NavBar /> 
    <h1> NavBar </h1>
    </div>
  );
}

ReactDOM.render(<ProfilePage/>, document.getElementByID('app'));

```

**Functional Component**<br />

A functional component is simple to define; it’s just a function that returns a valid React element.
```
const MyComponent = () => (
  <div>This is my component.</div>
);
```

Like class components, functional components can take props. Passing them in is identical.
`<Nametag name="Noman" />`
And they can be accessed as the first parameter.
```
const Nametag = ({name}) => (
  <div>{`Hi, my name is ${name}!`}</div>
);
```

### **Component Props** 
Props are short for properties. Information that gets passed from one component to another is called "Props". Every Component has something called props. A component props is an object.It holds information about the component.<br/>
To print props of any object use `this.props`.


**Pass Props from Component to Component**<br/>
Consider two classes: App.js, Greetings.js. App.js will call Greetings class along with a prop attribute name. Let's see example <br/>
**App.js**
```
import React from 'react';
import ReactDOM from 'react-dom';
import {Greetings} from './Greetings.js';

class App extends React.Component {
  return (
    <div> 
    <h1> <Greetings name="Learner"/> </h1>
    </div>
  );
}
ReactDOM.render(<App/>, document.getElementByID('app'));
```

**Greetings.js**
```
import React from 'react'

export class Greetings extends React.Component {
  return (
   <h1>
   Hi, {this.props.name};
   </h1> 
  );
}
```

**Passing Event Handler as Props**<br/>
Lets consider two classes: App.js and Button.js. App.js will display the button by using Button.js class.
When user will click on button, **handleClick** event will be called. This event is handled inside App.js not button.js. In below example, let's see how to pass **handleClick** event handler from App to Button and then how to get the callback in App.js on button click.

**App.js**
```
import React from 'react';
import ReactDOM from 'react-dom';
import {Button} from './Button.js';

class App extends React.Component {
  handleClick() {
    let speech = "";
    speech = "I am button";
    alert(speech);
  }

  return (
    <div> 
    <Button onClick="this.handleClick"/> </h1>
    </div>
  );
}
ReactDOM.render(<App/>, document.getElementByID('app'));
```
Button.js
```
import React from 'react'

export class Button extends React.Component{
 render() {
    return (
     <button onClick={this.props.onClick}>
       Click me!
    </button>
    );
 }
}
```

**Default Props**<br/>

We can set defaultProps for a component, used in case the caller componennt is not setting any props, this default props can be used.For example, Button needs a text , if nobody passess any text to buttong then button display will be blank. It would be better if Button could display a default message text. Lets see how to do that below

**Button.js**

```
import React from 'react'

export class Button extends React.Component{
 render() {
    return (
     <button >
       {this.props.text}
    </button>
    );
 }

  Button.defaultProps = {
    text: "I am button";
  };
}
```

### Constructor in React
The constructor is a method that’s automatically called during the creation of an object from a class. It can handle your initial setup stuff like defaulting some properties of the object, or sanity checking the arguments that were passed in[1].
In React, the constructor is no different. It can be used to bind event handlers to the component and/or initializing the local state of the component. The constructor() method is fired before the component is mounted and like most things in React, has a few rules that you should follow when using them.

**Call `super(props)` before using `this.props`**
```
constructor() {
  console.log(this.props);
}
```
Instead, we take a props value from the constructor() and pass it to the super() method:
```
constructor(props) {
  super(props);
  console.log(this.props);
}
```

When you call the super() method, it calls the constructor of the parent class which in the case of a React component is React.Component.

### Component State

A component state is not passed in from the outside. A component decides its own state.
To make a component a state property. This property should be declared inside of a constructor method.
```
class App extends React.Component {
  constructor(props) {
    super(props);
    this.state = {mood: 'decent'}'
  }

  return (<div></div>);
}

<App\>
```

**Accessing component state ** Use `this.state.name-of-property`.

**Update State from another function** <br/>
Use this.setState({mood : 'light'});
we have to do binding with this for changing state in another function. See example below
```
class App extends React.Component {
  constructor(props) {
    super(props);
    this.state = {mood: 'decent'};
    this.changeMood = this.changeMood.bind(this);
  }
  changeMood() {
   this.setState({mood: 'light'});
  }
  return (<div></div>);
}

<App\>

```
Any time we call this.setState, it automatically calls render.

**Never call `setState()` inside `constructor()`**<br/>
The constructor of your component is the perfect place to set the initial state of your component. Instead of using setState() like you would do in other methods in your class, you will need to set the initial state directly.<br/>
The constructor is the only place that you should assign the local state directly like above. Any place else in our component, you should rely on setState() instead.

**Stateless vs Stateful component**<br />
**Stateful** describes any component that has a state property.<br/>
**Stateless** describes any component that doesn't have any state property.

### Life cycle of react component

Life cycle of React component is divided in three phases. We will discuss what are different functions which gets called during different phases.
1. Mounting<br />
2. Updating<br />
3. UnMounting<br />

**Mounting**<br/>
These methods are called in the following order when an instance of a component is being created and inserted into the DOM.









1. https://www.educative.io/edpresso/what-is-dom
2. https://alligator.io/js/
















