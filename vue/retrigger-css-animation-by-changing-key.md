# retrigger CSS animation by changing key

目前情境是我透過 <transition> 元素去搭配 `v-if` 做到點擊時會出現類似 Toast 元件效果的提示動畫。  
而我套用後在測試時，發現連續點擊按鈕時，並不會重新觸發動畫。  

```javascript
const visible = ref(false)

const handleClick = () => {
    visible.value = true
}
```
```html
<transition name="pop-and-gone">
  <div 
    v-if="visible" 
    @animationend="visible = false"
    class="toast">
    已儲存！
  </div>
</transition>

<button type="button" @click="handleClick">儲存</button>
```
```css
.pop-and-gone-enter-active {
  animation: showAndHide 2s ease forwards;
}

@keyframes showAndHide {
  0%   { opacity: 0; transform: translateY(10px); }
  15%  { opacity: 1; transform: translateY(0); }
  85%  { opacity: 1; transform: translateY(0); }
  100% { opacity: 0; transform: translateY(-10px); }
}
```

原因可能是因為當我連續點擊時，其實我的 `visible` 還處在 `true` 的狀態。  
當狀態沒有變動，動畫當然也不會相對應的去更新。  

而 Vue 的屬性 key 更新時，會有讓元素重新渲染的特性。  
因此可以搭配 key 去做到更新，強迫重新建立元素後讓動畫重新執行。

```javascript
const visible = ref(false)
const retriggerValue = ref(0)

const handleClick = () => {
  visible.value = true
  retriggerValue.value++
}
```
```html
<transition name="pop-and-gone">
  <div 
    v-if="visible" 
    :key="retrigger"
    @animationend="visible = false"
    class="toast">
    已儲存！
  </div>
</transition>

<button type="button" @click="handleClick">儲存</button>
```