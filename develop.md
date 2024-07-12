# Development

The development of the dependent extensions of this extension requires the development of both frontend and backend code.

## Backend

### Backend initialization

This extension provides `Xypp\Store\AbstractStoreProvider` as an extension class. The item provider class needs to extend this class and implement the abstract methods in it.

The primary methods in this class are as follows

```php
    public function expire(PurchaseHistory $item): bool
    {
        // Called when a purchased item is deleted or expires.
        // Performs cleanup related to purchased items here.
        return true.
    }
    public function purchase(StoreItem $item, User $user, PurchaseHistory|null $old = null, PurchaseContext $context): array|bool|string
    {
        // Called when the user purchases
        // Marks the user as purchased or performs other actions that take effect during the purchase process.
        // Return `false` or throw an error to indicate that the purchase is not complete and will be rolled back.
        // return false;
        // $context->exceptionWith("xxxxx.forum.xxxx.xxx");
        // Or return a string as the value of the data field for the purchased item

        // If an update occurs, Old is passed in as the purchased item before the update.
        return true;
    }

    public function useItem(PurchaseHistory $item, User $user, string $data, UseContext $context): bool
    {
        // [Optional].
        // Implement this method if you want the item to be available for use after purchase.
        // Return true to indicate successful use.
        return false; }
    }
```

**Notice:There are many functions/members that controls how the store work with the item. Please read the code of `Xypp\Store\AbstractStoreProvider`**

Alternatively, you can use a simple create method

```php
(new \Xypp\Store\Extend\StoreItemProvider())
        ->simple(
            "fake-item-test",
            function (StoreItem $item, User $user, PurchaseHistory|null $old = null, PurchaseContext $context): array|bool|string {

                return true; },, PurchaseHistory|null $old = null
            }, function (PurchaseHistory|null $old = null)
            function (PurchaseHistory $item, User $user, string $data, UseContext $context): bool {
                
                return true; }
            }
        )
```

### Backend tools

During `purchase` and `use` method calls, you can use the `$context` variable to call some utility methods. In other cases, you can use the IOC to get to the `ProviderHelper` and `StoreHelper` classes, which provide a set of methods related to the store.

## Frontend

### Frontend initialization

Most of the work in the frontend part is done by `addFrontendProviders`. This method will automatically inject item provider information into each frontend class of `Store`.

There are two ways to call the frontend methods exposed by `Store`.

+ The one recommended by Flarum, which is to introduce the dependencies directly.

Follow these steps

   1. Modify webpack.config.js

```javascript
module.exports = require('flarum-webpack-config')({
    useExtensions: ['xypp-store']
});
```

   2. Modify tsconfig.json

```jsonc
{
  "compilerOptions": {
    "paths": {
      // Add this line to use our type annotation
      "@xypp-store/*": [
        "... /vendor/xypp/store/js/dist-typings/*"
      ]
    }
  }
}
```

   3. Importing dependencies

```typescript
import { addFrontendProviders } from "@xypp-store/forum"
```

+ Use helper classes to export directly from flarum variables

See `js/src/forum/StoreHelper.ts`

### Frontend tools

`Store` also exposes `PurchaseHelper` and `UseHelper`. You can use these tools to initiate a purchase/use without the user opening the store page.

See the comments for related usage.