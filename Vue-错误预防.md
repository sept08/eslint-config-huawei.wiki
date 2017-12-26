与Vue错误预防相关规则

* **禁止在计算属性中包含异步方法调用**

computed属性异步可能导致不确定行为，如果需要异步计算属性，请考虑使用附加插件[vue-async-computed](https://github.com/foxbenjaminfox/vue-async-computed)

规则设置: [vue/no-async-in-computed-properties](https://github.com/vuejs/eslint-plugin-vue/blob/master/docs/rules/no-async-in-computed-properties.md)
```js
'vue/no-async-in-computed-properties': 'error',
```

* ****