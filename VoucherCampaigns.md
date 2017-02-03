## Create loyalty campaigns by giving vouchers as giveaways

As a company if you want to give free access to customers you can generate a voucher campaign (by creating voucher Ids that can be redeemed as a free purchase of a product.

Vouchers are numbered and limited in nature (up to 10 thousand per channel) but if you are looking for an unlimited free giveaway, you can create and allow purchase of a free (as in $0-. price) product.

### Channels

Channels are a way to funnel your customers in order to measure statistics on the redemption of vouchers. You can name the channel anything you want and assign that channel to a product when creating the campaign.
Some examples:

* "Facebook Campaign"
* "Newsletter giveaway"
* "Mobile user acquisition"
* "People at the mall in downtown New Jersey"

You get the point...

### Creating a voucher campaign

A voucher can be used to put a "tag" on a free product purchase. Also, if you only provide the purchase though Voucher Redemption, it means that when the voucher Ids are redeemed, then there is no more purchases left for the product.

You can create a campaign programmatically by calling the ```php VoucherService::generateCampaign()``` method

| **Parameter** | **Required** | **Value type** | **Description**                                                                                                                                                                              |
|---------------|--------------|----------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| $elementId     | optional     | string         | The id of the HTML element the snippet should be rendered into. If null is given, the build string will contain an HTML DIV element to render the snippet.                                   |