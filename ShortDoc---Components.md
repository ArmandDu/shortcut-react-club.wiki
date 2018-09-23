# Components

A component is a reusable and custom element that will be mounted in the DOM.

Components are like custom HTML elements.

## Core Concepts
 - each component has it's responsibility 
 - by combining components you can build complex UIs
 - each component is simple to deal with
 - each component manages its own internal state
 - each component must start with a capital letter

## How to

```javascript
//app.js
//always import React first
import React from "react";

//this is a class component. It must extend React.component.
//It must expose a public method named 'render'
//The render method must return something that React can mount to the DOM
class AComponent extends React.Component {
    constructor(props) {
      super(props); //after this, access props using this.props;
    }
    render() {
        return (
            <div>
                I am a Class based Component 
            </div>
        )
    }
}
//this is a functional component. It takes props and return something React can mount to the DOM
function MyComponent(props) {
    return (
        <div>
            I am a Functional Component 
        </div>
    )
}

//this is a functional component using the fat arrow function.
const MyOtherComponent = (props) => (
    <button>
      I am another functional component. I am rendering a button.  
    </button>
);

```