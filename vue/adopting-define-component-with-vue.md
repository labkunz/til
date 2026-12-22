# Adopting `defineComponent()` with Vue  

一般使用 Vue 來做前端開發上，通常會搭配 Vite 直接建立出專屬的 Vue 環境專案。  
在這個環境下，我們就可以建立出 `*.vue` 的這種檔案，裡面可以直接寫: 
- <script setup>  
- <template></template>  
- <style scope>  

這個格式可以稱呼成 **SFC** (Single File Component)。  
而在沒有編譯的狀態下，`*.vue` 這個檔案的形式就無法使用。  
沒有環境去幫忙拆解，基本上是會看不懂這個格式的。  

最近認識到，其實是可以套用另一種格式去寫 Vue，也就是使用 `defineComponent()`。  
接下來我們把這兩種比較放在一起來看看:


#### SFC (`*.vue`)

```vue 
<script setup>
import { ref, computed } from 'vue'

const count = ref(0)

const presentCount = computed(() => `目前計數: ${count.value}`)

const handleClick = () => count.value++

</script>

<template>
    <div class="wrapper">
        <button type="button" @click="handleClick">Click Me</button>
        <p>{{ presentCount }}</p>
    </div>
</template>

<style scope>
.wrapper {
    width: 300px;
    margin: 0 auto;
    text-align: center;
}

.wrapper button {
    border: 0;
    border-radius: 8px;
    padding: 8px 18px;
    display: flex;
}
</style>
```

[官方文件](https://vuejs.tw/guide/scaling-up/sfc)

#### `defineComponent()`  

```javascript
import { ref, computed } from 'vue'
import '/style/sample.css'

const Sample = defineComponent({
    setup() {
        const count = ref(0)

        const presentCount = computed(() => `目前計數: ${count.value}`)

        const handleClick = () => count.value++

        return {
            presentCount,
            handleClick
        }
    },
    template: /* html */ `
        <div class="wrapper">
            <button type="button" @click="handleClick">Click Me</button>
            <p>{{ presentCount }}</p>
        </div>
    `
})
```

兩者其實使用起來感受上會很不一樣，我自己也花了一點時間去習慣這個模式。  
如果是從 SFC 換成 `defineComponent()` 的寫法上，像是 template / style 這兩者會需要另外從別的地方引入。  
另外比較特別的地方是: SFC 其實編譯後，也會是變成 `defineComponent()` 所定義出來的格式。