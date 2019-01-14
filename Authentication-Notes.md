# Authentication Notes
## Authentication vs Authorization
### Authentication
* who you are
### Authorization
* what you can do
##
## Auth-Server
### creates a account
* `app.post('/signup', callback)`
* get good info
   * require username
   * require password
   * require email
### Passwords
* hashing - takes you password and encrypts it with a random code
   * B-crypt
      * encrypts password
   * salt/secret
      * adds a secret code to front and back of encrypted password
### Token - like your key 🔑
* sends the user back token
* JWT - Json web token
### Sign-in
* `post('/signin', callback)`
   * get username + password
   * validate
   * return a token
   * creating a session
### server.js
* `app.use(authRouter)`
   * authRouter
      * post/signin
      * post/signup
* usermode
   * schema

