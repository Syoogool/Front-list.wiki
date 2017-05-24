# call和 apply
## 存在意义
> call和apply是为了动态改变this而出现的，当一个object没有某个方法，但是其他的有，我们可以借助call或apply用其它对象的方法来操作

## 语法
```javascript
obj.call(thisObj, arg1,a rg2, ...);
obj.apply(thisObj, [arg1,arg2,...]);
```
>thisObj 的取值有以下4种情况：

 1 不传，或者传null,undefined， 函数中的this指向window对象

 2 传递另一个函数的函数名，函数中的this指向这个函数的引用

 3 传递字符串、数值或布尔类型等基础类型，函数中的this指向其对应的包装对象，如 String、Number、Boolean
 4  传递一个对象，函数中的this指向这个对象


> 两者作用一致  都是thisObj 继承obj的方法和属性 唯一区别是apply接受是数组参数，call接受是连续参数

# bind

## 存在意义
> bind是ES5新增的一个方法，ES5引入bind的真正目的是为了弥补call/apply的不足，由于call/apply会对目标函数自动执行，从而导致它无法在事件绑定函数中使用, 而bind在实现改变函数this的同时又不会自动执行目标函数，因此可以完美的解决上述问题
> bind的区别是函数不是立即执行,并且返回一个函数（可以自己控制什么时候调用）
```javascript
var foo = {
    bar : 1,
    eventBind: function(){
        $('.someClass').on('click',function(event) {
            console.log(this.bar);      
        }.bind(this));   // 绑定this 到foo对象  注意  多次bind无效
    }
}
```


>备注 当地一个参数是null或undefined，等于把this绑定到全局对象

## Reference
- [如何理解和熟练运用js中的call及apply](https://www.zhihu.com/question/20289071)
- [JS中的call、apply、bind方法](http://www.tuicool.com/articles/EVF3Eb)
- [JS核心系列：浅谈 call apply 与 bind](http://web.jobbole.com/85224/)