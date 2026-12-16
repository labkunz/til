# An absolutely positioned element can exceed its parent's width

首先前提是，這個目標元素的父元素，是已經有設定是非 `static` 的 position 內容。  

而以往使用 absolute 元素去做調整時，很常直接使用 `inset properties` 直接去調整定位。  
但這次使用上，我換了另一種方式去做:  
- `inset properties` 只設定在父元素內，也就是只會設定到 0。  
- 如果需要推離開父元素，則加上 `margin` 去推。  

```html 
<!-- html 結構 -->
<div class="parent">
    <div class="child"></div>
</div>
```
```css 
.parent {
    width: 200px;
    height: 200px;

    position: relative;

}
.child {
    width: 100px;
    height: 100px;

    position: absolute;
    top: 0;
    left: 0;

    margin-top: -100px;
    margin-left: -100px;
}
```

不過在使用這個模式去設定時，當**父元素尺寸小於目標元素**時，目標元素會受限於父元素  

```css
.parent {
    width: 50px;
    height: 50px;

    position: relative;

}
.child {
    width: 100px;
    height: 100px;

    position: absolute;
    top: 0;
    left: 0;

    margin-top: -100px;
    margin-left: -100px;
    /* 實際的 child 大小會與 parent 相等 */
}
```

如果要處理這個情況，反而原本習慣使用的 `inset properties` 直接去設定可以避免。  
或者是利用 `min-width` / `white-space: nowrap` 等等樣式設定去做到這件事。  