Whenever you want the user to login in order to do things such as retrieving user information from plenigo, you can use the SDK to generate a login snippet that will start the flow on the plenigo website.

These are the following ways that you can login.

## Standard

This is the simplest way to login, below there are examples of how to generate the snippet.

You can use the \plenigo\builders\LoginSnippetBuilder class to build the snippet.

    $builder = new \plenigo\builders\LoginSnippetBuilder();
    //This will generate the login snippet of the following format:
    //plenigo.login();
    $snippet = $builder->build();

    // now we can use this snippet in a link or button
    echo '<a href="#" onclick="'.$snippet.'return false;">Login to buy</a>';

This will create a snippet that can be used in a javascript event(such as onclick) and it will start the login flow when used in a webpage (html, jsp, gsp, php, etc) that has the plenigo Javascript SDK included as a script and initialized correctly.

## Single sign on (OAuth2)

### Login Flow

Whenever you want to access user information, you can use this way of login, the user will agree to share his information with you during the login flow, and then he gets redirected to the page you specified in the redirectionUri parameter, where you will receive an access code.

Below there are examples of how to generate this snippet.

In order to create the snippet you must fill a \plenigo\models\LoginConfig object with the following information.

| parameter 	| description |
| ------------- | ----------- |
redUri 	        | The URI where the user is going to be redirected to when the login flow is over, this url must be registered in plenigo before using it |
dataAccessScope |	The data access scope permission that you need from the user, the \plenigo\models\AccessScope enum contains all the available values |

    $redirectUrl = "https://example.com/given_path";
    $config = new \plenigo\models\LoginConfig($redirectUrl,\plenigo\models\AccessScope::PROFILE);
    $builder = new  \plenigo\builders\LoginSnippetBuilder($config);
    $snippet = $builder->build();

    // now we can use this snippet in a link or button
    echo '<a href="#" onclick="'.$snippet.'return false;">Login to plenigo</a>';