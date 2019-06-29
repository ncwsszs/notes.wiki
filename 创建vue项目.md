##  创建vue项目
_本篇只讲述如何用脚手架创建项目（巨简单）_
***
### 1. 首先安装node.js
具体内容参考[这篇博客](https://www.jianshu.com/p/03a76b2e7e00)<br/>
[淘宝镜像说明](https://npm.taobao.org/)
### 2. 安装Vue CLI
可以参考[官网教程](https://cli.vuejs.org/zh/guide/installation.html)<br/>
一个命令就可以
`npm install -g @vue/cli`
等待安装完成后执行`vue --version`
检查是否安装成功
### 3. 创建一个新项目   _（下面两种方法任意一个就可以）_
* 用命令行创建
执行命令`vue create hello-world`后直接回车
新版的CLI已经把webpack的配置简化了
* 用图形化界面创建（个人推荐。不过速度相比较慢了点）
执行命令`vue ui`
等待命令执行完毕
在浏览器中打开http://localhost:8000
点击创建，选择目录后创建即可
### 4. 运行新vue项目   _（下面两种方法任意一个就可以）_
* 用命令行运行
进入项目根目录（\你的目录\hello-world>）
执行命令`npm run serve`
等待运行完毕，在浏览器中打开http://localhost:8080/   就可以看到界面了
* 用图形界面
选择项目点击项目目录
进入项目仪表盘
选择任务点击server点击运行
等待运行结束，点击启动app或输入http://localhost:8080/   就可以看到界面了