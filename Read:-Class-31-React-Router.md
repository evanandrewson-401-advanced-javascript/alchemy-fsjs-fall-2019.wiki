* The <BrowserRouter> should be used when you have a server that will handle dynamic requests (knows how to respond to any possible URI), while the <HashRouter> should be used for static websites (where the server can only respond to requests for files that it knows about).
* Each router creates a history object, which it uses to keep track of the current location 1 and re-render the website whenever that changes.
* Router components only expect to receive a single child element.
* The <Route> component is the main building block of React Router. Anywhere that you want to only render content based on the location’s pathname, you should use a <Route> element.
* A <Route> expects a path prop, which is a string that describes the pathname that the route matches. When the current location’s pathname is matched by the path, the route will render a React element. When the path does not match, the route will not render anything.
*  You can use the <Switch> component to group <Route>s. The <Switch> will iterate over its children elements (the routes) and only render the first one that matches the current pathname.
* Exact is used to state that that route should only match when the pathname matches the route’s path exactly.
* Sometimes there are variables within a pathname that we want to capture. We can do this by adding path params to our route’s path string.
* When clicking a <Link> component, the URL will be updated and the rendered content will change without reloading the page.
* 