# Topic 8 - Use rate-limiter to protect against brute-force attacks

## About Rate Limiting?
### What is Rate Limiting
Rate limiting is a strategy for limiting network traffic.
Rate limiting is often used to stop bots from negatively impacting a website. Rate limiting can help mitigate bot attacks like: Brute force attacks, DoS and DDoS attacks and Web scraping. It can also protect against API overuse.


### How does Rate Limiting work?
Rate limiting is based on tracking the IP addresses that requests are coming from, and tracking how much time elapses between each request.
A rate limiting solution measures the amount of time between each request from each IP address, and also measures the number of requests within a specified timeframe. A limit is set, 200 requests to the server per minute for example, and any IP address that exceeds that limit will be blocked from making requests for a set period of time. 


![picture rate limiting](https://xtrp.io/api/content/static_files/rate-limiting-and-rate-slowing-down-in-expressjs-in-3-minutes/ratelimit.jpg)


## How we are going to use it
### At the log-in form


## Used sources
* https://www.cloudflare.com/en-gb/learning/bots/what-is-rate-limiting/
* https://xtrp.io/blog/2021/01/11/rate-limiting-and-rate-slowing-down-in-expressjs-in-3-minutes/
* https://www.npmjs.com/package/express-rate-limit