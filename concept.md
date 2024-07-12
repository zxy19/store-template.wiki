# Concept

The extension divides the contents of the store into `Items` and `Purchased` (`Purchase History`). Users can perform `Purchase` operations on `Items` and `Use` operations on `Purchased`.

On the frontend, this extension will require the plugin to provide a showcase generation program, which will be specified in (development) [zh-develop].

## Store page

The `Store page` is a frontend page, usually accessible from the store button on the main page. Items that have been created are listed in the store, and the user can perform a `Purchase` action on this page.

## Purchased page

The `Purchased Page` is a frontend page that can be accessed from the User Page -> Purchased. The purchased items will list the items that have been purchased by the user and $ShowInHistory, the user can perform a `Use` action on this page.

## Items

`Items` are items displayed in the `Store` that can be purchased, and administrators can create items via the `Create Item` button in the store. Each item has its provider and provider data, which is used to provide logic related to the processing of the extension corresponding to the item.

## Purchase

The purchase operation is performed sequentially

1. check if the item can be purchased (provider::canPurchase)
2. check if the basic conditions are met (login, money, remaining quantity of the item)
3. deducts the currency, deducts the quantity
4. call the purchase logic (provider::purchase)
5. broadcast the purchased event.

## Purchased

Purchased items are items that can be used/viewed on the Purchased page and can be deleted by the user. When you click on use, the corresponding extension's generate the usage data callback will be called and send it to the backend as data.

## Use

The use operation is performed in the following order

1. check if the item can be used (provider::canUse)
2. check if the basic conditions are met (login, number of uses remaining)
3. deducts the quantity.
4. call the usage logic (provider::useItem)

## item provider

An extension that provides store item logic. This extension should implement AbstractStoreProvider on the backend and call addFrontendProviders on the frontend.