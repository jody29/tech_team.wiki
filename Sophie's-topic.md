_This topic was chosen by Sophie to implement into the app._

# Topic 8 - Use rate-limiter to protect against brute-force attacks

## About Rate Limiting?
### What is Rate Limiting
Rate limiting is a strategy for limiting network traffic.
Rate limiting is often used to stop bots from negatively impacting a website. Rate limiting can help mitigate bot attacks like: Brute force attacks, DoS and DDoS attacks and Web scraping. It can also protect against API overuse.


### How does Rate Limiting work?
Rate limiting is based on tracking the IP addresses that requests are coming from, and tracking how much time elapses between each request.
A rate limiting solution measures the amount of time between each request from each IP address, and also measures the number of requests within a specified timeframe. A limit is set, 200 requests to the server per minute for example, and any IP address that exceeds that limit will be blocked from making requests for a set period of time. 


![picture rate limiting](https://xtrp.io/api/content/static_files/rate-limiting-and-rate-slowing-down-in-expressjs-in-3-minutes/ratelimit.jpg)


## How we used it
We used the rate-limiter at the log in form. With the npm-package Express Rate Limit, you can set a limit of request that can be done in a certain time.    


The code we used:
``` js
const limiter = rateLimit({
    windowMs: 3 * 60 * 1000, // 3 minutes
    max: 3, // limit is 3, so at the 4th request it will block
    onLimitReached: (req, res, options) => {
        res.render('pages/login', {
            title: 'Login Page',
            message: 'You have sent too manny wrong requests. Please try again in 3 minutes.',
        })
      },
    handler: (req, res, options) => {
        res.render('pages/login', {
            title: 'Login Page',
            message: 'Please try again in 3 minutes.',
        })
      },
  });

router.use('/login',limiter);
```
An explanation:    
* ``windowMs`` is that certain time I was talking about. In this case I set it to 3 minutes.    
* ``max`` is the number of requests that are allowed. In this case 3, so it will block at the fourth request in that certain time.    
* ``onLimitReach`` will execute when the user has reached the limit for the first time.    
* ``handler`` will execute every next time the user sends a request within the same time limit.    
* By saying ``router.use('/login',limiter);``, it only sets a limit to requests that are sent to the ``/login`` URL

## Used sources
* What Is Rate Limiting? | Rate Limiting and Bots. (n.d.). Cloudfare. Retrieved March 25, 2021, from https://www.cloudflare.com/en-gb/learning/bots/what-is-rate-limiting/
* Romualdo, G. (2021, January 11). How to Set Up Rate Limiting and Rate Slowing Down in Express.js. Xtrp. https://xtrp.io/blog/2021/01/11/rate-limiting-and-rate-slowing-down-in-expressjs-in-3-minutes/
* nfriedly. (n.d.). Express Rate Limit. Npm. Retrieved March 25, 2021, from https://www.npmjs.com/package/express-rate-limit