# Administer your closed user group

If your company is set as a closed group, you can register customers, do some editing and even login as that customer to use pre-existing SDK methods.

## Register a new customer

In irder to register a new user an thus receive his/her customer id you need to be able to do so and then call:

```php
//1. Configure the Plenigo Manager as ususal (secret, companyID, testMode)
PlenigoManager::configure("<YOUR_SECRET_ID>", "<YOUR_COMPANY_ID>",false);
//2. Register the new user/customer
//   email and optional language
$customerId = UserManagementService::registerUser("customer@email.com","en");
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
