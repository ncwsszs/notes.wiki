## vue 路由管理

***
一般来说一个web项目一般会有很多页面，但是vue项目是单页面应用，也就是说，整个web项目相当于只有一个页面，这个时候就需要用到路由管理。
vue 脚手架已经帮我们做了很多工作，所以创建一个vue router非常简单，下面来说一下把。
### 1. 用命令行创建路由管理
* 首先安装路由插件，进入你的vue项目根目录执行`npm install vue-router`等待安装完成
* 安装完成后项目里会多出一个router.js文件，在这里你就可以配置路由

其他的地方用`<router-link to="/about">About</router-link>`方式或者`router.push(...)`方式
具体请参见[官网介绍](https://router.vuejs.org/zh/guide/essentials/navigation.html)
### 2. 用视图的方式添加路由（个人推荐，毕竟简单）
用`vue ui`命令打开CLI图形界面，点击插件，看右上角是不是有添加vue router的字样，没错，直接点击就可以安装完成了
如果没有，没关系，点击，然后点击右上角的安装依赖，点击运行依赖（关于运行依赖和开发依赖的区别请自行搜索嘿嘿偷个懒），在搜索框中
输入`vue-router`，搜索出来后点击第一个，然后点击安装，等待安装完成即可<br>

***
最后说明一下个人使用图形界面安装vue-router后项目出现的变化
* 直接看效果就是，运行后的页面中出现了about和home的字样，点击后可以跳转页面
* app.vue中添加了<router-view /> <router-link>的标签
* views页面中添加的about.vue的文件