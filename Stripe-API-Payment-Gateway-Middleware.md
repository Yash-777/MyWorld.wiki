#### [Developer resources](https://docs.stripe.com/development)
Learn how to use SDKs, API keys, and integration tools.

##### [Set up your development environment](https://docs.stripe.com/get-started/development-environment?lang=java)
Get familiar with the Stripe CLI and our server-side SDKs.

Stripe’s **`server-side SDKs`** and **`command-line interface (CLI)`** allow you to interact with Stripe’s REST APIs. Start with the Stripe CLI to streamline your development environment and make API calls.

_**`Use the SDKs to avoid writing boilerplate code`**_. To start sending requests from your environment, choose a language to follow a quickstart guide.

[**stripe-java**](https://github.com/stripe/stripe-java) Java client library for the Stripe API.

Runtime & Framework

We support LTS versions of the JDK. Currently, that's Java versions:
```
REQUIRED:
├─ Java 8+ (Java 8, 11, 17 all supported)
│  └─ LTS versions recommended: (LTS for stability)
│     ├─ Java 11 LTS (Long Term Support)
│     ├─ Java 17 LTS (Latest LTS)
│     └─ Java 8: Yes, supported but older
```

**Maven users**: Add this dependency to your project's POM:
```xml
<dependency>
  <groupId>com.stripe</groupId>
  <artifactId>stripe-java</artifactId>
  <version>32.1.0</version>
</dependency>
```

**Configuring automatic retries**: The library can be configured to automatically retry requests that fail due to an intermittent network problem or other knowingly non-deterministic errors. This can be enabled globally:
```java
StripeClient client = StripeClient.builder()
        .setMaxNetworkRetries(2)
        .build();
```

##### [Authentication](https://docs.stripe.com/api/authentication?lang=java)

The Stripe API uses [API keys](https://docs.stripe.com/keys) to authenticate requests. You can view and manage your API keys in [the Stripe Dashboard](https://dashboard.stripe.com/login?redirect=/apikeys).

**Test secret keys have the prefix `sk_test_`** and **live mode secret keys have the prefix `sk_live_`**. Alternatively, you can use [restricted API keys](https://docs.stripe.com/keys#limit-access) for granular permissions.

[Best practices for managing secret API keys](https://docs.stripe.com/keys-best-practices)

Secret API keys are a form of account credentials, like a username and password. Unlike publishable keys, which are safe to include in webpages and apps, secret keys must stay in your server environment. If an unauthorized party obtains your secret API key, they can make unauthorized charges, access customer data, or disrupt your integration.

> **Best practice:** Never expose secret or restricted API keys in source code or client-side applications; store them securely using a server-side [secrets vault](https://docs.stripe.com/keys-best-practices#use-a-secrets-vault) or environment variables instead.
> * Rotate secret API keys periodically: Define and practice a process for [rotating your Stripe API keys](https://docs.stripe.com/keys#rolling-keys). Periodic rotation confirms that you know where each key is used and that your team can replace a key on short notice.

Use your API key by passing it when creating [StripeClient](https://docs.stripe.com/sdks/server-side#stripeclient). The client then automatically sends this key in each request.

```java
// Initialize StripeClient - Test mode key; don't put live keys in code. use secrets-vault/environment-variables
StripeClient client = new StripeClient("sk_test_tR3PYbcVNZZ796tH88S4VQ2u");.
```

**Customize API access with restricted API keys**: Instead of using secret API keys with broad access, create [restricted API keys](https://docs.stripe.com/keys/restricted-api-keys) to assign specific privileges to the components of your applications. For example, you can give your invoicing system the ability to manage invoices and nothing else.

**Limit the IP addresses that can send API requests**: If your service sends API requests from stable IP addresses, you can restrict your secret or restricted API keys to those addresses.

Make all API requests over [HTTPS](http://en.wikipedia.org/wiki/HTTP_Secure). Calls made over plain HTTP fail. API requests without authentication also fail.

[Errors](https://docs.stripe.com/api/errors)

**Error Types**: The type of error returned. One of `api_error`, `card_error`, `idempotency_error`, or `invalid_request_error`

<table>
  <tbody>
    <tr>
      <td><code>api_error</code></td>
      <td>
        API errors cover any other type of problem
        (e.g., a temporary problem with Stripe’s servers),
        and are extremely uncommon.
      </td>
    </tr>
    <tr>
      <td><code>card_error</code></td>
      <td>
        Card errors are the most common type of error you
        should expect to handle. They occur when the user
        enters a card that can’t be charged.
      </td>
    </tr>
    <tr>
      <td><code>idempotency_error</code></td>
      <td>
        Idempotency errors occur when an
        <code>Idempotency-Key</code> is reused on a request
        that doesn’t match the original request’s endpoint
        and parameters.
      </td>
    </tr>
    <tr>
      <td><code>invalid_request_error</code></td>
      <td>
        Invalid request errors occur when your request
        contains invalid parameters.
      </td>
    </tr>
  </tbody>
</table>

**HTTP Status Code Summary**

<table>
  <thead>
    <tr>
      <th>Status Code</th>
      <th>Status</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>200</td>
      <td>OK</td>
      <td>Everything worked as expected.</td>
    </tr>
    <tr>
      <td>400</td>
      <td>Bad Request</td>
      <td>
        The request was unacceptable, often due to a missing
        required parameter.
      </td>
    </tr>
    <tr>
      <td>401</td>
      <td>Unauthorized</td>
      <td>No valid API key was provided.</td>
    </tr>
    <tr>
      <td>402</td>
      <td>Request Failed</td>
      <td>
        The parameters were valid but the request failed.
      </td>
    </tr>
    <tr>
      <td>403</td>
      <td>Forbidden</td>
      <td>
        The API key doesn’t have permission to perform
        the request.
      </td>
    </tr>
    <tr>
      <td>404</td>
      <td>Not Found</td>
      <td>The requested resource doesn’t exist.</td>
    </tr>
    <tr>
      <td>409</td>
      <td>Conflict</td>
      <td>
        The request conflicts with another request,
        possibly due to using the same idempotency key.
      </td>
    </tr>
    <tr>
      <td>424</td>
      <td>External Dependency Failed</td>
      <td>
        The request couldn’t be completed because of a
        failure in an external dependency.
      </td>
    </tr>
    <tr>
      <td>429</td>
      <td>Too Many Requests</td>
      <td>
        Too many requests were sent too quickly.
        Use exponential backoff when retrying requests.
      </td>
    </tr>
    <tr>
      <td>500, 502, 503, 504</td>
      <td>Server Errors</td>
      <td>
        Something went wrong on the server side.
        These errors are rare.
      </td>
    </tr>
  </tbody>
</table>

**Error handling**: Catch and respond to declines, invalid data, network problems, and more.


----

[**Payment Intents**](https://docs.stripe.com/api/payment_intents) : A PaymentIntent guides you through the process of collecting a payment from your customer. We recommend that you create exactly one PaymentIntent for each order or customer session in your system.

[Create a PaymentIntent](https://docs.stripe.com/api/payment_intents/create): Creates a PaymentIntent object.

```java
StripeClient client = new StripeClient("sk_test_tR3PYbcVNZZ796tH88S4VQ2u");

PaymentIntentCreateParams params =
  PaymentIntentCreateParams.builder()
    .setAmount(2000L)
    .setCurrency("usd")
    .setAutomaticPaymentMethods(
      PaymentIntentCreateParams.AutomaticPaymentMethods.builder()
        .setEnabled(true)
        .build()
    )
    .build();

PaymentIntent paymentIntent = client.v1().paymentIntents().create(params);
```

----

[**Checkout Sessions**](https://docs.stripe.com/api/checkout/sessions): A Checkout Session represents your customer’s session as they pay for one-time purchases or subscriptions through [Checkout](https://docs.stripe.com/payments/checkout) or [Payment Links](https://docs.stripe.com/payments/payment-links). We recommend creating a new Session each time your customer attempts to pay.

Once payment is successful, the Checkout Session will contain a reference to the [Customer](https://docs.stripe.com/api/customers), and either the successful [PaymentIntent](https://docs.stripe.com/api/payment_intents) or an active [Subscription](https://docs.stripe.com/api/subscriptions).

You can create a Checkout Session on your server and redirect to its URL to begin Checkout.

> `POST  /v1/checkout/sessions` StripeClient - creates a Checkout Session

**`line_items`** array of Maps **Required conditionally**: A list of items the customer is purchasing. Use this parameter to pass one-time or recurring [Prices](https://docs.stripe.com/api/prices). The parameter is required for payment and subscription mode.

**`mode`** enum (Possible enum values `payment`, `setup`, `subscription`) **Required**: The mode of the Checkout Session. Pass subscription if the Checkout Session includes at least one recurring item.

```java
StripeClient client = new StripeClient("sk_test_tR3PYbcVNZZ796tH88S4VQ2u");

SessionCreateParams params =
  SessionCreateParams.builder()
    .setSuccessUrl("https://example.com/success")
    .addLineItem(
      SessionCreateParams.LineItem.builder()
        .setPrice("{{PRICE_ID}}")
        .setQuantity(2L)
        .build()
    )
    .setMode(SessionCreateParams.Mode.PAYMENT)
    .build();

Session session = client.v1().checkout().sessions().create(params);
```

**`return_url`** string **Required conditionally**: The URL to redirect your customer back to after they authenticate or cancel their payment on the payment method’s app or site. This parameter is required if ui_mode is embedded_page or elements and redirect-based payment methods are enabled on the session.

For **`cancel_url`**, **`success_url`**: **This parameter is not allowed if `ui_mode` is `embedded_page or elements`**.

**`cancel_url`** string: If set, Checkout displays a `back button` and customers will be directed to this URL if they decide to cancel payment and return to your website.

**`success_url`** string **Required conditionally**: The URL to which Stripe should send customers when payment or setup is complete.  If you’d like to use information from the successful Checkout Session on your page, read the guide on [customizing your success page](https://docs.stripe.com/payments/checkout/custom-success-page).

**`ui_mode`** enum(Possible enum values **`hosted_page`**,`embedded_page`,`elements`): The UI mode of the Session. Defaults to **`hosted_page`**.

**`currency`** enum **Required conditionally**: Three-letter [ISO currency code](https://www.iso.org/iso-4217-currency-codes.html), in lowercase. Must be a [supported currency](https://stripe.com/docs/currencies). Required in setup mode when payment_method_types is not set.

**`customer_email`** string: If provided, this value will be used when the Customer object is created. If not provided, customers will be asked to enter their email address. Use this parameter to prefill customer data if you already have an email on file. To access information about the customer once a session is complete, use the customer field.

-------

#### [Payments](https://docs.stripe.com/payments)

Use Stripe to start accepting payments.

Payment options: 
 * **Most popular (Accept online payments)**: Build a payment form or use a prebuilt payment page to accept online payments.
 * **Online (Build a checkout page)**: Use Checkout to set up a _Stripe-hosted page, embed a payment form, or embed components._

##### [**Create a Stripe-hosted checkout page**](https://docs.stripe.com/checkout/quickstart)

[Build a payments page](https://docs.stripe.com/payments/checkout) : Create a payments page with prebuilt UIs using the Checkout Sessions API.


**Stripe Checkout**
You can use three different payment UIs with the [Checkout Sessions API](https://docs.stripe.com/api/checkout/sessions)
The following images highlight which aspects of the checkout UI Stripe hosts in each option.

<table>
  <thead>
    <tr>
      <th></th>
      <th>
        <a href="https://docs.stripe.com/payments/accept-a-payment?payment-ui=checkout&ui=stripe-hosted">
          FULL PAGE
        </a><br>
        <sub>Recommended</sub>
        <p>Full page Customers enter their payment details in a fully-featured payment page, either embedded on your site or via a redirect to a <b>Stripe-hosted page</b>.</p>
        <img src="https://b.stripecdn.com/docs-statics-srv/assets/checkout-hosted-hover.6ee5a154986ffc216c034a47b7b0d65e.png" alt="Full page" width="200" height="150">
      </th>
      <th>
        <a href="https://docs.stripe.com/payments/checkout/how-checkout-works?payment-ui=checkout-form">
          EMBEDDED FORM
        </a><br>
        <sub>Private preview</sub>
        <p>Embedded form Customers enter their payment details in an <b>embedded form on your site without redirection</b>.</p>
        <img src="https://b.stripecdn.com/docs-statics-srv/assets/checkout-form-hover.31c41716c4857e5e01f77978530fc573.png" alt="Embedded form" width="200" height="150">
      </th>
      <th>
        <a href="https://docs.stripe.com/payments/accept-a-payment?payment-ui=elements&api-integration=checkout">
          ELEMENTS
        </a>
        <p>Elements Build a <b>fully customized payment page</b> using elements</p>
        <img src="https://b.stripecdn.com/docs-statics-srv/assets/checkout-elements-hover.28148f5be39600e85ef4784ab9e873e7.png" alt="Elements" width="200" height="150">
      </th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>API</strong></td>
      <td><a href="https://docs.stripe.com/api/checkout/sessions">Checkout Sessions</a></td>
      <td><a href="https://docs.stripe.com/api/checkout/sessions">Checkout Sessions</a></td>
      <td><a href="https://docs.stripe.com/api/checkout/sessions">Checkout Sessions</a></td>
    </tr>
    <tr>
      <td><strong>Feature list</strong></td>
      <td>
        Built-in UI support for Billing, Tax, Adaptive Pricing,
        Stripe Managed Payments, Link, dynamic payment methods,
        Surcharging, Split-tender
      </td>
      <td>
        Built-in UI support for Billing, Tax, Adaptive Pricing,
        Stripe Managed Payments, Link, dynamic payment methods,
        Surcharging
      </td>
      <td>
        Built-in UI support for Adaptive Pricing, Link, dynamic payment methods
      </td>
    </tr>
    <tr>
      <td><strong>Order summary</strong></td>
      <td>
        Includes full order summary with subtotals
        (including tax and shipping costs), cross-sells & upsells,
        free trials, discounts and promo codes
      </td>
      <td>
        Limited order summary with subtotals
        (including tax and shipping costs),
        discounts and promo codes
      </td>
      <td>No order summary</td>
    </tr>
    <tr>
      <td><strong>Ongoing maintenance required</strong></td>
      <td>Low</td>
      <td>Some</td>
      <td>Most</td>
    </tr>
    <tr>
      <td><strong>Hosting</strong></td>
      <td>Hosted or Embedded</td>
      <td>Embedded</td>
      <td>Embedded</td>
    </tr>
    <tr>
      <td><strong>Complexity</strong></td>
      <td>Low</td>
      <td>Some</td>
      <td>Most</td>
    </tr>
    <tr>
      <td><strong>Customization</strong></td>
      <td>15 configurable settings via brand settings</td>
      <td>70 configurable settings via the Appearance API</td>
      <td>Full CSS customization via the Appearance API</td>
    </tr>
  </tbody>
</table>


stripe-samples [**checkout-one-time-payments**](https://github.com/stripe-samples/checkout-one-time-payments) - Accept payments with Stripe Checkout

<table>
  <thead>
        <tr>
      <td><strong>USD Cards Demo</strong></td>
      <td><strong>EUR Cards & iDEAL Demo</strong></td>
      <td><strong>MYR Cards & FPX Demo</strong></td>
    </tr>
  </thead>

  <tbody>
    <tr>
    <tr>
      <td><img src="https://github.com/stripe-samples/checkout-one-time-payments/raw/main/demo-gifs/checkout-demo.gif" alt="A gif of the Checkout payment page rendering" align="center" style="max-width: 100%; display: inline-block;" data-target="animated-image.originalImage"></td>
      <td><img src="https://github.com/stripe-samples/checkout-one-time-payments/raw/main/demo-gifs/checkout-demo-ideal.gif" alt="A gif of the Checkout payment page rendering" align="center" style="max-width: 100%; display: inline-block;" data-target="animated-image.originalImage"></td>
      <td><img src="https://github.com/stripe-samples/checkout-one-time-payments/raw/main/demo-gifs/checkout-demo-fpx.gif" alt="A gif of the Checkout payment page rendering" align="center" style="max-width: 100%; display: inline-block;" data-target="animated-image.originalImage"></td>
    </tr>
  </tbody>
</table>


-----

#### [Testing - Simulate payments to test your integration.](https://docs.stripe.com/testing)

