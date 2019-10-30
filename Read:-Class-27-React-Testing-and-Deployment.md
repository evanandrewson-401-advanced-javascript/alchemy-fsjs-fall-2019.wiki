* Conceptually, components are like JavaScript functions. They accept arbitrary inputs (called “props”) and return React elements describing what should appear on the screen.
* When React sees an element representing a user-defined component, it passes JSX attributes to this component as a single object. We call this object “props”.
* Components can refer to other components in their output. This is handy for having one App component that calls all the rest of your components.
* All React components must act like pure functions with respect to their props.
* Conditional rendering in React works the same way conditions work in JavaScript. Use JavaScript operators like if or the conditional operator to create elements representing the current state, and let React update the UI to match them.
* You can use variables to store elements. This can help you conditionally render a part of the component while the rest of the output doesn’t change.
* You can embed the JavaScript logical && operator. It can be handy for conditionally including an element.
* Another method for conditionally rendering elements inline is to use the JavaScript conditional operator condition ? true : false.
* In rare cases you might want a component to hide itself even though it was rendered by another component. To do this return null instead of its render output.
* To run typechecking on the props for a component, you can assign the special propTypes property:
* With PropTypes.element you can specify that only a single child can be passed to a component as children.
* You can define default values for your props by assigning to the special defaultProps property:
* Snapshot tests are a very useful tool whenever you want to make sure your UI does not change unexpectedly.
* Shallow rendering is useful to constrain yourself to testing a component as a unit, and to ensure that your tests aren't indirectly asserting on behavior of child components.
* Use enzyme's render function to generate HTML from your React tree, and analyze the resulting HTML structure.
* Full DOM rendering is ideal for use cases where you have components that may interact with DOM APIs or need to test components that are wrapped in higher order components.