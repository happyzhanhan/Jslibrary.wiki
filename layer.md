这也是我很喜欢的一个库，贤心团队制作的->>[layui官网](http://www.layui.com/),我更喜欢用[layer](http://layer.layui.com/).
#### 三大独立组件->[查看](http://www.layui.com/alone.html)
* 1.layer通用弹出层->>[layer](http://layer.layui.com/?alone)
* 2.layDate时间和日期插件->>[laydate](http://www.layui.com/laydate/?alone)
* 3.layim网页及时通讯（收费）->>[layim](http://layim.layui.com/?alone)
* 4.其他实用功能->>[layui](http://www.layui.com/demo/)

#### 使用方法:
* 1.弹框
```
  <script src="jQuery的路径"></script> <!-- 你必须先引入jQuery1.8或以上版本 -->
  <script src="layer.js的路径"></script>
  
  <script>
  
  //弹出一个提示层
  $('#test1').on('click', function(){
    layer.msg('hello');
  });

  </script>
```
[Layer For Mobile](http://layer.layui.com/mobile/)手机上的弹框更优美，但是和layer不能混用，只能引入一个，要不然会有BUG.

* 2.时间日期插件
```
<input type="text" id="test1">
<script src="/laydate/laydate.js"></script> <!-- 改成你的路径 -->
<script>
//执行一个laydate实例
laydate.render({
  elem: '#test1' //指定元素
});
</script>
```
#### 其他功能：（[详细阅读](http://www.layui.com/demo/)）
|布局：|||
|:-------:|:------:|:--------:|
|栅格|后台布局||
|**元素：**|||
|按钮|表单|导航/面包屑|
|选项卡|进度条|面板|
|徽章|时间线|静态表格|
|动画|辅助元素||
|**组件：**|||
|数据表格|分页|文件上传|
|评分|轮播|模板引擎|
|流加载|工具集|代码修饰器|

