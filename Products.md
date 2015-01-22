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

## Get product information

In order to get product information you need the product ID, you can get it in the product management area of the plenigo website, let's say for example that your product id is QFURxFv0098893021041, below there are examples of how to get the information of this product.

To get the information related to this product you can use the \plenigo\services\ProductService::getProductData method, which requires the product id and returns a \plenigo\models\ProductData object.

   $productId = "QFURxFv0098893021041";
   $productData = ProductService::getProductData(productId);
   //do something with the product data object

## Get product list

In order to list all products for a company, you can call the product listing service. It will return a paginated list of products (id, name, description) and allows to query the page you request by using the size parameter and the last ID of the previous record set (optional).

To get the information of the products you can use the \plenigo\services\ProductService::getProductList method, which requires the page size and optional last id and returns an associative array as shown below.

    //print_r($productList) should look like this
    //Array (
    //    [totalElements] => 1
    //    [size] => 10
    //    [lastId] => "QFURxFv0098893021041"
    //    [elements] => Array (
    //        [0] => Array (
    //            [productId] => "QFURxFv0098893021041"
    //            [title] => "Shoes for people"
    //            [description] => "This product allows you to acquire shoes for people..."
    //        )
    //    )
    //)

## Get category list

In order to list all categories for a company, you can call the category listing service. It will return a paginated list of categories (categorytId, name) and allows to query the page you request by using the size parameter and the last ID of the previous record set (optional).

To get the information of the categories you can use the \plenigo\services\ProductService::getCategoryList method, which requires the page size and optional last id and returns an associative array as shown below.

    //range from 10...100
    //$pageSize = 10;// No last ID means to query the first page
    //$catList = ProductService::getCategoryList($pageSize);
    //print_r($catList) should look like this
    //Array (
    //    [totalElements] => 1
    //    [size] => 10
    //    [lastId] => "1234"
    //    [elements] => Array (
    //        [0] => Array (
    //            [categoryId] => "1234"
    //            [title] => "General Goods"
    //        )
    //    )
    //)