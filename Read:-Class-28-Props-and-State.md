* React components with state render UI based on that state. When the state of components changes, so does the component UI.
* Use setState() to update the state. It's illegal to simply reassign the values (react won't know to update the DOM).
* When you update state, React knows which changes to implement and will only update the parts of the DOM where necessary.
* You can pass functions to setState as well as objects.
* State doesn't get updated until the component has been rerendered, so you have to use an updater function within set state sometimes.
* Because a functional component is just a plain JavaScript function, you cannot use setState() in your component without the useState hook.
* Another feature which you cannot use in functional components are lifecycle hooks without the useEffect hook.
* You should use functional components if you are writing a presentational component which doesn’t have its own state or needs to access a lifecycle hook.
* React events are named using camelCase, rather than lowercase.
* With JSX you pass a function as the event handler, rather than a string.
* When using React you should generally not need to call addEventListener to add listeners to a DOM element after it is created. Instead, just provide a listener when the element is initially rendered.
* 