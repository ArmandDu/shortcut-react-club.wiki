# Props

In React, each component is encapsulated and manages its own state and data. 
We can only pass data down to the component tree.

## Core Concept
- a prop is any JavaScript attribute passed down to a component
- a prop can be any JavaScript value (a string, number, object, array, function, component, ...)
- props are **readonly**, a component only reads or calls a prop, it never modifies it
- whenever a prop changes, React internally triggers a re-render of the component, keeping the DOM up to date

## Usage
```javascript
import React, { Component } from "react";

const Greetings = (props) => (
    <h1>Welcome {props.name}</h1>
);

class App extends Component {
    render() {
        return (
            <div>
                <Greetings name={"John"} >
            </div>
        )
    }
}

```