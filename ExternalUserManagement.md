It is possible to use your own registration and login process and only login users into plenigo via so called "Login Tokens".

### Register an external user
To register an external user into the plenigo system you shoul use the method \plenigo\services\UserManagementService::registerUser. This method returns you the plenigo-user-id of the external user in the plenigo system. This user id will only be used for internal references. In the whole checkout process the user will only see the id you passed as external user id parameter to the method.

If you try to register a user twice you will get the user id returned that was created during the first registration process.

```PHP
/**
 * Registers a new user bound to the company that registers the user.
 *
 * @param string $email Email address of the user to register
 * @param string $language Language of the user as two digit ISO code
 * @param int $externalUserId An integer number that represents the user in the external system
 * @param string $firstName A given name for the new user
 * @param string $name A las name for the new user
 *
 * @return string Id of the created customer.
 *
 * @throws PlenigoException In case of communication errors or invalid parameters.
 */
\plenigo\services\UserManagementService::registerUser($email, $language = "en", $externalUserId = null, $firstName = null, $name = null)
```

###  Change email address of an existing user
It is very important for the plenigo system to know the correct email address of the user. Otherwise invoices, etc. cannot sent to the user. If the user or one of your support agents changes the email of the user in your user management system you have to inform the plenigo system about the changes. 

```PHP
/**
 * Change email address of an existing user.
 *
 * @param string $customerId Customer id of the user to change email address for
 * @param string $email New email address of user
 *
 * @return bool TRUE Email address changed
 *
 * @throws PlenigoException In case of communication errors or invalid parameters
 */
\plenigo\services\UserManagementService::changeEmail($customerId, $email)
```

### Create login token for an external user
To indicate a successful login to the plenigo system you need to create a so called "Login Token". This login token is valid for 5 minutes and can be passed e.g. to the `build()`-method of the \plenigo\builders\CheckoutSnippetBuilder. 

```PHP
/**
 * Create a login token for an existing user.
 *
 * @param string $customerId Customer id of the user to create login token for
 *
 * @return string One time token used to create a valid user session
 *
 * @throws PlenigoException In case of communication errors or invalid parameters
*/
\plenigo\services\UserManagementService::createLoginToken($customerId)
```