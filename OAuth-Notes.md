# OAuth
### What is OAuth?
* OAuth (Open Authorization) is an open standard for token-based authentication and authorization on the Internet. OAuth, which is pronounced "oh-auth," allows an end user's account information to be used by third-party services, such as Facebook, without exposing the user's password.
* using another login for yours

### What is it doing?
* giving the server the ability to be you
* Authorization - what you can do
* Authentication - who you are

### Process
#### 1. start at the view
   * ask server to login
#### 2. Node Server
   * doesnt have login but google does so sends to google
#### 3. google 
   * pops up terms of conditions
#### 4. terms of conditions Pop up
   * asks you yes or no to use account
   * hit yes and send back to google
#### 5. google (code exchange server)
   * sends "code" to node server
#### 6. Node Server
   * sends code to google token server to exchange for token
#### 7. google token server
   * sends a token back to node server
#### 8. Node Server
   * sends token to whatever service you are using google plus, facebook, instagram
#### 9. Service
   * uses token to access information (profile, login info)
   * sends info back to node sever
#### 10. Node Server
   * brings info back to server
   * whenever you need more info you need to send req back to service
   * uses single use tokens


