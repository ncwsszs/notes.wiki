## CSS让背景图片居中显示的方法
上代码：_第一个center表示水平居中，第二个center表示垂直居中_
html:
```jsx
<div class="title"></div>
```
css:
```jsx
background: url("images/titleborder.png") center center no-repeat;
```
也可以令图片靠近div顶部
```jsx
background: url("images/titleborder.png") center top no-repeat;
```
或
```jsx
background: url("images/titleborder.png") center 0 no-repeat;
```
参考自：_https://www.jianshu.com/p/974f392230b6_