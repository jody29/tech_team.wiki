_This topic was chosen by Bas to implement into the app._

## What is password hashing?
When a password as been `hashed` it means that the original text has been scrambled into a long string of random characters.

## What is salting?
When you `Salt` a password it is just simply adding a unique string of characters. The `salt` is typically placed before the `hash`.

## why hashing or salting a password?
You can protect a user's data by hashing or salting it into a database. This will protect the application from attacks by hackers or others. So even when people get access to the database they still won't know the password.

**Example:**
```
normal password: ABC123!
hashed password: $2b$10$AEZ5xzNYLbvkww/JX/uVF.cDtF065VaiMTRRyo1bT1nvi3Q5yIfyW
```
## Which hashing method / package do we use in our app?
We researched 3 different hashing methods packages to use for our app.
1. password-hash
2. Bcrypt
3. Scrypt

The problem with password-hash and Scrypt is that it is both deprecated and Bcrypt is not. Bcrypt is downloaded more than 700.000 times on NPM and was last updated a month ago(26/02/21). So besides it's popularity what else does Bcrypt have to offer?
Bcrypt can expand what is called it's `Key Factor` to compensate for increasingly more powerful computers and effectively slow down it's hashing speed. Changing this factor influences the hash outputs which makes Bcrypt extremely resistant to rainbow table* based  attacks.  
_* A rainbow table is a simple table with the most common hashed passwords, it can be used to crack passwords_

## How to use it?
As all packages on NPM you first have to install the package via NPM. You can do this with:

```npm i bcrypt```

It is recommended by the documentation of bcrypt to use async. At the top of the file we define the variable bcrypt and make another variable for the saltrounds. 
 
**Example:**
```javascript
const bcrypt = require('bcrypt');
const saltRounds = 10;
```
### To hash a password
technique 1 (generate a salt and hash on separate function calls)

```javascript
bcrypt.genSalt(saltRounds, function(err, salt) {
    bcrypt.hash(myPlaintextPassword, salt, function(err, hash) {
        // Store hash in your password DB.
    });
});
```

technique 2 (auto-gen a salt and hash)

```javascript
bcrypt.hash(myPlaintextPassword, saltRounds, function(err, hash) {
    // Store hash in your password DB.
});
```
### How to check a password
You can check if the filled in (plain text) password matches the hashed password in the database. To do this you have to use the `compare` function from bcrypt.  

**Example:**
```javascript
// Load hash from your password DB.
bcrypt.compare(myPlaintextPassword, hash, function(err, result) {
    // result == true
});
bcrypt.compare(someOtherPlaintextPassword, hash, function(err, result) {
    // result == false
});
```
