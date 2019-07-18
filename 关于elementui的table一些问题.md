## 关于elementui的table一些问题
***
* ### 如何使用loading加载
```jsx
<el-table :data="tableData" style="width: 100%" v-loading="loading" tooltip-effect="light" @row-click="showdetail">
</el-table>

data() {
    return {
        loading: false
    }
}
```
ps:_将loading设置为false表示加载完成，设置为true表示正在加载_
* ### 如何改变某一列文字显示不下时出现的提示框
```jsx
<el-table :data="tableData" tooltip-effect="light">
    <el-table-column show-overflow-tooltip>
    </el-table-column>
</el-table>
```
ps:_设置tooltip-effect属性为light或dark（在el-table-column中设置show-overflow-tooltip就可以显示提示）_
* ### 行点击事件
html:
```jsx
<el-table :data="tableData" @row-click="showdetail">
</el-table>
```
js方法
```jsx
    showdetail(row, event, column){
        console.log(row);
    }
```
ps:_注意row-click后跟的方法不要加括号_

* ### element-ui多选框reserve-selection指定row-key保留数据更新之前的数据
html:
```jsx
        <el-table
          :data="memberdata"
          style="width: 100%"
          height="95%"
          v-loading="loading"
          @row-click="clickRow"
          ref="membertable"
          :row-style="{cursor:'pointer'}"
          row-key="userId"
        >
          <el-table-column :reserve-selection="true" type="selection" width="55"></el-table-column>
          <el-table-column prop="userName" :label="rolename" width="180"></el-table-column>
        </el-table>
```
注意：**reserve-selection**属性需要放在列上

参考自：_https://www.cnblogs.com/steamed-twisted-roll/p/9629681.html_