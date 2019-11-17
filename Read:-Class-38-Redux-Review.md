* While effective, using Object.assign() can quickly make simple reducers difficult to read given its rather verbose syntax. An alternative approach is to use the object spread syntax recently added to the JavaScript specification. It lets you use the spread (...) operator to copy enumerable properties from one object to another in a more succinct way.
* Redux architecture revolves around a strict unidirectional data flow.
* The data lifecycle in any Redux app follows these 4 steps:
1. You call store.dispatch(action).
2. The Redux store calls the reducer function you gave it.
3. The root reducer may combine the output of multiple reducers into a single state tree.
4. The Redux store saves the complete state tree returned by the root reducer.
* As your app grows more complex, you'll want to split your reducing function into separate functions, each managing independent parts of the state.
* The combineReducers helper function turns an object whose values are different reducing functions into a single reducing function you can pass to createStore.
* The resulting reducer calls every child reducer, and gathers their results into a single state object. The state produced by combineReducers() namespaces the states of each reducer under their keys as passed to combineReducers().
* A popular convention is to name reducers after the state slices they manage, so you can use ES6 property shorthand notation: combineReducers({ counter, todos }). This is equivalent to writing combineReducers({ counter: counter, todos: todos }).
