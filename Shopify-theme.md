# Install Sympl Widget in your Shopify theme

## Objective

This document demonstrates how to integrate Sympl Widget into your Shopify shop theme.

## Requirements

In order to integrate Sympl Widget in your Shopify shop, you need both:

- your store code which can be acquired from your business partner at Sympl.
- Access to your shop themes from Shopify admin

## Integration Steps

### Add Sympl widget web component script

Add this script tag inside the Head of your `theme.liquid` file

```js
<script src="https://assets.sympl.ai/widgets/ecom-prod-dtls/widget.min.js" defer></script>
```


Alternatively, You can add the script inside the liquid file inside the section or snippet you need only to show the widget.

### add sympl widget element in your product page

Inside the section or snippet liquid file that is responsible for showing the product price, insert that snippet under the price section or anywhere actually.

and and you are all set!

you pass your store code and the product and product.price liquid objects to the component attributes so that it computes the installments value of the product and handles product variants' prices. And your store code

```js
<div style="">
  <sympl-widget
    productprice="{{ product.price | money_without_currency }}"
    product="{{ product | json | base64_encode }}"
    storecode="STR-"
  ></sympl-widget>
</div>
```

here is what is going on in the code above:

- you pass your **store code** value to `storecode` attribute, it should be something like this "STR-XXX" where XXX is replaced by digits.
- you pass the **product price** value to `productprice` attribute via `product.price` shopify object and format it using `money_without_currency` filter. the widget will use this value to calculate the installments value / tenure
- you pass the **shopify product object** formatted as a **base64 JSON string** using `product="{{ product | json | base64_encode }"`, this will allow the widget to calculate the installments for each product variant when the user switched between product variant option or when he navigates to a product variant directly from browser URL.

[[/images/shopifyVariant.gif|sympl widget]]

### Attributes

| Attribute name | type             | usage                                                                      |
| -------------- | ---------------- | -------------------------------------------------------------------------- |
| `productprice` | number \| string | pass your product price in number or string format ex: `1000`, `999.99`    |
| `storecode`    | string           | your store code should look something like this ex: `STR-123`              |
| `product`      | string           | shopify product object formatted as JSON and encoded using base64 encoding |
| `lang`      | string           | set the default widget language to 'en' or 'an' |

# Cart Variant
sympl widget isn't exclusive to product pages, in fact, you can use it anywhere on your site; cart drawer, cart page, bundle page, etc..

in those pages, you can make use of cart variant that shows a different message that fits in those scenarios, to do so just set `isCart` to `true` and pass the cart amount to `productPrice`.
```html
<div>
  <sympl-widget productprice="{{cart.total_price | money_without_currency}}" storecode="STR-xxx" isCart="true"></sympl-widget>
</div>
``` 
