* Redux is a predictable state container for JavaScript apps.
* Have a single source of truth: The state of your whole application is stored in an object tree within a single Redux store.
* If you want to update the state of your Redux application (like you do with setState in React), you need to let Redux know about that with an action.
* To specify how the state tree is transformed by actions, you write pure reducers.
* To communicate to the reducer how to change state, you dispatch actions.
* lodash can help you iterate over objects.
* To normalize data in state, each type of data should have its own key in the state object, each key should store the individual items in an object, with the IDs of the items as keys and the items themselves as the values, any references to individual items should be done by storing the item’s ID, and ideally, keep an array of IDs to indicate ordering.
* One of the first steps when creating a Redux app is setting up the Redux store. You do this with createStore from redux, and it takes the reducer as an argument. You can also pass in initial state here.
* A reducer is just a function that takes in state and action, and returns a new state.
* Every component that talks directly to Redux, whether that is to retrieve state from the store, or to dispatch an action, should be moved to a containers directory.
* Other components, those that do not talk to Redux, should be moved over to a components directory.
* You can use multiple reduces in a redux app, combining them with combineReducers before passing it to createStore.
* It's a good idea to store action type string as constants that you can import to avoid typos.
* 
