#### 推荐阅读：
* [react菜鸟教程](http://www.runoob.com/react/react-tutorial.html)
* [react其他人的教程](https://blog.csdn.net/u012605629/article/details/78463386),我觉得看了更有思路一点
* [假的官网](http://www.css88.com/react/),呵呵，凑合看

React 起源于 Facebook 的内部项目，用来架设 Instagram 的网站，并于 2013 年 5 月开源。
如果你用 <script> 标签来加载 React，这些顶级 API 都在 React 这个全局变量上。如果你在 npm 下使用 ES6 ，你可以这样写 import React from 'react' 。如果你在 npm 下使用 ES5，你可以这样写 var React = require('react')。

#### 引入包react.min.js 、react-dom.min.js 和 babel.min.js：

```
<script crossorigin src="https://unpkg.com/react@16/umd/react.production.min.js"></script>
<script crossorigin src="https://unpkg.com/react-dom@16/umd/react-dom.production.min.js"></script>
```
```
<div id="example"></div>
<script type="text/babel">
  ReactDOM.render(
    <h1>Hello, world!</h1>,
    document.getElementById('example')
  );
</script>
```
####  npm安装
```
npm install -g create-react-app
create-react-app my-app

cd my-app
npm start

npm init
npm install --save react react-dom
```

```
import React from 'react';
import ReactDOM from 'react-dom';

ReactDOM.render(
  <h1>Hello, world!</h1>,
  document.getElementById('root')
);
```