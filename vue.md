本人喜欢引入js的方法来用vue.js。当然你也可以先下node，然后npm下载依赖等方法。
建议阅读：
* [vue官网](https://cn.vuejs.org/),注意vue2.0和vue1.0差距很大的哦；
* [vue菜鸟教程](http://www.runoob.com/vue2/vue-tutorial.html)，学习很容易的；
* [vue-router](https://router.vuejs.org/zh/installation.html)，配套的vue全家桶之一，路由配置；
* [vue-resource](https://github.com/pagekit/vue-resource),有了他可以使用ajax进行数据交互；
* [vuex](http://vuex.vuejs.org),Vuex 已经集成到 Vue 的官方调试工具vue Devtools，可以轻松的查看项目中的Vuex状态变化情况。
* 再加上构建工具vue-cli，就是一个完整的vue项目的核心构成。

### 开始
```
<script src="https://cdn.jsdelivr.net/npm/vue@2.5.16/dist/vue.js"></script>
```

```
# 最新稳定版
$ npm install vue
```

#### 我的vue格式：
```

    <script src="__HOME_STATIC_RESOUCE__/vender/js/vue.js"></script>
    <script src="__HOME_STATIC_RESOUCE__/vender/js/vue-resource.js"></script>

<div id="example" v-bind:class="[isshow? activeClass : '', errorClass]">
  <p> {{ common}}</p>
  <p> {{ allNum}}</p>
</div>

<script>
 new Vue({
        el: '#app',
        data: {  
            isshow:true,
            common:'', 
        },
        beforeCreate:function beforeCreate(){
           // $.hideLoading();
        },
        computed:{
            allNum:function(){                
                return 40+50;
            },
        },
        mounted: function mounted() {           
            //Vue.set(this.shelfIdval,shelfIdval);
        },
        methods:{          
            //缓存本地
            localStorage:function localStorage(e, name){
                if (typeof(Storage) !== "undefined") {
                    window.localStorage.setItem(name, JSON.stringify(e));
                } else {
                    $.toptip(' 抱歉！您的浏览器不支持 Web Storage ...', 'warning');
                }
            },        

            //ajax接口：分类列表显示
            get:function get(){
                var _this = this;
                this.$http.post(url, {id:1263,name:0}, { emulateJSON: true })
                .then(function (response) {
                    // 响应成功回调
                    _this.common= response.body.data.rows;
                    console.log(_this.common);

                }, function (response) {
                    // 响应错误回调
                    console.log(response);
                });
            },

        },
    })
</script>
```