# Testing and Deployment
### static rendering
* AWS CloudFront
* the process of taking a client-side JavaScript Framework website and rendering it to static HTML and CSS on the server
## Shallow & Mounting
### Mounting
* the process of outputting the virtual representation of a component into the final UI representation
* In a browser that would mean outputting a React Element into an actual DOM element
### Renderer
* Shallow rendering lets you render a component “one level deep” and assert facts about what its render method returns, without worrying about the behavior of child components, which are not instantiated or rendered. This does not require a DOM.

