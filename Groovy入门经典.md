### Groovy特点
* 所有事物都是对象
* 弱类型语言
* 同一代码行多个语句使用;分号隔开

### 数值和表达式
* 算数运算与java不同之处
	* 6/3 结果是2.0浮点数
	* 13.0/5、13/5.0、13/5
	* 结果都是2.6，获得整数部分 13.intdiv(5)
	* 浮点数参与的求模运算%是非法的
	* 使用def声明变量
	* 自增x++,也能使用方法x.next()
	* compareTo运算符<=>

* 字符串和正则表达式
	def greeting='Hello world'
	* '',"",""" """单引号，双引号，三引号
		通常使用单引号表示字符串
		双引号和三引号中${...}会被执行{}可省略
		三引号用来表示多行文本
		"""A
		b
		c
		d"""
	* 字符串索引
		greeting[4]		o
		greeting[-1]	d
		greeting[1..2]	el
		greeting[1..<3]	el
		greeting[4..2]	oll
		greeting[4,1,6]	oew
	* 基本操作
		'Hello'+'world'	Helloworld
		'Hello'*3		HelloHelloHello
		greeting-'o world'	Hell
		greeting.size()		11
		greeting.length()	11
		greeting.count('o')		2
		greeting.contains('ell')	true		
	* 字符串方法
		greeting.tokenize()		['Hello','world']
		greeting.tokenize('l')	['he','o wor','d']
	* 定义正则表达式
		def regex=~'regex'
		'cheesecake'=~'cheese'
		!('cheesecake'=~'formage')
		'cheesecake'=~regex
		结果均为true
		'cheesecake'==~'cheese'
		//精确匹配，结果为false
		^脱字符，某行的开始
		$某行的结尾
		+出现一次或多次
		*出现零次或多次
		{}用于指定次数
		.通配符
		[]字符集
		()组合
		|选择符
		
### list、map、range
* list
		def numbers=[11,12,13,14]
		numbers[0]		11
		numbers[3]		14
		numbers[-1]		14
		numbers[-2]		13
		[11,12,13,14][2]	13
		numbers[1]=22	重新赋值
		numbers<<15		追加新元素
		numbers+[15,16]	连接list
		numbers-[13]	删除元素
* map
		def names=['Ken':'Barclay','John':'Savage']
		names['Ken']		'Barclay'
		names.Ken			'Barclay'
* range
		1900..1999
		2000..<2100
		'A'..'D'
		10..1
		'Z'..'X'

### 输入输出
	print xxx 	print(xxx)
	println xxx		println(xxx)
	
	printf(String format,List values)
	printf('[%s]\n',["Hello there"])		[Hello there]
	printf('[%s20s]\n'["Hello there"])		[          Hello there]
	printf('[%s-20s]\n'["Hello there"])		[Hello there          ]
	
	System.in.readLine()	输入单个文本行
	//TODO
	Console类
	System.console().readLine('input ')
	
### 方法
	* 无参数括号不能省略	
		def methodName(){...}
	* 方法参数
		def methodName(p1,p2,p3){...}
		//实参world实例化了形参str
		//${}可省略为$
		def hello(str){
			println "hello ${str}"
		}
		hello("world")
	* 默认参数
		def hello(str,p1=0,p2=1){
			println "hello ${str} ${p1} ${p2}"
		}
		hello("world",'3')		
		默认参数位置必须是在形参列表最后
	* 方法返回值
		return expression
		return可省略
		如果省略return关键字，方法最后一条语句的值为返回值
	* 参数传递
		def change(str){
			println "${str='5678'} "
		}
		def num='1234'
		change(num)
		println num		
	* 作用域
		run方法将Groovy脚本编译成Java类，使用关键字def且在方法之外声明的变量
		对run方法来说是有效的局部变量；但是，所有别的Groovy方法却不能引用它
	* 集合作为参数和返回值
		def sort(list,ascending=true){
			list.sort()
			if(ascending==false)
				list=list.reverse()
			list
		}

		def numbers=[10,5,3,6]
		println "${sort(numbers,false)}"		
### 流程控制		
	* for(num in 1..10){
		 println "${num}"
		}
		def nums=[10,11,12,13,14]
		for(num in nums){
			println "${num}"
		}	
	* switch还可匹配字符串、list、range
		switch(number){
			case 1..5:
				println '1-5'
				break
			case 6..10:
				println '6-10'
				break
		}
		
### 闭包
* 无参
	def hello={println 'hello world'}
	hello.call()	
* 有参
	def hello={param->println "hello ${param}"}
	hello.call("world")
	hello.call("there")
	hello("everyone")
* 隐参数it
	def hello={println "hello ${it}"}
	hello.call("world")
	hello.call("there")
	hello "everyone"	
* 闭包访问属性值
	def greeting='world'
	def say={println "${it} ${greeting}"}
	say.call("hello")
	say("great")	
	//只有在定义时可以访问属性	
	def demo(say){
		def greeting='aaaa'
		say.call 'nimei'
	}
	demo say
	//输出 nimei world
* 方法传递闭包
		demo say
		demo(say)
		demo() {param->println 'say'}
		demo {param->println 'say'}
* 闭包与遍历
	def printItem={println "${it}"}
	* upto
		def start=1
		1.upto(5){start*=it}
		println "${start}"	
	* each
		'abc'.each {
			if(it>'a'&&it<'c')println "${it}"
		}
		
		[1,2,3,4].each printItem

		['A':1,'B':2,'C':3].each {println "${it.key} : ${it.value}"}		
		
	* find
		def num=[1,2,3,4,5].find{it>3}
		printItem num
		>4
		def num=['A':1,'B':2,'C':3].find {key,value->key=='C'&&value>1}
		printItem num
		>C=3
	* findAll
		def num=['A':1,'B':2,'C':3].findAll {key,value->key>'A'&&value>1}
		printItem num		
		>['B':2,'C':3]
	* any,every
		any方法遍历检查集合的每个元素，至少有一个元素断言合法则返回true
		every方法遍历检查集合的每个元素，所有元素断言合法则返回true
		
		def num1=[1,2,3].any {it>1}
		printItem num1
		def num2=[1,2,3].every {it>1}
		printItem num2		
		>true
		>false
	* collect,inject
		collect遍历集合，使用闭包中的变换方法，将集合中的每个元素转换为新值
		
		def num1=[1,2,3].collect {it+1}
		printItem num1
		>[2,3,4]
		
		inject遍历集合，首先将传递的值和集合项目传给闭包，此时传递的值将作为处理结果
		然后再和下一个集合项目一起传给闭包
		
		def num1=[2,3,4,5].inject(1){previous,num->previous*num}
		printItem num1		
		>120
	*  闭包其他特性
		* 可作为方法参数
		* 可作为其他闭包的参数
			def doSth={print,item->
				if(item>1)
					print item
			}

			doSth.call printItem,3
		* 作为返回值
			def myPlus(a){
				{b->a+b}
			}
			def plusAction=myPlus 3
			printItem(plusAction(4))			
		* 闭包嵌套
			def selectionSort={list->

				def swap={sList,p,q->
					def temp =sList[p]
					sList[p]=sList[q]
					sList[q]=temp
				}
				def minimumPosition={pList,from->
					def mPos=from
					def nextFrom=1+from
					for(j in nextFrom..<pList.size()){
						if(pList[j]<pList[mPos])
							mPos=j
					}
					return mPos
				}
				
				def size=list.size()-1
				for(k in 0..<size){
					def minPos=minimumPosition(list,k)
					swap(list,minPos,k)
				}
				return list
			}

			def table=[13,14,12,11,14]
			printItem selectionSort(table)			
		
### 文件//TODO
	* 命令行参数
		println "${args}"
		>groovy example.groovy aaa bbb ccc
		>[aaa,bbb,ccc]
	* 

### 类
	def print={ println  "${it}"}
	//默认构造器
	//def p0=new People(name:'a',age:18)
	class People{
		def People(name,age){
			this.name=name
			this.age=age
		}
		def name
		def age
		String toString(){
			"name:${name} age:${age}"
		}
	}
	def p1=new People('a',20)
	def p2=new People('b',19)
	def p3=new People('c',12)
	def ps=[p1,p2,p3]
	ps.each {
		print it
	}

### 继承
* 继承
		class Student extends People
* 抽象类
		abstract class Account
* 接口类
		interface AccountIF

### 单元测试
* class MyTest extends GroovyTestCase
* GroovyTestSuite

...//TODO






























