## Components and Props
* Components let you split the UI into independent, reusable pieces, and think about each piece in isolation. 
* components are like JavaScript functions. 
* They accept arbitrary inputs (called “props”) and return React elements describing what should appear on the screen.

## Composing Components
* Components can refer to other components in their output.
* Class components should always call the base constructor with props.

## Props are Read-Only
* Whether you declare a component as a function or a class, it must never modify its own props.

* All React components must act like pure functions with respect to their props.

## State and Lifecycle
* State is similar to props, but it is private and fully controlled by the component.

## Adding Lifecycle Methods to a Class
* In applications with many components, it’s very important to free up resources taken by the components when they are destroyed.

## The Data Flows Down
* Neither parent nor child components can know if a certain component is stateful or stateless, and they shouldn’t care whether it is defined as a function or a class.
* This is why state is often called local or encapsulated.
* It is not accessible to any component other than the one that owns and sets it.


## Handling Events
* React events are named using camelCase, rather than lowercase.
* With JSX you pass a function as the event handler, rather than a string.


## Forms

* Controlled Components- In React, mutable state is typically kept in the state property of components, and only updated with setState().

* Handling Multiple Inputs- When you need to handle multiple controlled input elements, you can add a name attribute to each element and let the handler function choose what to do based on the value of event.target.name.


