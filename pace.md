呵呵，这个是我喜欢用的一个小众的插件，主要是一个进度条的效果，用户体验很好。

### 最好查看官网酌情下载最新版-->>[pace.js官网](http://github.hubspot.com/pace/docs/welcome/)
如果你上面官网看的不是很懂，建议看一下[别人家的博客](https://www.cnblogs.com/zx-admin/p/6418942.html),[别人的博客2](https://www.jiawin.com/pace-js-automatic-page-load-progress-bar/comment-page-1#comments)

#### 引入
```
<head>
  <script src="/pace/pace.js"></script>
  <link href="/pace/themes/pace-theme-barber-shop.css" rel="stylesheet" />
</head>
``` 
#### 使用
```
<head>
  <link rel="stylesheet" href="../themes/pace-theme-barber-shop.css" />

  <script>
    paceOptions = {
      elements: true
    };
  </script>
  <script src="../pace.js"></script>
  <script>
    function load(time){
      var x = new XMLHttpRequest()
      x.open('GET', "http://localhost:5646/walter/" + time, true);
      x.send();
    };

    load(20);
    load(100);
    load(500);
    load(2000);
    load(3000);

    setTimeout(function(){
      Pace.ignore(function(){
        load(3100);
      });
    }, 4000);

    Pace.on('hide', function(){
      console.log('done');
    });

  </script>
</head>
<body></body>
```