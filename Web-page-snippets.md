## Integrate your site with predefined views of your plenigo customers

Handling login and users in plenigo is easy but sometimes can be bothersome for users to edit their profile in a site that's not yours. With snippets we can help you achieve that "white label" experience, so they can interact with plenigo without leaving your site.

This is the list of snippets available so far:

1. **PERSONAL_DATA:** A user profile visualization and editor, so the customers have their data updated in your site.
1. **ORDER:** A view of the user's orders, their status and details.
1. **SUBSCRIPTION:** A list of the user subscriptions and their status.
1. **PAYMENT_METHODS:** An editor to change their payment method preferences, like bank account or credit card data.
1. **ADDRESS_DATA:** A page that allows to change shipping and billing addresses fotr the user.

In order to user the snippets with the PHP SDK there are a couple of requisites:

a. Install and configure the PHP SDK with your company data. See [Installation instructions](https://github.com/plenigo/plenigo_php_sdk/wiki/Configuration)
a. Create the pages that will host the snippets (i.e.: /user/profile, /user/orders, /user/subscriptions, etc.)
a. (Optional) create elements that will serve as containers of the snippets (i.e.: `<div id="plenigoUserData"></div>`)

> **TIP:** You can place several snippets in a single page, like tab sections or a complete personal profile in a single page