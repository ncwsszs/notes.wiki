## 常用css样式
***
* ### div垂直居中
html:
```jsx
<div id = "testclass">
test
</div>
```
css:
```jsx
#testclass {
  display: flex;//设置为flex一些浏览器不支持
  justify-content: center;//水平居中
  align-items: center;//垂直居中
}
```
上述代码，test将在div中垂直水平居中