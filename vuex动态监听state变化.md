store.js
```jsx
const  getters = {
    skin : state => state.Skin.primaryColor
}
//skin结构，例：{background-color:"#fff"}
```

需要监听的vue文件
```jsx
computed: {
    ...mapState({
      skin: state => state.Skin.primaryColor["background-color"]
    })
},
  watch: {
    skin(val) {
       //打印改变后的值
       console.log(val);
    }
  },
```