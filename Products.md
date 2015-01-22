## Check if an user has bought a product

To query if an user has bought a product, you must be logged in with plenigo, once you have done this you will have a cookie that contains encrypted data of the user, once you have this

The only thing you have to do is pass the product id and the cookie header (for Java only) to a service method, examples are provided below.

You can use the \plenigo\services\UserService::hasUserBought method for this purpose.

    $hasUserBought = \plenigo\services\UserService::hasUserBought($productId);

***
$productId can be an array of several IDs, then the method will return true if ANY of the provided products has been bought 
***

This returns a boolean that will tell you if the user did buy the product(true) or not(false).

***
This will return false too if the cookie has expired.
This will return true always if the Paywall isn't enabled, see below. 
***

## Is the Paywall enabled

This method allows to check if the entire paywall has been disabled from the Plenigo Administration Page. It allows to Quickly bring down all payments for a given Company and is useful for testing and development purposes.

You can use the \plenigo\services\UserService::isPaywallEnabled() method for this purpose.

     $payWallEnabled = \plenigo\services\UserService::isPaywallEnabled();

This returns a boolean that will tell you if the paywall is enabled (true) or not (false).