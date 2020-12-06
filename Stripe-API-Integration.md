# 💳  Payments using Stripe API

[Stripe](https://stripe.com/) is a payment platform that handles payments on your behalf against a small fee.

You need to create a free account on Stripe and create API key under left panel > Developers > API Key

## How it works
1. Client collects credit card data and sends it to Stripe API
2. Stripe API returns token that can be used to confirm the payment on server side
3. Payment confirmation is sent to Stripe

Install Stripe
````
npm install --save stripe
````

Add this script to a view where you have the pay button
````
<script>
   var stripe = Stripe('pk_test_<rest_of_your_key>');
   var orderBtn = document.getElementById('order-btn');
   orderBtn.addEventListener('click', function() {
      stripe.redirectToCheckout({
         sessionId: '<%= sessionId %>'
      });
   });
</script>
````

Add this to controller where you handle payment (remember Math.round(), otherwise redirect to payment page breaks)
````
const stripe = require("stripe")('sk_test_<rest_of_your_key>);

 return stripe.checkout.sessions.create({
          payment_method_types: ["card"],
          line_items: products.map(p => {
            return {
              name: p.productId.title,
              description: p.productId.description,
              amount: Math.round(p.productId.price * 100),
              currency: "usd",
              quantity: p.quantity
            };
          }),
          success_url:
            req.protocol + "://" + req.get("host") + "/checkout/success", // => http://localhost:3000
          cancel_url:
            req.protocol + "://" + req.get("host") + "/checkout/cancel"
        });
````

Note that in real application it is recommended to use custom success url from stripe using web hooks