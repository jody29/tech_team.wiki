_This part of the app was worked on by Djescho Mananga

# Spotify API

Our app is all about connecting people through their taste in music. To achieve this we've matched people based on their prefered music genres, but we wanted to take it a step further. We wanted the abiltiy for user to add their favourite music to their profiles. To make this feature dynamic, we wanted to make use of an API that would be able to provide us with cover art and track links, to add to the users profile page. 

For this feature we've written the following jobstory: **_"When users are creating and editing their profiles, they have the abiltity to add and remove songs, to and from their profile page." _**

Our first step to make this feature a reality was picking the correct API. We have chosen to use a Spotify API. Currently Spotify has the biggest userbase (35%), compared to other competitors like Apple Music(19%) or Amazon (11%). Thats why we've chosen Spotify as our streaming service provider. Now that we've decided what platform we're gonna use, it's time for me to find an API for that. I went on npmjs to find the 'node-spotify' API. It was the most used one and seemed quite simple to work with. Due to me not having much experience in coding, it seemed quite safe to choose the most populair one in case something went wrong; populair packages, have great support. To install this package you run the following script in your terminal: 

```
npm i spotify
```

Now that i have the api installed, it's time to find out how it works. To start i had to crate a Spotify developer account to get a client and api key. These are needed to get authorization to Spotifys music database. To start I sketched a simple step by step plan to figure out what kind of data we would receive (as input), and what kind of data we needed to pull and send back (the output). The image below will show you what our program does on each moment, and each division is explained in the chapters below the image.

![First we have the input, this will come form a sumitted form and needs to be procesed before entering the API. Then we need to preform a search function on all of the songs. For each song, a new object is created containing the title, cover art, artist(s) and Spotify link. Finaly this data needs to be added to the user profile which needs to be uploaded to our database.](URL)

## Input

The first challenge was to figure out how the data would enter the API. In our front-end side javascript we wrote a piece of code that wil create an input element inside our form. This input element contains the song title + the artist, received as input from the user. When the form gets submitted, this data wil enter our search function as an array, or as a string. We have to account for BOTH, because multiple songs (an array) require a loop to create a separate object for each song.  So, every song will individually get fed into a search function, which in its turn will return a result. These results are the exact same results you'll get when searching a song on your phone, I just get it in code format. That sounds easy enough right, but here is where it gets complicated. The code Spotify returns after sending a request, is a complicated structure of nested objects and arrays that have to be filterd.

![JS Diagam](https://user-images.githubusercontent.com/70486952/112867672-7d46ad00-90bb-11eb-8497-ab3dd4806615.png)

## Tansformation and Filtration

Now that I got the search results in, it's time to start selecting the data that we want to save in our final song object. The first thing that we have to realise here, is that we have asked the user to enter in **both** the song title, als well as the song artist. This means that if the song exist on Spotify, the **first** result we'll pick is very likely the song we're looking for. Thats why the first step is storing that first result inside of a variable. Getting the title, link and cover art through some careful array and object selection was pretty easy, but getting the artists are a compeltely different story. 

I thougth that Spotify would store a tracks artists in an array; they did, but they store every artist as a separate object in an array. This ment two things. First I had to check if a song has multiple artists, by checking the array that holds the artists. Second, I had to loop through this array and had to pull the individual artists from their objects, adding their name as a string value to a new array. Eventualy I managed to export the final song object and adding it to a user song array, containing all of the users song objects.

![Input Diagram – 1](https://user-images.githubusercontent.com/70486952/112867565-5e481b00-90bb-11eb-9ba6-f72ef6eea0e6.png)

## Output

Now it's time to show the user their added songs. Before a profile change gets submitted to the database, the full array of song objects gets added to the user profile object. When users load their (or someone elses) profile pages, i've used EJS loops and data filtration to display the song title, artists and cover art as a list on their screen. These list items are tapable, and will open the corresponding Spotify link, supercool for checking out someone else their tunes. I've made a little diagram underneath here to make it more clear how the page rendering works.