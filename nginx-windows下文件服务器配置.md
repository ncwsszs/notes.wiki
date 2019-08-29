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