# background image performance  

在 `background-image` 中，通常都是直接設定需要使用的圖片 url 來源。  

```css
.gallery-item {
    background-image: url('gallery.jpg');
}
```

但現在如果有其他的考量:  
- 需要配合高解析螢幕  
- 搭配現代圖片格式(ex: `.avif` / `.webp`)  
- 需要考慮到網路狀態與效能情況  

可以使用 `image-set()` 這個方法去套用。  
主要是可以提供多個來源來應對不同情況，而選取的基準是透過**瀏覽器**去動態選取。  

其中有兩種選用的設定:  
- `type()`: 指定圖片檔案格式  
- `1x / 2x (resolution)`: 每像素點數，這部分是針對解析度的特別設定。  
    * `1x`: 針對傳統螢幕，1 個 CSS 像素等同於 1 個實體像素  
    * `2x`: 高解析度螢幕(ex: MacBook Retina / 多數 iPhone 高解析螢幕)  
    * `3x`: 更高設定，但目前我不知道可以應用在哪裡  

```css 
.gallery-item {
    background-image: image-set(
       url("gallery.avif") type("image/avif") 1x,
       url("gallery-2x.avif") type("image/avif") 2x,
       url("gallery.webp") type("image/webp") 1x,
       url("gallery-2x.webp") type("image/webp") 2x,
       url("gallery.jpg") type("image/jpeg") 1x,
       url("gallery-2x.jpg") type("image/jpeg") 2x
    );
}
```

### 參考來源  

- [Chrome for Developer](https://developer.chrome.com/docs/modern-web-guidance/guides/performance/deliver-optimized-decorative-images?hl=zh-tw)  
- [MDN document](https://mdn.club.tw/en-US/docs/Web/CSS/image/image-set)  