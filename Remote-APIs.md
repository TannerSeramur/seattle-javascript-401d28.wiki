# Remote APIs Notes
### Async Actions
#### Actions
* When you call an asynchronous API, there are two crucial moments in time: the moment you start the call, and the moment when you receive an answer (or a timeout)
* dispatch at least three different kinds of actions
   * An action informing the reducers that the request began
   * An action informing the reducers that the request finished successfully.
   * An action informing the reducers that the request failed.
## Middleware
### Thunk
#### What is thunk? 
* Redux Thunk middleware allows you to write action creators that return a function instead of an action. The thunk can be used to delay the dispatch of an action, or to dispatch only if a certain condition is met. The inner function receives the store methods dispatch and getState as parameters.
