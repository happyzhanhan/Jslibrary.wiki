```
this.dataA = dataB;
this.dataC.push();
```
```
// 获取需要渲染到页面中的数据  查询
setSlist(arr) {
    this.slist = JSON.parse(JSON.stringify(arr));
}
```
```
/*
  修改
  this.list 数据数组
  name 刚才修改的位置
  data 需要保存的数据
*/
> Vue.set(this.list, name, data);
> this.$set(this.list, name, data);
```
```
/*
i  删除的索引
*/
 this.addresslist.splice(i,1);
```
