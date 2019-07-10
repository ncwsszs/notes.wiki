## nginx 禁止ip直接访问
在配置文件中新添加一个server（不要在原来的server里加！）
```jsx
server 
{ 
    listen 80 default_server; 
    server_name _; 
    return 500; 
} 
或者 
server { 
    listen 80 default_server; 
    server_name _; 
    rewrite ^(.*) http://你的域名或本机地址; 
} 
```