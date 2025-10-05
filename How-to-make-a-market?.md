# How to make a market?

For make a market you need to make first this JavaScript file on the site creator:

> [!NOTE]
> The <letter> is not a programming parameter, it's a tip for know.

```javascript
<!DOCTYPE js-market-config>
enableMarket(1);
products:{
a:[title:"<your product title>" amount:"29,currency,"USD""]
config:[marketfile:"<html file name>" useable:(1)]
```

And for use it you need to code this on HTML:

```html
<!DOCTYPE marketable-html>
<body class="market">
<div importjs="1" class="marketable-product">
<importjs cdl="./<javascript file name>" importstring="<product name, example a>"/>
</div>
</body>
```

And now you have a market!