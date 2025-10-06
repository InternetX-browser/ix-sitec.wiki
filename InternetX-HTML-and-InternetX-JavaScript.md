# InternetX HTML and InternetX JavaScript :neckbeard:

## Market Pages

InternetX haves custom things for HTML and JavaScript, here you have a `market` page, `//` are a simple tip:

```html
// We name this file how "main.html"
<!DOCTYPE marketable-html>
<body class="market">
// This is for make function the market. Product "a"
<div importjs="1" class="marketable-product">
<importjs cdl="./javarket.js" importstring="a"/>
</div>
// This is other product "b"
<div class="marketable-product2" importjs="1">
<importjs cdl="./javarket.js" importstring="b"/>
</div>
</body>
```

On the JavaScript file named "javarket.js" we place this code:

```javascript
// The "!DOCTYPE" is for the configuration.
<!DOCTYPE js-market-config>
enableMarket(1);
// Here the products. If you need to more products but the letters from the alphabet is less that your products use this: "a1" or "b1", more, "a2" "b2" and the letter and count what you need.
products:{
a:[title:"TV" amount:"100,currency,"USD""]
b:[title:"TV control" amout:"10,currency,"USD""]
config:[marketfile:"main.html" useable:(1)]
```

## Web Pages

For the `web` pages you have this things:
1. Text Box
2. Titles
3. Texts
4. Images

### Text Box

For make a text box you need to write this code, on the JavaScript:

```javascript
// We name this file how textbox.js
// We program a text box that can make a text on your screen.
<!DOCTYPE js-css-program>
css:1,code;{
lines-colapse="a-line;positions:,representsymbol:"|", b-line;positions:,representsymbol:"-";width:"30",height="24", c-line;positions:,representsymbol:"|", d-line;positions:,representsymbol:"-";width:"30",height:"30", id="textbox""
}
</!DOCTYPE>
<!DOCTYPE js-config>
// Program a search box
if "textbox",{
case Write:"Hacked";
msgbox/You are hacked?/;
case Write:"hello";
msgbox/Hello is a letter for say Hi to other person./
}

html-used:1
</!DOCTYPE>
```

And on the HTML:

```html
<!DOCTYPE html>
<body>
<div class="page" importjs="1">
<importjs cdl="./textbox.js" importstring="file">
</div>
</body>
```

### Titles

> [!NOTE]
> Titles can be have fonts. You can see fonts on the "Texts".

For make a title you have special titles. Titles on this table:

| Code | Preview          | Functions |
| ------- | ------------------ | ----- |
| \<h1>Rock\</h1>| <img src="https://github.com/user-attachments/assets/4e42ab70-a427-41d4-bb8b-c81f752cf4e3"> | ✅ |
| \<h2>Rock\</h2> | <img src="https://github.com/user-attachments/assets/faa59a2b-bff5-4681-94c6-e31081549fd9"> | ✅ |
| \<h3>\Rock\</h3>  | <img src="https://github.com/user-attachments/assets/ae95cd3d-a75c-4de8-926f-6b58c909e52d"> | ✅ |

Example (On HTML):

```html
// We name this how "example.html"
<!DOCTYPE html>
<h1>Hello persons!</h1>
<h2>This is a example page. But</h2>
<h3>Welcome!</h3>
```

### Texts

For texts you need to use `<p></p>`, on the `<p>` you place the text. The text haves fonts, here you have a examples:

Trebuchet MS:

```html
<!DOCTYPE html>
<html>
<head>
<style>
body {
  font-family: 'Trebuchet MS', sans-serif;
}
</style>
</head>
<body>

<h1>Lorem ipsum dolor sit amet</h1>

<p>Lorem ipsum dolor sit amet.</p>
<p>0 1 2 3 4 5 6 7 8 9</p>

</body>
</html>
```

Times New Roman:

```html
<!DOCTYPE html>
<html>
<head>
<style>
body {
  font-family: 'Times New Roman', serif;
}
</style>
</head>
<body>

<h1>Lorem ipsum dolor sit amet</h1>

<p>Lorem ipsum dolor sit amet.</p>
<p>0 1 2 3 4 5 6 7 8 9</p>

</body>
</html>
```

Cournier New:

```html
<!DOCTYPE html>
<html>
<head>
<style>
body {
  font-family: 'Courier New', monospace;
}
</style>
</head>
<body>

<h1>Lorem ipsum dolor sit amet</h1>

<p>Lorem ipsum dolor sit amet.</p>
<p>0 1 2 3 4 5 6 7 8 9</p>

</body>
</html>
```

Normal:
```html
<!DOCTYPE html>
<h1>"My Text!" page</h1>
<p>My text! Text! Hello!</p>
```

> [!NOTE]
> With titles, images, texts and text boxes you can make a `align="center"` code for make on the center the thing.

### Images

For use images you need to type `<img src="">`, on `src` type the image's link or the image from project with `./` and image name. you can use `width` and `height`. Place on `width` 20px and on `height` 20px and your image is 20 x 20!

Example:

```html
// The style "background-image: url()" is for a image for the background with the image's URL.
<!DOCTYPE html>
<body style="background-image: url(https://fotografias.lasexta.com/clipping/cmsimages02/2019/04/12/4CDEE1E5-D78D-45D0-8D60-C555B6B58F2A/default.jpg?crop=1024,576,x0,y0&width=1900&height=1069&optimize=low)"
<h1>I m a g e</h1><br>
<img src="https://docs.github.com/assets/cb-5440/mw-1440/images/help/writing/escaped-character-rendered.webp">
</body>
```

### And it's all! Bye 👍