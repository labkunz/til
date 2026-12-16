# Using computed properties effectively

其實這是發生一個很有趣的情況:  
當我透過 `computed` 去建立好相對應的衍生值，要拿去使用的時候，我都會忘記加上 `.value`  
結果就是都拿到 `[object Object]`  

想說要痛定思痛去記下來，但突然靈光一閃: `.value` 這個用法不就跟 `ref` 的機制很像嗎?  
於是先簡單地去查他們兩個的關係:  

| 比較項目 | `ref` | `computed` |  
| TS 型別 | `Ref<T>` | `ComputedRef<T>` |  
| 建立物件 | `RefImpl` | `ComputedRefImpl` |  

這樣看起來，感覺其實兩者的關聯很大
甚至是可以說: **`ComputedRef<T>` 其實就是由 `Ref<T>` 繼承而來的**  

稍微去翻一下 Vue 的 source code:  

```typescript
interface BaseComputedRef<T, S = T> extends Ref<T, S> {
  [ComputedRefSymbol]: true
  /**
   * @deprecated computed no longer uses effect
   */
  effect: ComputedRefImpl
}

export interface ComputedRef<T = any> extends BaseComputedRef<T> {
  readonly value: T
}

export interface WritableComputedRef<T, S = T> extends BaseComputedRef<T, S> {
  [WritableComputedRefSymbol]: true
}
```

[來源(version 3.5.47)](https://github.com/vuejs/core/blob/main/packages/reactivity/src/computed.ts#L19-L33)  

所以其實可以理解為: `computed` 本身的功能，其實就是由 `ref` 這邊繼承而來的。  
那兩個都需要使用 `.value` 去取得實際資料，那應該也不奇怪了。  
對我來說，應該也可以幫助我自己加深印象?  