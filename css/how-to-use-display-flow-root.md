# How to use `display: flow-root`  

其實在我的經驗上，目前關於做切版的手法，基本上都在使用 Flexbox / Gridbox 的方式去做。  
以前早期還需要使用 `float: left` 來做到的特定排版的做法，只有在查詢相關文章時才會看到。  
那剛好看到關於這部分的介紹，先記錄下來。  

對於使用 `float: left` 等等方式去做排版，雖然做得到，但同時會有產生一些副作用：  
- 元素高度塌陷  
- 排版規則會互相影響  

而為了消除這些副作用，會有額外的方法去做處理：  
- `overflow: hidden / auto`  
- `::after { clear: both; }`  
- `display: table`  

但這些方法，在不同情境下又會衍生出不同的效果出來，以至於使用上並不是可以做到萬用處理的方式。  

不過使用 `display: flow-root` 來處理，基本上就可以達到這個效果。  
只要在需要用到 `float` 的同源元素上套用，就可以為這個區塊建立起 BFC (Block Formattin Context、區塊格式化上下文)。  
這個效果就是讓區塊回到最基本設定的行為，不會再被 `float` 所干擾了。  