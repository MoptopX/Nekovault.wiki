# Introduction
The [Nekovault.moe](http://nekovault.moe) API allows developers to provide the same features in their applications as we do on the site.

# Using the API
> **WARNING**
>
> The Nekovault.moe API is still in development. Breaking changes may happen with little warning

All API request use the base URL https://api.nekovault.moe/api/{version}/

| Api Version |Status |
|--|--|
| V1 |Pre-Release|

All 3rd-party applications using the API should set a user agent that identifies their application. 
Example: User-Agent: ANekoBot (anekobot.com, v1.2.4)

# Ratelimits
The Nekovault.moe API enforces ratelimits to prevent API abuse. Ratelimit information is provided in the headers of all responses to ratelimited endpoints.

**Examples:**
```
X-RateLimit-Limit: 5
X-RateLimit-Remaining: 3
```
```
X-RateLimit-Limit: 5
X-RateLimit-Remaining: 0
Retry-After: 1354
```
# Authentication
Some requests require authentication. To authenticate with the API you must [create an account](https://nekovault.moe/register) and obtain it's token.

To obtain your token through the API jump to [Auth Routes](https://github.com/MoptopX/Nekovault/wiki/Auth). An easier method is to log in to that account and grab the token from your browser's local storage.

API tokens should be sent in the `Authorization` header of requests.