之前在写一个官网的时候用的插件，让页面滚动到哪里哪里出现动画效果，还是蛮好玩的。
[不像是官网](http://mynameismatthieu.com/WOW/),这个效果看一下，[git上下载](https://github.com/matthieua/WOW)，然后阅读一下[别人的博客](http://www.dowebok.com/131.html)和[别人的博客2](https://www.cnblogs.com/axstone/p/7428785.html)就知道怎么用的了，行间参数可以小参照[这个文档](https://codepen.io/TimLamber/pen/dLxbF)

#### 简单说一下怎么用吧
* 1.依赖animate.css，
```
<link rel="stylesheet" href="css/animate.min.css">
<script type="text/javascript" src="js/wow.min.js"></script>
```
* 2.行间使用class,
```
<div class="wow slideInLeft"></div>
<div class="wow slideInRight"></div>
```
* 3.js初始化
```
new WOW().init();
```

```
var wow = new WOW({
    boxClass: 'wow',
    animateClass: 'animated',
    offset: 0,
    mobile: true,
    live: true
});
wow.init();
```