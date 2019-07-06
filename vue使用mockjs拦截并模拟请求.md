## vue使用mockjs拦截并模拟请求
***
### 1. 首先安装mock.js
`npm install mockjs --save-dev`
### 2. 在js中引用mock.js
新建mock.js并引用:
`import Mock from 'mockjs'`
### 3. 然后根据mock文档写具体拦截
```jsx
import Mock from 'mockjs'
Mock.mock(/\/personalcenter\/selectmeetplan/, {//这里的url地址其实可以换成一个字段，比如msg,下边请求时候对应就可以
  'ID': '@string(5,5)',
  'TITLE': '@csentence(1,10)',
  'ZS':'@integer(1,5)'
})
```
参考自：_https://www.jianshu.com/p/a7c738c04134_
### 4. 关于有参数的请求
url可以用正则表达式
参考：_https://blog.csdn.net/qq_32340877/article/details/81221825_