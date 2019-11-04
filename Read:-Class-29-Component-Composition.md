* The component lifecycle has 3 stages - mounting, updating, and removing. 
* A higher-order component is a function that takes a component and returns a new component.
* The only way you should change state is via the setState method.
* The React context API allows you to create global context objects that can be given to any component you make. This allows you to share data without having to pass props down all the way through the DOM tree.
* You can render lists of items by mapping through the array and returning a JSX element for each item, then rendering that list of elements.
* A “key” is a special string attribute you need to include when creating lists of elements.
* this.props.children is used to display whatever you include between the opening and closing tags when invoking a component.
* In HTML, form elements such as <input>, <textarea>, and <select> typically maintain their own state and update it based on user input. In React, mutable state is typically kept in the state property of components, and only updated with setState().
* We can combine the two by making the React state be the “single source of truth”. Then the React component that renders a form also controls what happens in that form on subsequent user input. An input form element whose value is controlled by React in this way is called a “controlled component”.
