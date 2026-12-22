# Get URL information  

`window` 參數上，其實利用 `location` 這個參數，就可以取得關於網址的不同資訊。  
- `location.search`: 關於網址後帶上的 query，也就是 `?` 後面的資訊  
- `location.href`: 完整網址  

以前在使用 Vue 的環境去做開發時，搭配 Vue Router 時可能太習慣使用他的模式去做。  
所以沒有探索過: 其實這個是原生環境下就可以取得的。  
而 Vue Router 的好處就是把網址相關的資訊也轉變成響應式模式，更好去做操作。  