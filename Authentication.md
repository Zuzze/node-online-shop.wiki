# 🔒 Authentication
Things to take into account when designing full-stack node.js authentication system

## 🍪 Cookies and sessions
**Cookies** are tool to save data on _client-side_ (in browser)

- Pro: Cookies can be used to share data globally without exposing global data to users.
- Con: You can manipulate cookies inside browser so sensitive data should not be stored in cookies but works for analytics tracking etc

```
res.setHeader('Set-Cookie', 'loggedIn=true; Max-Age: 1000')

req.get('Cookie')
```

**Sessions** are tool to save data on _server-side_. Use sessions for sharing data across requests scoping data for a specific user without exposing data for other users

```
npm install --save express-session
npm install --save connect-mongodb-session
```

app.js
```
const express = require("express");
app.use(
  session({
    secret: "my secret",
    // saves only if sth is changed
    resave: false,
    saveUninitialized: false,
    store: store
  })
);
```

authenticate user (login)
```
req.session.isLoggedIn = true;
      req.session.user = user;
      req.session.save(err => {
        console.log(err);
        res.redirect("/");
      });
```

destroy session after user disconnected (logout)
```
req.session.destroy()
```

## 🔑 bcrypt - Password encryption
[bcrypt](https://www.npmjs.com/package/bcrypt) is a npm library to help you hash passwords. In production environment, one should never have passwords as human readable strings to ensure security.

## 👊 csurf - protection agains CSRF attacks
[csurf](https://www.npmjs.com/package/csurf)