# Templating Engine: EJS

## What is a templating engine?
A templating engine allows you to make HTML pages dynamic. Take a profile page for example. You want every user to have a profile, but you do not want to make a profile page for hundreds of users. With a templating engine, you do not have to do this.    

You write what the dynamic HTML-parts are and what data you want there. The templating engine combines the data and the template, and renders it as an HTML-page in your browser. How cool is that?!

![templating engine image](https://nift.dev/images/template.png)

## EJS

[EJS](https://ejs.co/) is a templating engine. We use it in our project on almost (if not) every page. We chose this engine, because we all worked with it before. It is super simpel to use when you understand the syntax. As a beginner you could even start with just plain HTML in a ``.ejs`` file and work from there. 

Here are some syntax examples of the code of our project    
**Example 1:** 
``` js
<h1><%= title %></h1> 
```
```js
res.render('pages/login', {
   title: 'Login Page'
})
```
With this code you say that the ``<h1>`` is dynamic. You give the dynamic part a name (in this case 'title') and in de server you give it a value. 

**Example 2:** 
```js
<%- include('../partials/header') %>
```
This is called an include. With this code you say that the template has to find the code in the ``header.ejs`` file. It loads the ``header.ejs`` code in the template as if you write it in the same file. You can use this for parts of code that you use on multiple pages. With the partial, you only have to write it once and just put the partial link on every page.

**Example 3:**
```js
<h1><%= data.Firstname %> <%= data.Lastname %></h1>
```
```js
res.render('pages/profile', {
   data: results,
   title: 'Profile',
})
```
With this code, you get data from your database. ``results`` is the result of what data you ask from the database. This is a object most of the time. So when you say ``data.Firstname`` you take the value of ``Firstname`` out of the object ``data``.

![EJS logo image](https://www.veracode.com/sites/default/files/styles/blog_post_resize_960/public/blog-secure-dev-context-matters-nodejs-templates.jpg?itok=BtIs8vrV)

## Used Sources
* Ham, N. (z.d.). How to use template languages. Nift. Geraadpleegd op 25 maart 2021, van https://nift.dev/docs/template_languages.html
* Mistry, B. (2018, 15 augustus). Node.js Template Engines: Why Default Encoders Are Not Enough. Vera Code. https://www.veracode.com/blog/secure-development/nodejs-template-engines-why-default-encoders-are-not-enough
* Eernisse, M. (z.d.). What is EJS. EJS.co. Geraadpleegd op 25 maart 2021, van https://ejs.co/