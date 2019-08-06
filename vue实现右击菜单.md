参考：_https://blog.csdn.net/halo1416/article/details/82824577_

_https://www.cnblogs.com/sxz2008/p/7058778.html_

```jsx
<template>
  <div id="content" @contextmenu.prevent="rightShow($event)" @click="closeShow">
    2222
    <ul
      id="rightMenu"
      ref="rightMenu"
      style="width: 100px;"
      :style="{top:top,left:left,right:right,display:display}"
    >
      <li @click="newclick">新建</li>
      <li>打开</li>
      <li>保存</li>
      <li>关闭</li>
    </ul>
  </div>
</template>

<script>
export default {
  data() {
    return {
      top: "",
      left: "",
      right: "",
      display: ""
    };
  },
  mounted() {
    this.display = "none";
  },
  methods: {
    rightShow(event) {
      var mx = event.clientX;
      var my = event.clientY;
      var rmWidth = this.$refs.rightMenu.style.height;
      var pageWidth = document.documentElement.clientWidth;
      if (mx + rmWidth < pageWidth) {
        this.left = mx + "px";
        this.top = my + "px";
      } else {
        this.right = mx + "px";
        this.top = my + "px";
      }
      this.display = "block";
      return false;
    },
    closeShow(){
      this.display = "none";
    },
    newclick(){
      alert("新建");
    }
  }
};
</script>
<style scoped>
#rightMenu {
  list-style: none;
  background: gainsboro;
  border: solid 1px darkgrey;
  margin: 0px;
  padding: 5px;
  position: absolute;
  /*left: 0px;*/
  top: 0px;
  display: none;
}
#rightMenu li {
  border-bottom: solid 1px darkgrey;
}
</style>

<style>
</style>

```

另外这是网上找到的其他人写的：
_https://www.cnblogs.com/sxz2008/p/6953082.html_