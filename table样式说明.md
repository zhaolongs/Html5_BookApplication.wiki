welcome scan table style page

### 1、table 样式 
#### 设置table可以上下滑动
```
<div class="book_class_table_div">
    <table id="book_class_table" class="book_class_table" cellspacing="0" cellpadding="6">
    </table>
</div>

```
将table 放在div容器中，然后分别设置 div 与 table样式 
```
/*div 样式*/
.book_class_table_div{
    width: auto;
    height: 11.1rem;
    margin-top:0.1rem;
    margin-bottom: 0.1rem;
    overflow: scroll;
    overflow-x: hidden; }
/*table 样式*/
$table.css({
    "height":"11.1rem",
    "width":"6.4rem",
    "margin-left":"0.5rem",
    "margin-right":"0.5rem",
    "font-size":"0.14rem",
    "border:":"solid 1px #47802f",
    "table-layout":"fixed" });


```
#### 添加表格边框样式 
```
"border:":"solid 1px #47802f",
```

### 2、td th 样式 
#### 设置单元格边框

```
var $td1 = $('<th class="bname">'+child.bcname+'</th>');

$(".bname").css({
    "height":"0.2rem",
    "width":"2rem",
    "font-size":"0.24rem",
    "border":"solid 0.5px #47802f",
    "white-space":"nowrap",
    "text-overflow":"ellipsis",
    "overflow":"hidden" 
});
```
找到 class 为"bname"的所有的th标签，然后设置 border属性样式就可以了
### 3、td th 中内容过多处理隐藏显示
```
"white-space":"nowrap",
"text-overflow":"ellipsis",
"overflow":"hidden"
```
当单元格中的内容太多时，超出预设置的宽度与高度 
可设置 text-overflow 属性
 —— clip ：默认值 。不显示省略标记(...)，而是简单的裁切
 —— ellipsis： 当对象内文本溢出时显示省略标记(...)
 *注意： 在table中使用的时间 一定要给table定义table-layout:fixed;只有定义了表格的布局算法为fixed，下面td的定义才能起作用。
 
### 4、jquery动态创建添加表格单元格
```
/*找到已创建好的 table */
var $table = $('#book_class_table');
 /*循环添加*/
for(var i=0;i<arr.length;i++){
    /*取出数据*/
    var child = arr[i];
    /*创建 td 或者 th 标签，并设置相关的属性与值 */
    var $td1 = $('<th class="bname">'+child.bcname+'</th>');
    var $td2 = $('<td class="bdesc">'+child.bcdesc+'</td>');

    /*创建 tr标签 */
    var $tr = $('<tr></tr>');
    /*将 td 标签添加到tr标签中*/
    $tr.append($td1);
    $tr.append($td2);
    $tr.append($td3);
    /* 将tr标签添加到table中*/
    $table.append($tr);
}


```
 
### 5、设置table中单元格点击事件
 ```
 var $tdDeatl = $(
            '<td class="balert">' +
            '<input' +
            ' class="balert_button" ' +
            'type="button" value="详情" ' +
            'onclick="+bookListTableItemClick(this)" ' +
            'idd="' + obj.uuid +
            '">' +
            '</td>');
        $tr.append($tdDeatl)
        
        
function bookListTableItemClick(detalTag) {
    var idd = detalTag.getAttribute("idd");
    alert(idd);
}

 ```
* 在上述代码中，通过jquery语法创建td标签，并将td标签添加到tr标签中，最后添加到table标签中去
  在td标签 中添加了button类型的input标签，为其添加onclick点击事件 bookListTableItemClick(this)
* 参数为 input 本身，在input标签中设置了自定义属性 idd；
* 在点击事件中，通过getAttribute()方法来获取自定义属性idd对应的值 


### 6、 清除表格中除第一行以外的所有的单元格
#### 移除单元格
```
$("#book_list_table  tr:not(:first)").remove();

```
#### 移除单元格中的内容 
```
$("#book_list_table  tr:not(:first)").html("")
或者
$("#book_list_table  tr:not(:first)").empty("")

```
 

