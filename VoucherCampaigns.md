## Create loyalty campaigns by giving vouchers as giveaways

As a company if you want to give free access to customers you can generate a voucher campaign (by creating voucher Ids that can be redeemed as a free purchase of a product.

Vouchers are numbered and limited in nature (up to 10 thousand per channel) but if you are looking for an unlimited free giveaway, you can create and allow purchase of a free (as in $0-. price) product.

### Campaigns

Campaigns are a set of channels with an amount of vouchers generated for each channel. Campaigns contain a **name** and a **date range** when that campaign will be active. After the expiration date or before the start date, the vouchers will not be able to be redeemed.

### Channels

Channels are a way to funnel your customers in order to measure statistics on the redemption of vouchers. You can name the channel anything you want and assign that channel to a product when creating the campaign.
Some examples:

* "Facebook Group"
* "Newsletter giveaway"
* "Mobile user acquisition"
* "People at the mall in downtown New Jersey"

You get the point...

### Creating a voucher campaign

A voucher can be used to put a "tag" on a free product purchase. Also, if you only provide the purchase though Voucher Redemption, it means that when the voucher Ids are redeemed, then there is no more purchases left for the product.

You can create a campaign programmatically by calling the ```VoucherService::generateCampaign()``` method with these parameters:

| **Parameter** | **Required** | **Value type** | **Description**                                                                                                                                                                              |
|---------------|--------------|----------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| $name     | optional     | string         | The name you wish to give this campaign. Campaigns can have several channels (user acquisition funnels) |
| $startDate     | optional     | string         | The start date of the campaign in the following format: YYYY-MM-DD. |
| $expirationDate     | optional     | string         | The expiration date of the campaign in the following format: YYYY-MM-DD. |
| $name     | optional     | string         | The name you wish to give this campaign. Campaigns can have several channels (user acquisition funnels) |
| $name     | optional     | string         | The name you wish to give this campaign. Campaigns can have several channels (user acquisition funnels) |
| $name     | optional     | string         | The name you wish to give this campaign. Campaigns can have several channels (user acquisition funnels) |
| $name     | optional     | string         | The name you wish to give this campaign. Campaigns can have several channels (user acquisition funnels) |
| $name     | optional     | string         | The name you wish to give this campaign. Campaigns can have several channels (user acquisition funnels) |

 
string
$startDate
(optional) The start date in the following format: YYYY-MM-DD.
 
string
$expirationDate
(optional) The expiration date in the following format: YYYY-MM-DD.
 
string
$type
(default: 'SINGLE') the voucher type, it can be SINGLE or MULTI
 
int
$amount
(default: 1, max: 10000) The amount of vouchers, will always be 1 for SINGLE voucher types.
 
array
$channels
(optional) Array of channels (string[])

```php


```