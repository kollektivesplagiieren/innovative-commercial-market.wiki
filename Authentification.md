# Strategies

## PassportJS with JWT

Now here is how everything is going to work:

* When the user logs in, the backend creates a signed token and returns it in response
* The client saves the token locally (typically in localStorage) and sends it back in every subsequent request that needs authentication
* All requests needing authentication pass through a middleware that checks the provided token and allows the request only if the token is verified

# References

* PassportJS with JWT: https://medium.com/front-end-weekly/learn-using-jwt-with-passport-authentication-9761539c4314