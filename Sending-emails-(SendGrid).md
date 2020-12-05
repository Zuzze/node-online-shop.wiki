### 1. ✉️ Create SendGrid account and API key
[SendGrid](https://sendgrid.com/) is mail server provider that lets you send emails from your node.js app. First, create Sendgrid account if you don't have one yet and create first email sender there. 

Then select _Settings_ from left panel and click _API keys_ => Create API Key. Add any name to your key and select "Full access".

### 2. Install nodemailer
```
npm install --save nodemailer nodemailer-sendgrid-transport
```

### 3. Config and use API
````
const nodemailer = require("nodemailer");
const sendgridTransport = require("nodemailer-sendgrid-transport")

const transporter = nodemailer.createTransport(
  sendgridTransport({
    auth: {
      api_key: process.env.SENDGRID_API_KEY
    }
  })
);

transporter.sendMail({
   to: email,
   from: "zuzzetech@gmail.com",
   subject: "Welcome",
   html: "<h1>Thank you for joining <3 </h1>"
})
````