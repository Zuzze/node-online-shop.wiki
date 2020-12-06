# 🙅 Data validation in node.js app

## Client-side validation
Improves user experience but does not ensure security as user can manipulate client code. It shows user what went wrong aand guides how to fix errors. You can add dynamic classes via `ejs` to highlight the error views for the user. By default `express-validator` stores errors in array in format [{param: "fieldName",...} ...]
````
 <input class="<%= validationErrors.find(err => err.param === 'email') ? 'invalid' : '' %>" ... />
````
## Server-side validation
Server-side validation is always required to guarantee security. It is not visible for user but done on the background when POST request are sent.

### Installation
````
npm install --save express-validator
````
This package includes [validator.js](https://github.com/validatorjs/validator.js) that has plenty of validators built in like `.isEmail()`, `.isAlphanumeric`, `.isCreditCard`tec

### Add validators into routes
/router/auth.js: add checks into middleware and send errors as part of the request to controller. We can use sanitizers like `normalizeEmail()` and `trim()` to transform all letters to lowercase and remove white spaces.
````
const { check, body } = require("express-validator/check");

...
router.post(
  "/login",
  [
    body("email")
      .isEmail()
      .withMessage("Please enter a valid email address.")
      .normalizeEmail(),
    body("password", "Password has to be valid.")
      .isLength({ min: 5 })
      .isAlphanumeric()
      .trim()
  ],
  authController.postLogin
);
````

### Handle validator errors in controllers
authController: read errors from request
by saving form input into `oldInput`, we can prefill the form again so user does not have to refill everything in case an error occurs
````
const { validationResult } = require('express-validator/check');

exports.postLogin = async (req, res, next) => {
  const email = req.body.email;
  const password = req.body.password;

  // check errors checked by express-validator in /routes/auth
  const errors = validationResult(req);
  if (!errors.isEmpty()) {
    return res.status(422).render("auth/login", {
      path: "/login",
      pageTitle: "Login",
      errorMessage: errors.array()[0].msg,
      oldInput: {
        email: email,
        password: password
      },
      validationErrors: errors.array()
    });
  }

````
### Custom validator
````
check("email").custom((value, { req }) => {
  if (value === 'test@test.com') {
    throw new Error('This email address if forbidden.');
  }
  return true;
});
````