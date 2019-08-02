@contextmenu.prevent="rightShow()"

v-on:contextmenu.prevent = "事件名称"

_https://www.cnblogs.com/sxz2008/p/7058778.html_

下面是普通方法：

```jsx
  mounted() {
    this.$nextTick(() => {
      document.getElementById("content").oncontextmenu = function(e) {
        e.preventDefault();
      };
      document.getElementById("content").onmouseup = function(oEvent) {
        if (!oEvent) oEvent = window.event;
        if (oEvent.button == 2) {
          console.log("鼠标右击了");
        }
      };
    });
  },
```