* Hooks are a new addition in React 16.8. They let you use state and other React features without writing a class.
* useState is a Hook. We call it inside a function component to add some local state to it. React will preserve this state between re-renders. useState returns a pair: the current state value and a function that lets you update it. You can call this function from an event handler or somewhere else. It’s similar to this.setState in a class, except it doesn’t merge the old and new state together.
* The only argument to useState is the initial state. 
* The array destructuring syntax lets us give different names to the state variables we declared by calling useState.
* The Effect Hook, useEffect, adds the ability to perform side effects from a function component. It serves the same purpose as componentDidMount, componentDidUpdate, and componentWillUnmount in React classes, but unified into a single API. 
* You can use more than a single effect in a component.
* Only call Hooks at the top level. Don’t call Hooks inside loops, conditions, or nested functions.
* Only call Hooks from React function components. Don’t call Hooks from regular JavaScript functions.
* You can call hooks in your own custom hooks.
* Hooks are a way to reuse stateful logic, not state itself.
* By using the useEffect Hook, you tell React that your component needs to do something after render.
* If your effect returns a function, React will run it when it is time to clean up.