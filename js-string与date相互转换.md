## js string与date相互转换
我碰到的问题是从后台传出的是date对象，而我又不想在后台进行操作，所以就用了js来把时间转换成常见的格式
1. 思路很简单，就是把date对象里的各个属性都取出来，然后拼接...
2. 下面是js代码：
```jsx
    fomattime(str) {
      var date = new Date(str);
      var year = date.getFullYear();
      var month = date.getMonth() + 1;
      var day = date.getDate();
      var hours = date.getHours();
      var minutes = date.getMinutes();
      if (hours < 10) {
        hours = "0" + hours;
      }
      if (minutes < 10) {
        console.log(minutes);
        minutes = "0" + minutes;
      }
      return year + "-" + month + "-" + day + " " + hours + ":" + minutes;
    }
```
参考自：_https://segmentfault.com/a/1190000007581722_