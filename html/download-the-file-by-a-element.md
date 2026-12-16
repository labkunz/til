# Download the file by a element  

以前有使用 JavaScript 建立一個 a 元素，單純執行它下載的動作。  
但沒有實際在 a 元素上設定 download 這個屬性，有點搞混所以留下相關紀錄。  

一般來說，通常我們要放相關導向的連結，都會使用 a 元素去做到：  

```html
<a href="https://example.com">example page</a>
```

如果我們要讓使用者改成要下載，其實加上屬性 `download` 就可以做到：  

```html
<a href="https://example.com/picture.png" download>download the picture</a>
```

這樣瀏覽器就會透過我們設定的 `href` 去抓取這個 url 的檔案並下載。  
而且會保持原始檔名。  
若不想要使用原始檔名，則可以在 `download` 上面自行設定。

```html
<a href="https://example.com/picture.png" download="image.png">download</a>
```

下載下來就會是使用 `image.png` 而不是 `picture.png` 了。  