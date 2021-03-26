_This part of the app was worked on by Bas_

` Job story:  When I have created an account, I want to log in, so I can find new matches.`

## Login
When the user opens the application the first screen that he or she will see will be the login screen. If a user has not yet have an account it can make one through the register [Read more about the register](https://github.com/jody29/tech_team/wiki/Feature:-Register).  

If the user already has an account on the application then he or she can login with their username and password. When the user logs in to their account then their data will be stored into a session cookie.

### session cookies
You can store user data into a session or cookie that will run in the browser. For this application we use the web app framework `express`. Express comes with middleware modules like `body-parer`, `multer`, `session` and others. We can use the `express-session` middleware to store data.  
A big heads up about this because the data is **_not_** saved in the cookie itself, just the session ID. The data from the session is stored server-side.

### How to use it
To get the session to work is really easy. First like every other package on NPM you have to to install it. You can do so by typing `npm i express-session`. After you installed the package you need to declare the variable in your files.

**Example:**
```javascript
const session = require('express-session')
```
After you installed the package we need to type a few lines to use the session. The session takes a bunch of different options. The 3 that we used are `secret`, `resave` and `saveUninitialized`.

The `secret` option is a key that we want to keep secret and this will encrypt all the information. We chose to get this key from our `environment variables`. The longer and more random the key is the more secure it will be.   
The `resave` option is an option that asks if we should resave our session variables if nothing has changed. This option can be filled in as a boolean with false or true.  
the `saveUninitialized` option is an option that asks if we want to have an empty value in the session if there is no value.