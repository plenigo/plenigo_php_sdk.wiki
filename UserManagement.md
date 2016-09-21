# Administer your closed user group

If your company is set as a closed group, you can register customers, do some editing and even login as that customer to use pre-existing SDK methods.

## Register a new customer

In irder to register a new user an thus receive his/her customer id you need to be able to do so and then call:

```php
//1. Configure the Plenigo Manager as ususal (secret, companyID, testMode)
PlenigoManager::configure("<YOUR_SECRET_ID>", "<YOUR_COMPANY_ID>",false);
//2. Register the new user/customer
//   email, [optional] language, [optional] external user id, [optional] first name, [optional] last name
$customerId = UserManagementService::registerUser("customer@email.com", "en", 5556454, "John", "Doe");
//3. $customerId will contain the customer identifier
```

## Changing customer's email address

One of the most common needs is to be able to change a customer's email address mistaken from a typo or not longer valid. Don't wory we got your back:

```php
//1. Configure the Plenigo Manager as ususal
//2. Get the customer id
$success = UserManagementService::changeEmail($customerId,"customer@another-email.com");
//3. $success == true if the change was successful, false otherwise
```

## Obtaining a login token

If you want to create a "virtual session" impersonating as one of your customers. Or maybe you want to auto-login a user whenever he/she logs int to your site. This allow to execute many SDK functions as one of your customer being able to see his/her products bought and other customer information.

```php
//1. Configure the Plenigo Manager as usual
//2. Get the customer id
$loginToken = UserManagementService::createLoginToken($customerId);
//3. $loginToken will contain the token that can be used to generate a buy button

// Create a product
$product = new \plenigo\models\ProductBase('item-123');

// creating the checkout snippet for this product
$checkout = new \plenigo\builders\CheckoutSnippetBuilder($product);
// other settings (like CSRF token, etc.)
$settings = array();
// No settings but loginToken provided
$plenigoCheckoutCode = $checkout->build($settings, $loginToken);
// now we can use this snippet in a link or button
echo '<a href="#" onclick="' . $plenigoCheckoutCode . 'return false;">Specially offer for you!</a>';
```

To use these snippet on your site you have to include the [plenigo JavaScript SDK](https://developer.plenigo.com/sdks/javascript/server).

## Has my customer bought this?

Good for product listings. To check is a customer has bought a product follow these steps:

```php
//1. Configure the Plenigo Manager as ususal
//2. Get the customer id
//3. Get the product id

$hasBeenPaid = UserService::hasUserBought($productId, $customerId);
// $hasBeenPaid will be TRUE if the product has been bought by the customer, FALSE otherwise
```

> NOTE: Make sure you disable error showing and handle exceptions accordingly to detect all problems and react gracefully.