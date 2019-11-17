* To change something in the state, you need to dispatch an action. An action is a plain JavaScript object that describes what happens.
* We use a reducer, a function that takes state and action as arguments and returns the next state of the app, to handle actions.
* Actions are payloads of information that send data from your application to your store. They are the only source of information for the store. You send them to the store using store.dispatch().
* Action creators are exactly that—functions that create actions. It's easy to conflate the terms “action” and “action creator”, so do your best to use the proper term. In Redux, action creators simply return an action.
* It's a good idea to normalize your state as much as possible.
* Things you should never do inside a reducer:
Mutate its arguments;
Perform side effects like API calls and routing transitions;
Call non-pure functions, e.g. Date.now() or Math.random().