## 子DIV浮动（float）后父DIV高度自动失效解决方案
***
* 设置父元素也为float以下是我的代码仅供参考
```jsx
<template>
  <div id="personalcenter">
    <div style="width:80%;">
      <!-- 轮播图 -->
      <div class="personalline turnimage">轮播图</div>
      <!-- 1、事务中心 2、一周会议 3、一周日程 4、通知 5、常用应用 -->
      <div class="personalline personalline2">
        <!-- 1 2 3 4 -->
        <div class="personalline2moudle" style="background-color:#ee00ee;width:80%;">
          <!-- 1 2 -->
          <div class="personalline2moudle" style="background-color:#000eee;width:50%;">
            <div style="height:50%;">事务中心</div>
            <div style="height:50%;">一周会议</div>
          </div>
          <!-- 3 4 -->
          <div class="personalline2moudle" style="background-color:#eee000;width:50%;">
            <div style="height:50%;">一周日程</div>
            <div style="height:50%;">通知</div>
          </div>
        </div>
        <!-- 5 -->
        <div class="personalline2moudle" style="background-color:#00ee00;width:20%;">常用应用</div>
      </div>
      <!-- 我的数据中心 -->
      <div class="personalline">我的数据中心</div>
    </div>
  </div>
</template>

<script>
export default {};
</script>

<style scoped>
#personalcenter {
  display: flex;
  justify-content: center;
  /* align-items: center; */
}
.testiframe {
  background-color: #f5f5f5;
  border: 1px solid #000000;
  width: 100%;
}
.turnimage {
  min-width: 1000px;
  height: 300px;
}

.personalline {
  width: 100%;
  border: 1px solid;
}
.personalline2 {
  float: left;
  height: 700px;
}
.personalline2moudle {
  height: 100%;
  float: left;
}
</style>

```
参考地址：_https://blog.csdn.net/zhangzeyuaaa/article/details/50013039_
_https://wiki.jikexueyuan.com/project/liujinsheng/note/float%E9%80%A0%E6%88%90%E7%9A%84%E9%AB%98%E5%BA%A6%E5%A1%8C%E9%99%B7.html_