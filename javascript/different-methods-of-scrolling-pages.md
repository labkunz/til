# Different methods of scrolling pages  

目前有遇到過兩種滾動頁面的操作方式:  
- `container.scrollTo()`  
- `targetElement.scrollIntoView()`  

這兩個雖然都可以做到滾動效果，但是意義不同:  
- `scrollTo()`: 讓**滾動容器**自己滾到指定的座標位置。  
- `scrollIntoView()`: 針對**指定元素**滾到可視範圍裏面。  

而很有趣的，`scrollTo()` 這個方法會被包裝成 `Promise` 回傳結果。  
所以有必要的話，甚至是可以銜接 `await` 去做點什麼，不過一般來說通常只是要這個行為而已。  

有時候使用這個動作，不一定會成功。  
我自己碰到的狀況，簡單來說就是: **找錯可滾動的區塊了**。  
雖然檢查工具上可以顯示出 `scroll` tag 來指明出來，但可能因為 CSS / HTML 的特性而誤會。  

這時候可以做一點操作去確認目前到底是誰可以做滾動:  

#### 1. `element.scrollTop`  

這個屬性可以直接顯示目前對於上方的滾動距離落差還有多少，如果為 0 表示已經到達最高點。  
那此時可以在檢查工具裡面直接輸入 JavaScript 做相關操作:  

```javascript
// 先確認當前距離，通常以 html 元素為主  
console.log(document.documentElement.scrollTop)

// 再來可以手動輸入滾動，確認有沒有執行
document.documentElement.scrollTo({
    top: 300,
    behavior: 'smooth'
}).then(() => console.log('success!'))

// 根據 Promise 回傳的狀態就可以判定是否有成功做滾動
// 或者也搭配 scrollTop 再度確認
```

*註: 在檢查工具執行，直接使用簡短的 `then()` 會比較簡潔快速，實際的程式碼我喜歡使用 `async/await` 來做，會比較清楚*  

#### 2. DOM 搜尋  

但如果可能的對象很多，已經確認完 <html> 本身不是滾動的發生點時，可以把所有 DOM 篩選一遍，至少先確認出來誰有滾動功能。  
在已經滾動一段距離的狀況下，一樣可以在檢查工具執行:  

```javascript
[...document.querySelectorAll('*')].filter(el => el.scrollTop > 0)
```

這樣一來至少就知道是誰有滾動功能，就可以一一去做確認。