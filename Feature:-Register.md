_This part of the app was worked on by Djescho_

# Register

**Job story this feature solved**     
When I want to use the app, I want to create an account, so I can start matching with people

When designing our login form there were a few things I had to keep in mind. First we needed to have very clear what kind of data needed for the user to get the app working. This were things like deciding on what properties we would our users, and how personalized the accounts were going to be.
Then it was time to impliment the Spotify API. The form takes the input (their favourite songs) from the user, and when the form gets submitted it will be transformed into fully fledged song objects. The user can interact with these on the profile page. On that same time, the enter in in password will het hashed.
To make it possible to set a profile image, i've added in the abilty to add a photo when singing up, and editing your account. To store this data in the database, it's being encoded so the image can be stored as a very long string (buffer object).
The entire form, forms the users profile as an object.


**Other functions on this page**
* Spotify API
* Password Hash
* Multer

**Image**   

![Schermafbeelding 2021-03-29 om 17 51 18](https://user-images.githubusercontent.com/70486952/112863730-7027bf00-90b7-11eb-9026-1b4f406f7bec.png)