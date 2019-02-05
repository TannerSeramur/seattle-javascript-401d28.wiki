# Application State
## Redux....
### What is Redux?
* Redux is an open-source JavaScript library for managing application state. 
* commonly used with React

#### Actions in Redux
* action creator is a function that fires an action
* eg ``` export const changer = type => {
  if (type === "change") {
    return {
      type: "CHANGE"
    };
  }```

#### Reducers in Redux
* all actioncreator => {type: 'CHANGE', payload} => updates redux state => update mapstatetoprops
* usually uses a switch case
* also takes in a initialState

