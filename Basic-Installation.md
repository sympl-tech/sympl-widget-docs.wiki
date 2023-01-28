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
| `productprice` | number \| string | pass your product price in number or string format ex: `1000`, `999.99`
| `storecode` | string  | your store code should look something like this ex: `STR-123`
