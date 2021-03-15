# Bowhead setup guide

To use Bowhead you will need to create a project on Google Firebase, provision a Firestore database for the application to use, create a Stripe account and project for your Saas product, create an account with a hosting provider for you frontend application and backend API endpoint, and finally provide authentication credentials for each of these services. This setup is specific to every user which is why you must complete these steps yourself, if there was an easy way for me to do this for you I would. If your still interested in using Bowhead read on.

## Deploying Bowhead functions

In the demo Bowhead deployment https://sad-tereshkova-9a21f9.netlify.app/ we use Netlify to host our application and to host the API endpoints required for Bowhead to work correctly. For this demo the endpoints are written as server-less functions but you can deploy your own functions on a NodeJS backend or something similar if you like. Here I will describe the logic of each of the required endpoints, how you deploy them is your choice, Bowhead only requires the API endpoint urls during configuration.

- Bowhead functions utility file

```javascript
import BowheadFunctions from '@mortond/bowhead-functions'

const config = {
    firebase: {
        projectId: process.env.FIREBASE_PROJECT_ID,
        privateKey: process.env.FIREBASE_PRIVATE_KEY,
        clientEmail: process.env.FIREBASE_CLIENT_EMAIL,
        databaseProductionUrl: process.env.FIREBASE_FIRESTORE_PROD_DATABASE_URL,
    },
    stripe: {
        stripeWebhookSigningSecret: process.env.STRIPE_WEBHOOK_SIGNING_SECRET,
        stripeSecretKey: process.env.STRIPE_SECRET_KEY
    }
}

const bowhead = new BowheadFunctions(config);
export { bowhead };
```

This file encapsulates creating a new instance of `BowheadFunctions` passing in the required configuration details. This instance of `BowheadFunctions` is used across each of our API endpoints. 

- `webhook-stripe.js`

```javascript
import { bowhead } from '../utils/bowhead'

exports.handler = async (event, context, callback) => {
  const stripeSignature = event.headers['stripe-signature'];

  return await bowhead.webhookStripe({ stripeSignature, rawBody: event.body })
    .then(() => {
      callback(null, { statusCode: 200 })
    }).catch(error => {
      callback(error, { statusCode: 400 })
    });
}
```
This API endpoint receives updates from the Stripe service when a users subscription status changes. The `BowheadFunctions` instance then handles the logic to update the Firestore database which will update the users UI as required. 

- `create-stripe-checkout-session.js`

```javascript
import { bowhead } from '../utils/bowhead'

exports.handler = async (event, context, callback) => {
    const data = JSON.parse(event.body);
    return await bowhead.createStripeCheckoutSession({ token: event.queryStringParameters.token, data })
        .then((result) => {
            callback(null, { statusCode: 200, body: JSON.stringify(result) })
        }).catch(error => {
            callback(error, { statusCode: 400 })
        });
}
```
This API endpoint is used by Bowhead to create a Stripe checkout session when a user is signing up to a specific subscription plan. 

- `create-stripe-customer-portal-session.js`

```javascript
import { bowhead } from '../utils/bowhead'

exports.handler = async (event, context, callback) => {
    const data = JSON.parse(event.body);
    return await bowhead.createStripeCustomerPortalSession({ token: event.queryStringParameters.token, data })
        .then((result) => {
            callback(null, { statusCode: 200, body: JSON.stringify(result) })
        }).catch(error => {
            callback(error, { statusCode: 400 })
        });
}
```
This API endpoint handles the customer session portal where users can modify their Stripe subscription, for example they can move from a Basic plan to a Pro plan. Stripe manages this portal and any changes made will be picked up the webhook endpoint above.

- `delete-stripe-customer.js`

```javascript
import { bowhead } from '../utils/bowhead'

exports.handler = async (event, context, callback) => {
    const data = JSON.parse(event.body);
    return await bowhead.deleteStripeCustomer({ token: event.queryStringParameters.token, data })
        .then(() => {
            callback(null, { statusCode: 200 })
        }).catch(error => {
            callback(error, { statusCode: 400 })
        });
}
```

Users have the option to delete their account which means that Bowhead must handle deleting their Stripe subscription data and update the Firestore database. 

Once each of these API endpoints are deployed you must provide the details to Bowhead through the configuration object. 

```javascript
  const bowheadConfig = {   
    // These APIs are required for Bowhead to manage a users stripe subscription
    api: {
      deleteStripeCustomer: process.env.REACT_APP_BOWHEAD_API_DELETE_STRIPE_CUSTOMER,
      createStripeCustomerPortalSession: process.env.REACT_APP_BOWHEAD_API_CREATE_STRIPE_CUSTOMER_PORTAL_SESSION,
      createStripeCheckoutSession: process.env.REACT_APP_BOWHEAD_API_CREATE_STRIPE_CHECKOUT_SESSION
    },    
  }

  pluginRegistry.register('configuration-bowhead', {
    type: PLUGIN_TYPES.CONFIGURATION_BOWHEAD,
    config: bowheadConfig
  })
```

You may have noticed that all of the configuration details for Firebase, Firestore, and Stripe are stored as environment variables. Here is an example of the `env` file for the demo application: 

```properties
REACT_APP_BOWHEAD_API_DELETE_STRIPE_CUSTOMER=/.netlify/functions/delete-stripe-customer
REACT_APP_BOWHEAD_API_CREATE_STRIPE_CUSTOMER_PORTAL_SESSION=/.netlify/functions/create-stripe-customer-portal-session
REACT_APP_BOWHEAD_API_CREATE_STRIPE_CHECKOUT_SESSION=/.netlify/functions/create-stripe-checkout-session
```
There is no need to specify the Stripe webhook API endpoint here because the application itself does not use it, Stripe will send requests to the deployed webhook which will then connect directly to Firebase and Firestore to update user details.

It is important that these environment variables are not exposed in your GitHub repos or delivered to a users browsers. These are backend API endpoints and so these environment variables should be configured on your deployment environments console for production.

**Once you have deployed these Bowhead API endpoints and provided the required configuration details when intialising Bowhead in your application you no longer need to worry about them. These endpoints are only used by Bowhead and do not require any interaction from you going forward**

## Configuring application name and production URL

## Configuring Bowhead Stripe APIs

## Configuring Firebase

## Configuring Firestore

