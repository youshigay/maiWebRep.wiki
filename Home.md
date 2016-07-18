Welcome to the maiWebRep wiki!
已经在git上拉过很多代码，但是自己之前从来自己停留在学习的阶段，没有记下些东西，从今天开始，慢慢养成好习惯吧；

## 对闭包的理解

之前对闭包似懂非懂，结果晚上再次看了下闭包，似乎对闭包了解了些，索性记下来，用来以后多多复习巩固；

1. 首先必须对js中的作用域有足够的了解；js作用域包括全局作用域和局部作用域，一个很简单的例子：
`var name  = "michaels";
function sayName(){
	var name = "jackie";
	console.log(name);
}
sayName();
console.log(name);`

将会输出的是
`jackie
 michaels`

var 声明一个变量，michaels所在的作用域为全局变量window(浏览器)或是global(nodejs);而jackie被声明在函数作用域中；

js的函数作用域可以理解为如下：

`function consoleNumI(){
	for(var i=0;i<5;i++){
		// 操作
	}
	console.log(i);
}

consoleNumI();`

输出为5，可以看出和快作用域的差别

2. 在了解js作用域之后，我们可以讲讲this
 this总是指向调用该函数的对象
`var object = {name : "michaels"};

object.sayName = function(){
	console.log(this.name);
	console.log(this);
}

object.sayName();`
输出为：`michaels
        Object {name: "michaels"}name: "michaels"sayName: (){}`

而如果是：
`var object = {name : "michaels"};

object.sayName = function(){
	var foo = function(){
		console.log(this.name);
		console.log(this);
	}

	foo();
	
	console.log(this.name);
	console.log(this);
}

object.sayName();`
这样的话，foo的this指向的便是global对象，因为foo函数虽然定义在函数内部，但是，foo函数不需要sayName来调用也不属于object，
所以this.name为undefined，this值的是global或是window对象。

3. 终于到闭包了，在了解了作用域后，我们发现，全局作用域无法调用局部作用域的变量，但是如果我们确实需要外部来调用局部变量怎么办？
可以通过闭包，而闭包的简单可以简单理解为，在函数内容定义一个方法并返回。而返回的方法中包含了对局部变量的引用。
`function foo1(){
	var n=1;
	nadd = function(){
		n = n+1;
	}
	function foo2(){
		console.log(n);
	}
	return foo2;
}

var result = foo1();

result();

nadd();

result();`

输出为 1 
       2
这就是闭包foo2()函数，它运行了两次得到1和2，说明局部变量n在result()执行之后并没有被回收；
在result是个全局变量，也就意味着foo2为全局变量，而foo2作为foo1的子函数，所以foo1会一直在内存中，
所以变量n也就不能被回收，因为nadd为全局方法(没有var声明，都为全局变量)，所以可以对n进行操作；

这样也就带来了闭包的一个弊端，函数中的变量由于都被保存在内存中，所以导致内存占用很大，所以要在退出函数
之前，把所有的函数变量全部删除；

对于闭包进行很简单的描述，就像阮大神说的，能够理解下面两端代码就说明差不多理解了，我就直接贴代码了
代码1：
`var name = "The Window";
　　var object = {
　　　　name : "My Object",
　　　　getNameFunc : function(){
　　　　　　return function(){
　　　　　　　　return this.name;
　　　　　　};
　　　　}
　　};
　　alert(object.getNameFunc()());`


代码2：
`var name = "The Window";
　　var object = {
　　　　name : "My Object",
　　　　getNameFunc : function(){
　　　　　　var that = this;
　　　　　　return function(){
　　　　　　　　return that.name;
　　　　　　};
　　　　}
　　};
　　alert(object.getNameFunc()());`

附上阮大神地址：http://www.ruanyifeng.com/blog/2009/08/learning_javascript_closures.html