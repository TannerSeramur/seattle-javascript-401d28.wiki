# Express Notes
### What is Express?
### Express is a light-weight web application framework to help organize your web application into an MVC architecture on the server side
## MiddleWare
### What is middleware?
* Middleware is multipurpose software that provides services to applications outside of what’s offered by the operating system
* `app.use(<MIDDLEWARE HERE>)`
### `next();`
* can be used to jump to that route and skip all routes in between
* `next()` with no arguments says "just kidding, I don't actual want to handle this"
* with arguments ends there.
