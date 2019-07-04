## vueCLI使用axios(全局)
***
* ### 每个vue组件有独立的作用域。要全局使用可以把axios挂载到Vue的原型上。然后在组件内通过this访问
```jsx
import Vue from 'vue'
import axios from 'axios'

Vue.prototype.axios = axios


//在组件中
this.axios(opt).then(fn)
```
参考自：_https://segmentfault.com/q/1010000012392047/a-1020000012393728_