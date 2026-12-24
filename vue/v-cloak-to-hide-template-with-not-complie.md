# Use `v-cloak` to hide uncompiled template  

開發上因應目前專案環境，故使用 Vue 的情境通常都是使用 CDN 來掛入去做開發。  
而在找相關節點去掛入時，變成只有指定節點以下會接手讓 Vue 去做處理。  

那在處理期間，會有一些元素從未編譯進入到編譯的這段，有可能會自己暴露出來。  
尤其是一些因特定狀態而出現或隱藏的 Modal / Toast 等等。  

Vue 其實有給一個專用屬性 `v-cloak`  
[官方說明](https://vuejs.org/api/built-in-directives.html#v-cloak)  

簡單來說就是專門用來隱藏未編譯的模板區塊。  
只要在指定元素上加上這個屬性，去搭配 CSS 規則就可以做到隱藏了:  

```css
/* 這個建議直接寫在對象內，如果分檔案去設定可能會有載入的時間差 */
[v-cloak] {
    display: none;
    /* 如果想要完全確保這個隱藏狀態，可以考慮加個 important */
}
```

```vue
<div v-cloak class="modal-frame" @click.self="closeModal">
    <div class="modal-body">
        <button type="button" @click="submitContent">Submit</button>
    </div>
</div>
```