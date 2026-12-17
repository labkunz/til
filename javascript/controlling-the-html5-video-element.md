# Controlling the HTML5 Video element  

關於 HTML5 提供 video 元素，讓網頁可以去播放影片。  
以前有簡單的認識，直到現在才真的去理解它其實有提供很多東西可以去做到相關的操作。  

首先，我們可以操作 `video.play()` 去播放影片。  
這個方法並不是單純的 function，是一個**非同步** function。
因為有牽涉到影片是否載入完成，或是瀏覽器播放的相關政策等等，故在開發上需要應用時需要考慮到這部分。  

```javascript
try {
    const video = document.querySelector('#video')

    await video.play()

    console.log('play success')
} catch(error) {
    console.log('play failed')
}
```  

再來，也有提供相對應的屬性與事件可以使用。
這次有碰到幾個印象深刻的，並套用在實際開發上:  

#### 1. Event `timeupdate` + Attribute `currentTime`  

如果說到需要「在播放影片後 3 秒後要做 xxx 處理...」，最直覺的做法會是什麼呢?  
以往碰到這種狀況，基本上對於這種情境的經驗，我想大家可能都會這樣做:  

假設情境是「在播放影片後 3 秒後停止播放」  

```javascript
setTimeout(() => {
    const video = document.querySelector('#video')

    video.pause()
}, 3000)
```

雖然確實可行，可是詳細了解 `setTimeout()` 的機制，會知道說他的目的是指定時間**之後**去執行**我們設定的程式區段**。  
與**3 秒後停止播放**這件事情，看似很相近，但實際上我覺得會有些微的落差。  
加上播放影片，是極其講究時間的。想想看: 如果我影片看到一個段落想要按下暫停，卻因為其他的因素影像，多跑了 1 秒影片才停止，這個感受會是什麼樣子?  
我自己覺得有可能是網路頓、還是網頁開始卡卡的臆測開始會出現。  
所以有沒有更好的方式可以使用?  

```javascript
const handleTimeupdate = event => {
    const video = event.target
    const { currentTime } = video

    if (currentTime >= 3) {
        video.pause()
    }
}
```
```html
<video @timeupdate="handleTimeupdate" ...></video>
```

假設我們在使用框架寫法上，其實是可以完全依賴 video 元素提供的 `timeupdate` 事件與 `currentTime` 屬性來做到相關操作:  
- `currentTime`: 目前影片的播放時間  
- `timeupdate`: 每當 `currentTime` 更新時就觸發  
這樣一來可以以更穩定的基礎去做到原本的需求。  

