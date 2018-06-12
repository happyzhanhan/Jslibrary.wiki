### 这个可是市场占有量很大的一个库了。
```
<script type="text/javascript" src="jquery.js"></script>
 <script type="text/javascript">
 $(document).ready(function(){
   $("p").click(function(){
   $(this).hide();
   });
 });
</script>
```
### 具体方法就不赘述了，建议参看：
* [jquery方法查询手册](http://jquery.cuishifeng.cn/)这个我经常用；
* [jquery官网下载](https://jquery.com/)建议还是下载官网的版本；
* [jquery初学者教程-菜鸟教程](https://www.runoob.com/jquery/jquery-tutorial.html)入门学习；
* [jquery初学者教程-W3school](http://www.w3school.com.cn/jquery/)入门学习；
* [jquery特效下载网站](http://www.jq22.com/)我经常下载的一个网站；

### 基本的ajax格式：
```
$.ajax({  
    url:"http://abcd/a/",    //请求的url地址  
    dataType:"json",   //返回格式为json  
    async:true,//请求是否异步，默认为异步，这也是ajax重要特性  
    data:{"id":"value"},    //参数值  
    type:"GET",   //请求方式 get 或者post  
    beforeSend:function(){  
        //请求前的处理  
    },  
    success:function(req){  
        //请求成功时处理  
    },  
    complete:function(){  
        //请求完成的处理  
    },  
    error:function(){  
        //请求出错处理  
    }  
}); 
```
#### 我常用的格式
```
<script type="text/javascript" src="jquery-1.12.3.min.js"></script>
<script type="text/javascript" src="jquery.md5.js"></script>
<script type="text/javascript" src="safety.data.js"></script>
<script type="text/javascript">
$(function(){

  configUrl = "http://abcd/a/";
	
  var $phone="15157181986",$loginPassword="123456";
  var $data = {"phone":$phone,"loginPassword":$loginPassword};
  //请求之前，数据拼装好，如果为空 则 $data={};
 
  $data = safetyData($data);

  $.ajax({  
		type : "get",  
		async:false,  
		url : configUrl+"/login.html",  
		dataType : "jsonp", 
		jsonp: "callback",
		data:$data,
		success:function(data){  
			console.log(data); 
			if(data != undefined && data.code != undefined && data.code == 200){
				alert("登录成功");
			}
		},  
		error:function(){  
			alert('fail');  
		}  
	});  
	

}); 
</script> 
```