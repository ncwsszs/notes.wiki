参考：
_https://blog.csdn.net/qq_27449993/article/details/81182889_

_https://www.cnblogs.com/jiayunzhe/p/8006381.html_

```jsx
<input type="file" id = 'ImageInput' class="ImageInput" accept="image/*" name="imagefiles">

<img  src=""/>
```
1.获取File对象
```jsx
var fileinput = Document.getElementById('id');
var File = fileinput.files[0];  //获取第一个File对象
//当上传文件为多个时，通过循坏获取多个File对象
var fileList = fileinput.files;
        for( var i = 0 ; i < fileList.length ; i++ ){
            console.log(fileList[i]);
        }
```
获取预览
```jsx
reader.readAsDataURL(File);
let image;
reader.onload = function(evt){
//document.getElementById('ImageInput').src = evt.target.result;
image = evt.target.result;
//这里的image就是可预览图片数据
}
```