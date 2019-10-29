* Instead of artificially separating technologies by putting markup and logic in separate files, React separates concerns with loosely coupled units called “components” that contain both.
* JSX is a syntax extension to JavaScript.
* You can put any valid JavaScript expression inside the curly braces in JSX.
* After compilation, JSX expressions become regular JavaScript function calls and evaluate to JavaScript objects. This means that you can use JSX inside of if statements and for loops, assign it to variables, accept it as arguments, and return it from functions.
* You may use quotes to specify string literals as attributes in JSX.
* You may also use curly braces to embed a JavaScript expression in an attribute.
* JSX uses camelCase.
* If a tag is empty, you may close it immediately with />
* JSX tags may contain children.
* It is safe to embed user input in JSX.
* Babel compiles JSX down to React.createElement() calls.
* To render a React element into a root DOM node, pass both to ReactDOM.render().
* React elements are immutable. Once you create an element, you can’t change its children or attributes.
* React DOM compares the element and its children to the previous one, and only applies the DOM updates necessary to bring the DOM to the desired state.
* 