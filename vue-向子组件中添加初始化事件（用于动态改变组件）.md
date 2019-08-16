以elementui的颜色选择器为例子
参考：_https://www.cnblogs.com/7qin/p/9607272.html_

_https://blog.csdn.net/will5451/article/details/80651741_

_https://github.com/ElemeFE/element/blob/dev/packages/color-picker/src/main.vue_

el-color-picker动态改变组件中标签属性并向组件添加标签

代码：
```jsx
          <el-color-picker
            @click.native="primary($event)"
            v-on:active-change="activeChange($event)"
            v-on:change="Change"
            ref="elColorPicker"
            style="float:right;border:0px solid red;width:20px;height:20px;display:postion;color:#000;"
            size="mini"
            v-model="color3"
            show-alpha
          ></el-color-picker>
```

```jsx
    primary(e) {
      let colordropdowns = document.getElementsByClassName("el-color-dropdown el-color-picker__panel");
      let colordropdown = colordropdowns[colordropdowns.length-1];
      let colordropdownbtns = colordropdown.lastElementChild;
      let inputcolor = colordropdownbtns.firstElementChild.firstElementChild.firstElementChild;
      inputcolor.style.backgroundColor = this.color3;
      if(colordropdownbtns.lastElementChild.id!="mydiv"){
        var bt = document.createElement("div");
        bt.id = "mydiv";
        bt.style.width = "100%";
        bt.style.textAlign = "center";
        bt.style.marginTop = "5px";
        
        var mybtn = document.getElementById("mybtn");
        bt.appendChild(mybtn);
        colordropdownbtns.appendChild(bt);
      }
      return;
    },
```