## sql常用语句
***
* ### sql中查询同一列所有值出现的次数
SQL语句：`SELECT country as 国家,COUNT(*) as 次数 FROM table3 GROUP BY country`<br/>
_参考自https://blog.csdn.net/love_java_cc/article/details/52234889_
* ### SQL语句查询重复字段并按数量排序
SQL语句：`SELECT APP_NUMBER, COUNT(*) as s FROM "APP_VISITS" GROUP BY APP_NUMBER ORDER BY s DESC`<br/>
_参考自https://blog.csdn.net/lican19911221/article/details/23339563_
* ### SQL语句查询5到10条数据
```jsx
查询前十条数据：
Select * from serv_history_517 where rownum<11；

查询后十条数据：
select * from (select rownum no ,serv_id from serv_history_517 ) where no>10

查询第五条到第十条的数据（有六条数据）：
select * from (select rownum no ,serv_id from serv_history_517 ) where no>4 and no <11;
```
参考自：_https://blog.csdn.net/qq_26410141/article/details/73741875_