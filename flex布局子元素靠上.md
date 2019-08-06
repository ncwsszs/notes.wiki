父元素：
```jsx
.main {
  display: flex;
  justify-content: center;
  align-items: flex-start;
  flex-wrap: wrap;
}
```
上方子元素
```jsx
.header {
  height: 50px;
  width: 100%;
}
```
中间子元素
```jsx
.panel {
  float: left;
  background-color: rgba(112, 112, 112, 0.336);
  box-shadow: 0 2px 12px 0 rgba(0, 0, 0, 0.1);
  display: flex;
  justify-content: center;
  align-items: center;
  margin-right: 20px;
  margin-bottom: 20px;
  cursor: pointer;
}
```