# MongoDB
### What is Mongo
* NO SQL
* runs javascript like syntax
* written by developers for developers (easy to use)
* not as good for big data
* good for document storage (content)
### How to use:
##### `show dbs` -> shows databases
##### `use <db>` -> to connect to db
##### `show collections` -> show whats in db
##### use `.find()` to find items
##### mongoose is library we are using to talk to db

### schema example file
###### `'use strict';`
###### `const mongoose = require('mongoose');`
###### `const players = mongoose.Schema({`
###### `name: {type: String, required: true},`
###### `position: {type: String, required: true, uppercase: true, enum: ['p','c','1b','2b','3b']},`
###### `team: {type: String, required: true}`