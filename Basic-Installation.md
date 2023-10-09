# Basic Installation
Sympl Ecommerce widget is built with custom web components technology so whatever frontend technology you are using in your e-commerce site you can integrate our widget in two easy steps:

## 1. Adding the widget script to your site
add a script tag in your site head tag or in a specific page like this
```js
<script src="https://assets.sympl.ai/widgets/ecom-prod-dtls/widget.min.js" defer></script>
```
 
## 2. Call sympl widget element
in your product page HTML call the widget tag like this
```html
<sympl-widget productprice="{{productPrice}}" storecode="STR-xxx"></sympl-widget>
``` 
you pass your product price value to `productprice` attribute and your store code string to `storecode` attribute and you are all set!

| Attribute name  | type | usage
| ------------- | ------------- | ----
| `productprice` | number | string | pass your product price in number or string format ex: `1000`, `999.99`
| `storecode` | string  | your store code should look something like this ex: `STR-123`
| `lang` | string  | set the default widget language to 'en' or 'an'

# Widget Language
sympl widget by default reads the `lang` and `dir` properties found on the HTML tag on the page it's embedded in. and matches the lang or the dir found. if you want to control the language of the widget directly, use the `lang` property documented above.

# Cart Variant
sympl widget isn't exclusive to product pages, in fact, you can use it anywhere on your site; cart drawer, cart page, bundle page, etc..

in those pages, you can make use of cart variant that shows a different message that fits in those scenarios, to do so just set `isCart` to `true` and pass the cart amount to `productPrice`.
```html
<div>
<sympl-widget productprice="{{cart.total_price | money_without_currency}}" storecode="STR-xxx" isCart="true"></sympl-widget>
</div>
``` 
