链接：_https://www.cnblogs.com/tengrl/p/10642046.html_
```jsx
1、启动： 
C:\server\nginx-1.0.2>start nginx 

或 

C:\server\nginx-1.0.2>nginx.exe

注：建议使用第一种，第二种会使你的cmd窗口一直处于执行中，不能进行其他命令操作。 
ps:_启动后浏览器打开localhost_出现欢迎界面
2、停止： 
C:\server\nginx-1.0.2>nginx.exe -s stop 

或 

C:\server\nginx-1.0.2>nginx.exe -s quit 

注：stop是快速停止nginx，可能并不保存相关信息；quit是完整有序的停止nginx，并保存相关信息。 
3、重新载入Nginx： 
C:\server\nginx-1.0.2>nginx.exe -s reload 
当配置信息修改，需要重新载入这些配置时使用此命令。 
4、重新打开日志文件： 
C:\server\nginx-1.0.2>nginx.exe -s reopen 
5、查看Nginx版本： 
C:\server\nginx-1.0.2>nginx -v 
nginx: nginx version: nginx/1.0.2 
或 
C:\server\nginx-1.0.2>nginx -V 

6、测试或载入指定配置文件： 
测试配置文件 
C:\server\nginx-1.0.2>nginx.exe -t -c conf/default.conf 
nginx: the configuration file C:\server\nginx-1.0.2/conf/default.conf syntax isok 
nginx: configuration file C:\server\nginx-1.0.2/conf/default.conf test is successful 
载入指定配置文件 
C:\server\nginx-1.0.2>start nginx.exe -c conf/default.conf
```