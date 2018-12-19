# Inheritance
## Delegation / Differential Inheritance
* delegate prototype is an object that serves as a base for another object
*  can preserve memory
* When you try to access a property on the new object, it checks the object’s own properties first. If it doesn’t find it there, it checks the `[[Prototype]]`, and so on up the prototype chain until it gets back to `Object.prototype`, which is the root delegate for most objects# ## ### 
* ![](https://cdn-images-1.medium.com/max/2000/1*wgVmoipm1IhKMDluvwuW4Q.png)
### factory functions
* used like a constructer function to create stuff
* don't have to use `new`
* `this` doesn't refer to the new object 
* You can return any object, and use any prototype 


