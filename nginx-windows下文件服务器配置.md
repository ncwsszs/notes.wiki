参考_https://blog.51cto.com/13172370/2131227?utm_source=oschina-app_

_https://www.runoob.com/w3cnote/nginx-install-and-config.html_

在配置文件中添加
```jsx
	server{
		listen 7008;
		server_name localhost;
		charset utf-8,gbk;
		root D:/test;
		location / {
			autoindex on;
			autoindex_exact_size on;
			autoindex_localtime on;
		}
	}
```

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
记录：

关于在url前面增加前缀的方法（坑）

参考：_https://www.runoob.com/w3cnote/nginx-install-and-config.html_

nginx中location匹配顺序：_https://www.cnblogs.com/wdliu/p/8178527.html_

Nginx之Location配置详解(Location匹配顺序)：_https://blog.csdn.net/RobertoHuang/article/details/70249007_

群友 你若不离不弃 的帮助

最终配置代码：（两种方案）

```jsx
	server{
		listen 7008;
		server_name localhost;
		charset utf-8,gbk;
		#第一种直接匹配test路径
		location ~ test {
			root D:/;
			autoindex on;
			autoindex_exact_size on;
			autoindex_localtime on;
		}
                #使用proxy_pass代理转发
		location /image {
			proxy_pass http://127.0.0.1:7008/test;
		}
	}
```
最终访问路径：http://localhost:7008/image/

http://localhost:7008/test/

我的物理路径：D:\test\avatar