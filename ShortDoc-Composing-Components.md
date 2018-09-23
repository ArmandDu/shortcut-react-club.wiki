# Composing Components

## Usage
In the same fashion as in HTML, you can combine your components to build a complex and flexible User Interface.

In fact in React, if you have already nested HTML elements inside a component, you've already composed components (an HTML element in React(DOM) is just a "built-in" component). Using custom components works just the same:

```javascript
//components/TodoList.js
import React, { Component } from "react"
import MyCheckBox from "./MyButton"
import TodoItem from "./TodoItem"

//We create components to avoid duplication
//We combine components to build more complex components

export class TodoList extends Component {
    render()  {
        const { todos } = props;

        return (
            <ul>
                {todos.map(todo => (
                    <li key={todo.id}>
                        <TodoItem todo={todo} />
                        <MyCheckBox checked={todo.checked} />
                    </li>
                ))
            </ul>
        )
    }
}
export default TodoList;
```

```javascript
//components/TodoApp.js
import React, { Component } from "react"
import TodoList from "./TodoList"

export class TodoApp extends Component {
    render()  {
        return (
            <div>
                <h1><My Todo App !/h1>
                <main>
                    <TodoList todos={[]} />
                </main>
                </footer>
                    {/*...*/}
                </footer>
            </div>
        )
    }
}
export default TodoApp;
```
