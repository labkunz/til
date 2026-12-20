# the CORS mechanism  

以前知道有這個機制，但一直以來都沒有去理解整個脈絡。  
趁這次機會去查詢並記錄下來。  

早期在瀏覽器的設計機制上，就是可以發送請求去拿到資料，而拿到資料後會直接體現在元素上面，例如：  
- <img> 設定其他網域的圖片，載入後顯示在上面  
- <form> 可以發送相關資料到伺服器端  

隨著開發環境的變化，原本直接作用在元素上的資料，開始會透過 JavaScript 去做處理。  
可是瀏覽器沒有這個機制，所以後續才加上了 CORS 的溝通方式：  
- 當需要使用這個模式時，會先發送一個請求去詢問**伺服器端**是否可以接受這個模式？  
    - 伺服器端同意：正式發送請求  
    - 伺服器端不同意：**瀏覽器**就會先擋下來  
- 拿到回應後，**瀏覽器**一樣去檢查相關內容：
    - 有符合的 `Access-Control-Allow-Origin`：交付給 JavaScript 處理  
    - 沒有符合的 `Access-Control-Allow-Origin`：**瀏覽器**一樣會擋下來  

而這一套可以實用的，就會是當我們 `fetch` 發送前去設定的 `header`：

```javascript
const response = await fetch('https:api/', {
    methods: 'POST',
    header: {
        "Content-Type": "application/json"  // 透過這邊來設定
    },
    body: JSON.stringify(data)
})
```

而如果要用回以前模式的發送方式，會需要調整改動 `fetch` 的設定：  

```javascript
const response = await fetch('https:api/', {
    methods: 'POST',
    mode: 'no-cors',    // 關閉 CORS
    header: {
        "Content-Type": "text/plain; charset=UTF-8"  // 替換模式
        // 或者替換成以下的選項：
        // application/x-www-form-urlencoded
        // multipart/form-data
    },
    body: JSON.stringify(data)
})
```

