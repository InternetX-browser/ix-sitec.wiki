# :octocat: How to make a game (With Cats)

For make a game with cats you need to make this on editor's JavaScript:

```javascript
// Game with cats
/?game-create:path1/
<!DOCTYPE registry>
<reg create="such-id:cat" registry="set-image,(url,https://github.githubassets.com/images/icons/emoji/octocat.png); width,{64px};height,{64px}">
<reg create"such-id:keymap" registry="set-image(url,https://github.githubassets.com/images/icons/emoji/basecamp.png); width,{64px};height,{64px}">
</!DOCTYPE>
/?game-create:path2/
<!DOCTYPE js>
if ;such:cat; => {
case impact;
sound "./boing.ogg";
go-up: 20px;
go-down: 20px;
case difficulty;
if difficulty => {
case 0;
random.cat=10%;
case 2;
random.cat=50%;
case 4;
random.cat=100%;
}
}
if ;such:keymap; => {
case 1;
random.cat=50%,auto=1;
case 0;
random.cat=0%,auto=0;
}
</!DOCTYPE>
<!DOCTYPE js-config>
/?game-create:path3/
config ;such:keymap; => {
case ;keyboard:key/a;;
random.cat=50%;
case ;keyboard:key/o;
random.cat=0%;
msgbox/You lose!/;
}

html-used:1

</!DOCTYPE>
```

Now you need to create a HTML with this code:

```html
<!DOCTYPE html>
<body>
<div class="page" importjs="1">
<importjs cdl="./<javascript file name>" importstring="file">
</div>
</body>
```

Save and, play!