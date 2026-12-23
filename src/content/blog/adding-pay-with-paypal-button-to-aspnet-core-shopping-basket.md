---
title: "Adding a Pay with PayPal Button to an ASP.NET Core Shopping Basket"
description: "Learn how I added a Pay with PayPal button to an ASP.NET Core Razor Pages shopping basket, captured payments and processed completed orders."
pubDate: "Dec 02 2026"
heroImage: "../../assets/paypal-button-aspnet-core.jpg"
---

For the storefront application developed throughout my eBook, *Building Your First Shopping Basket*, I chose PayPal as the payment provider. Once the shopping basket and checkout pages were in place, the next step was to integrate PayPal Checkout into the application's payment and order-processing workflow.

PayPal's JavaScript SDK is used to display a Pay with PayPal button on the shopping basket page, create an order based on the basket total and capture the payment once it has been approved by the customer.

However, capturing a payment is only part of the checkout process. The completed transaction must also be recorded in the application's database, together with the purchased items and shipping information. A unique verification code is generated, a confirmation email is sent and the customer is redirected to an order confirmation page.

This article describes how these elements were brought together using ASP.NET Core Razor Pages, JavaScript and Entity Framework Core to implement the complete checkout workflow.

The code examples in this article are extracts from the storefront application. The complete source code is available in my GitHub repository, accessible through the GitHub icon in the site header.

---

## 1 Loading the PayPal SDK

In the earlier article, [Testing Payments with a PayPal Sandbox Account in ASP.NET Core](/blog/accepting-paypal-payments-in-aspnet-core-using-the-sandbox-environment), a PayPal sandbox application was created and its Client ID was stored using .NET User Secrets.

The Client ID was then made available to the shopping basket page through ASP.NET Core's configuration system.

With that configuration in place, the next step was to load PayPal's JavaScript SDK and display the payment button on the basket page.

In the storefront application, the SDK is loaded dynamically using the Client ID retrieved from configuration:

```csharp
@{
  var url =
    "https://www.sandbox.paypal.com/sdk/js?client-id=" +
    Model.PayPalClientId;
}
```

The resulting value is then used to load the PayPal SDK and the application's own checkout code:

```html
  <div id="paypal-button-container" class="mt-3 text-end"></div>

  <script src="@url"></script>
  <script src="~/js/paypal.js"></script>
```

The `paypal-button-container` element provides a location in the page where PayPal can render its checkout buttons.

You'll see this same identifier referenced later in `paypal.js`:

```javascript
.render(
  '#paypal-button-container'
);
```

When the PayPal SDK executes this code, it locates the element with the matching ID and inserts the checkout buttons into that part of the page.

---

## 2 Creating and Capturing Payments

With the PayPal SDK loaded, the next step is configuring the checkout buttons themselves.

In the storefront application, this logic lives inside `paypal.js`:

```javascript
paypal.Buttons({
  createOrder: function (data, actions) {
    // Create the PayPal order
  },

  onApprove: function (data, actions) {
    // Capture payment and process the order
  }
})
.render('#paypal-button-container');
```

The checkout process is handled by two callbacks: `createOrder()`, which creates the PayPal order, and `onApprove()`, which captures the payment and initiates the application's order-processing workflow.

### 2.1 Creating the Order

```javascript
  createOrder: function (data, actions) {
    const totalElement =
      document.getElementById
        ('basket-total');

    const total =
      totalElement
        ? totalElement.dataset.total
        : "0.00";

    return actions.order
      .create({
        purchase_units: [{
          amount: {
            value: total
          }
        }]
      });
  }
```

The `createOrder()` callback retrieves the basket total from the page and creates a PayPal order for that amount.

The call to `create()` is provided by PayPal's JavaScript SDK and is responsible for creating the order before the customer sees the checkout experience.

`purchase_units` is a PayPal SDK concept that describes the items being purchased. In my book's storefront application, the entire basket is treated as a single purchase unit whose value is equal to the basket total.

### 2.2 Capturing the Payment

```javascript
  onApprove: function (data, actions) {
    return actions.order
      .capture()
      .then(function (details) {
        return fetch('/Basket?handler=CompleteOrder', {
          method: 'POST',
          headers: {
            'Content-Type': 'application/json'
          },
          body: JSON.stringify({
            orderId: data.orderID,
            payerId: data.payerID
          })
        })
          .then(response => response.json())
          .then(result => {
            window.location =
              `/Confirmation?id=${result.orderId}`;
          });
      });
  }
```

The `onApprove()` callback executes after the customer authorises the payment.

The call to `capture()` is provided by PayPal's JavaScript SDK. It finalises the transaction and instructs PayPal to complete the payment using the order that was previously created by `createOrder()`.

Once the payment has been captured, a POST request is sent to the CompleteOrder handler in the basket page model. This handler is responsible for creating the order, saving its contents and performing the remaining checkout operations.

The customer is redirected to the confirmation page only after the handler has returned the newly created order identifier.

## 3 Processing the Completed Order

Capturing the PayPal payment completes the financial transaction, but the corresponding order must still be recorded in the Storefront database.

As shown in the previous section, the `onApprove()` callback sends a POST request to the `CompleteOrder` handler after the payment has been captured successfully.

The handler is responsible for the remaining checkout operations:

* Creating an order record.
* Saving the purchased items.
* Generating an order verification code.
* Sending a confirmation email.
* Returning the order identifier so the customer can be redirected to the confirmation page.

Before reaching the payment stage, the customer's shipping information, including their email address, has already been collected and stored in the application.

This means the information required to create the order is available when the `CompleteOrder` handler is invoked.

### 3.1 Introducing the CompleteOrder Handler

The order-processing logic is implemented in the basket page model (Basket.cshtml.cs) using a Razor Pages handler named `CompleteOrder`.

The handler begins with the following method declaration:

```csharp
public async Task<IActionResult>
    OnPostCompleteOrderAsync(
        [FromBody] PayPalOrderInfo info)
```

The `OnPost` prefix identifies the method as a handler for HTTP POST requests, while `CompleteOrder` corresponds to the handler name specified in the JavaScript request:

```javascript
fetch('/Basket?handler=CompleteOrder', {
  // Request details
});
```

The `PayPalOrderInfo` parameter receives the PayPal order information supplied by the browser.

Before creating the order, the handler retrieves the current basket contents and the shipping information identifier stored in the user's session:

```csharp
var cart =
    _basketService.GetBasket();

var shippingInfoId =
    HttpContext.Session.GetInt32(
        SessionKeys.ShippingInfoIdKey);
```

The basket contains the products selected by the customer, while the shipping information identifier provides a reference to the details collected earlier in the checkout process.

These values are used to construct the order and associate it with the customer's shipping information.

The next step is to create the order and save its contents using Entity Framework Core.

---

## 4 Creating and Saving the Order

With the basket contents and shipping information available, the next step is to create an order and save it to the database.

The Storefront application already contains the `Order`, `OrderItem` and `ShippingInfo` models, together with the corresponding Entity Framework Core migrations. The code below assumes these models and the database schema are already in place.

### 4.1 Creating the Order

The `CompleteOrder` handler begins by creating an `Order` object:

```csharp
var order = new Order
{
    OrderDate = DateTime.UtcNow,
    ShippingInfoId = shippingInfoId
};
```

The order is assigned the current UTC date and associated with the shipping information collected earlier in the checkout process.

At this stage, the order contains no purchased items. These are added by iterating through the basket contents and creating an `OrderItem` for each product:

```csharp
foreach (var product in cart)
{
    order.Items.Add(
        new OrderItem
        {
            ProductId = product.Id,
            Quantity = 1,
            ProductName = product.Name,
            Price = product.Price
        });
}
```

Each basket entry becomes an `OrderItem` associated with the new order.

In the Storefront application developed throughout *Building Your First Shopping Basket*, each basket entry represents a single purchased item, so the quantity is set to `1`.

The product name and price are also copied into the order item, preserving the details of the purchase even if the product information changes later.

### 4.2 Calculating the Total and Setting the Order Status

Once the order items have been added, the total is calculated from their stored prices:

```csharp
order.Total =
    order.Items.Sum(i => i.Price);

order.OrderStatus =
    OrderStatusConstants.Paid;
```

The total represents the combined price of the purchased items.

Because the PayPal payment has already been captured, the order is assigned a status of `Paid`.

This status will also be used by the order-tracking functionality introduced later in the Storefront series.

### 4.3 Generating an Order Verification Code

The Storefront application allows customers to retrieve their order information without creating an account.

To support this, a verification code is generated when the order is created:

```csharp
order.VerificationCode =
    Random.Shared.Next(
        100000,
        999999)
    .ToString();
```

This generates a six-digit code that can be included in the confirmation email and used later when retrieving order information.

For this application, I chose a simple numeric code to keep the implementation straightforward.

However, this approach does not guarantee uniqueness or provide sufficient protection against repeated guessing. A production implementation would require a stronger verification mechanism, together with appropriate access controls and rate limiting.

### 4.4 Saving the Order to the Database

With the order details populated, the completed order can be added to the Entity Framework Core context and saved:

```csharp
_context.Orders.Add(order);

await _context
    .SaveChangesAsync();
```

Entity Framework Core persists the order and its associated order items.

Once `SaveChangesAsync()` completes successfully, the order has been assigned its database-generated identifier.

This identifier will be returned to the browser later in the checkout process and used to retrieve the order details for the confirmation page.

The examples above focus on the order-creation logic. They do not include all the validation and error handling required for a production payment workflow.

In particular, the server should independently verify the captured PayPal transaction and its amount before recording an order as paid. The PayPal identifiers received from the browser must not be treated as sufficient proof of payment.

With the order saved, the next step is to send the customer a confirmation email containing the order verification code.

---

## 5 Sending the Confirmation Email

With the order saved, the next step is to notify the customer that their purchase has been completed successfully.

The storefront application uses an email service built on top of Brevo's HTTP API. If you're interested in the implementation details of that service, see my earlier article:

[Sending Transactional Emails from ASP.NET Core Using Brevo's HTTP API](/blog/sending-transactional-emails-from-aspnet-core-using-brevo-http-api)

The exact mechanism used to retrieve the customer's email address will vary depending on the application's design. In the storefront application developed throughout *Building Your First Shopping Basket*, this information was collected earlier in the checkout process and stored as part of the customer's shipping information.

Once the email address is available, the confirmation email can be sent:

```csharp
await _emailService.SendEmailAsync(
  shippingInfo.Email,
  "Order Confirmation",
  "Thank you for your order! " +
  "Your verification code is: " +
  order.VerificationCode);
```

The confirmation email includes the verification code generated during order creation. Customers can use this code later to retrieve order information and check order status.

The example shown here intentionally keeps the email content simple so that the focus remains on the order processing workflow. In a production application, you might also include information such as:

* The order number.
* A summary of purchased items.
* The order total.
* Delivery or fulfilment information.

With the order saved and the confirmation email sent, the final step is to return the order identifier to the browser so the customer can be redirected to the confirmation page.

---

## 6 Displaying the Confirmation Page

Once the order has been saved and the confirmation email sent, the `CompleteOrder` handler returns the newly generated order identifier to the browser:

```csharp
return new JsonResult(
    new { orderId = order.Id });
```

Back in `paypal.js`, the returned identifier is used to redirect the customer to the confirmation page:

```javascript
.then(result => {
    window.location =
        `/Confirmation?id=${result.orderId}`;
});
```

The confirmation page accepts the order identifier as a query string parameter and uses it to retrieve the corresponding order from the database.

This allows the page to display information about the completed purchase, including:

- The order number.
- The purchased items.
- The order total.
- The order verification code.

By returning the order identifier from the `CompleteOrder` handler and including it in the redirect, the application can display the details of the completed order rather than a generic payment confirmation.

The complete checkout process can now be tested, from clicking the PayPal button through to displaying the saved order.

---

With the PayPal button integrated into the shopping basket, the checkout process now extends beyond payment capture. Completed purchases are recorded in the database, confirmation emails are sent and customers are redirected to a page displaying their order details.

The complete workflow can be tested using PayPal's sandbox environment, as described in [Testing Payments with a PayPal Sandbox Account in ASP.NET Core](/blog/accepting-paypal-payments-in-aspnet-core-using-the-sandbox-environment).