参考：_https://www.cnblogs.com/wt645631686/p/8252915.html_

```jsx
location /image {
	proxy_pass http://127.0.0.1:7008/test;
	allow 192.168.1.100;#允许访问的IP
	deny all;#禁止所有
}
```