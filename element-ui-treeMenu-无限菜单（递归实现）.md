思路参考：_https://www.jianshu.com/p/84eb67487113_

总的来说就是封装一个递归组件，直接上代码：

子组件（递归组件）：
```jsx
<template>
  <div>
    <template v-for="item in model">
      <div :key="item.id">
        <template v-if="item.isleaf">
          <el-menu-item :index="item.id">
            <span>{{item.title}}</span>
          </el-menu-item>
        </template>
        <template v-else>
          <el-submenu :index="item.id">
            <template slot="title">
              <span>{{item.title}}</span>
            </template>
            <tree-menu :model="item.child"></tree-menu>
          </el-submenu>
        </template>
      </div>
    </template>
  </div>
</template>

<script>
export default {
  name: "treeMenu",
  props: ["model"]
};
</script>

<style>
</style>

```
父组件调用

```jsx
<el-menu style="width: 200px;height:100%;" id="menu" background-color="#ffffff1e" text-color="#ffffff" >
   <treeMenu :model="menusdata"></treeMenu>
</el-menu>
```
数据：
```jsx
      menusdata: [
        {
          id: "1",
          icon: "el-icon-location",
          title: "导航一",
          isleaf: false,
          child: [
            {
              id: "3",
              icon: "el-icon-location",
              title: "导航1.1",
              isleaf: true,
              url: "",
              child: []
            },
            {
              id: "4",
              icon: "el-icon-location",
              title: "导航1.2",
              isleaf: true,
              url: "",
              child: []
            }
          ]
        },
        {
          id: "2",
          icon: "el-icon-location",
          title: "导航二",
          isleaf: true,
          url: "",
          child: []
        }
      ]
```