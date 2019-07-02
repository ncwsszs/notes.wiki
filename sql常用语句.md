## sql常用语句
***
* ### sql中查询同一列所有值出现的次数
SQL语句：`SELECT country as 国家,COUNT(*) as 次数 FROM table3 GROUP BY country`<br/>
_参考自https://blog.csdn.net/love_java_cc/article/details/52234889_
* ### SQL语句查询重复字段并按数量排序
SQL语句：`SELECT APP_NUMBER, COUNT(*) as s FROM "APP_VISITS" GROUP BY APP_NUMBER ORDER BY s DESC`<br/>
_参考自https://blog.csdn.net/lican19911221/article/details/23339563_