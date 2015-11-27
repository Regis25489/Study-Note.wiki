### Web结构化文档
* 标签和元素
		标签：由左右尖括号和它们中间的字母及数字组成
		元素：由起始标签和结束标签及两个标签之间的所有文本组成
* 基本文本格式化
		* 空白折叠
		* hn标题
			* align class id style title dir lang xml:lang(指定语言种类)
			* align特性(弃用 由css text-align实现)
				值|含义
				---|---
				left|靠左，默认值是left
				center|居中
				right|靠右
		* <p>段落 
			* 下一个短多之前插入一个新行，并添加一小段额外的垂直空格
			* 能够附带通用特性和弃用的align特性
				align class id style title dir lang xml:lang
		* <br />换行符
			* br和正斜杠之间存在一个空格,块级元素中使用
			* clear class id style title
		* <pre>预先格式化文本
			* 使用等宽字体显示
			* 保留源文档中的格式(保留空格换行。制表符8空格，不同浏览器表现方式不同)
			* 常用于显示计算机源代码
				<pre>
					function testFunction(strText){
						alert (strText)
					}
				</pre>
		* html结构
			<html>
				<head></head>
				<body>
					<h1></h1>
						<p></p>
						...
					<h1></h1>
					...
				</body>
			</html>
* 表示元素
		* <b>加粗
		* <i>斜体
		* <u>下划线(弃用)
		* <s>和<strike>删除线(弃用)
		* <tt>等宽字体
		* <sup>上标
		* <sub>下标
		* <big>可嵌套使用，包含的内容比外围内容大一个字体尺寸
		* <small>可嵌套使用，包含的内容比外围内容小一个字体尺寸
		* <hr />水平线
* 短语元素
		* <em>强调，斜体显示
		* <strong>强调强于<em>，粗体显示
		* <address>地址
		* <abbr>缩写词
			I have a friend called <abbr title="Beverly">Bev</abbr>
		* <acronym>首字母缩略词
			<acronym title="Extensible Hypertext Markup Language">XHTML</acronym>
		* <dfn>引入特殊术语 ， 斜体显示
		* <blockquote>长引用，缩进显示
			cite特性
				表明引用来源URL
				<blockquote cite="http://www.baidu.com">百度</blockquote>
		* <q>短引用
			文本包含在双引号中
		* <cite>用于引证，指示来源，斜体显示
		* <code>编程代码，等宽字体显示
			< &lt;
			> &gt;
			通常与<pre>一起使用，以便保留代码格式
		* <kbd>键盘输入文本，斜体显示
			<kbd>alt</kbd> and <kbd>delete</kbd> keys together
		* <var>编程变量
			<code>document.write("<var>user-name</var>")</code>
		* <samp>程序输出，等宽字体显示
* 列表
		* <ul>无序列表，每一项都必须包含在<li></li>之间
			<ul>
				<li>one</li>
				<li>two</li>
				<li>three</li>
			</ul>
		* <ol>有序列表，每一项都必须包含在<li></li>之间
			* type特性(弃用 被css list-style-type替代)
				排序方式由默认的阿拉伯数字1改为A、a、I、i
			* start特性(弃用)
				控制列表中项目的起始数值
				必须是列表中该项的数值表示 4表示D
			<ol type="A" start="4">
				<li>A</li>
				<li>B</li>
				<li>C</li>
			</ol>
		* <dl>定义列表
			<dl>元素中包含交替出现的<dt>和<dd>元素
			<dt>即将定义的术语
			<dd>前面<dt>元素内容的定义
			<dl>
				<dt>One</dt>
				<dd>数字一</dd>
				<dt>Two</dt>
				<dd>数字二</dd>
			</dl>
		* 嵌套列表
			<ol type="I">
				<li>A</li>
				<li>B</li>
				<li>C</li>
				<li>D
					<ol type="i">
						<li>1</li>
						<li>2</li>
						<li>3</li>
					</ol>
				</li>
				<li>E</li>
			</ol>
* 编辑文本
		* <ins>下划线显示
		* <del>删除线显示
		可使用title特性表明谁添加了<ins>或<del>元素，title特性中信息将作为工具提示提供给用户
		datetime特性添加日期和时间
* 用字符实体(转义字符)表示特殊字符		
		字符|数字实体|命名实体
		---|---|---
		"|&#034;|&quot;
		&|&#038;|&amp;
		<|&#060;|&lt;
		>|&#062;|&gt;
* <!-- comment -->注释		
* <font>可以用来控制更多的文本外观，如文本大小、字体和颜色。(弃用)		
* 块级别元素和内联元素
		块级别从新行开始显示，后面内容也从新行中显示
		内联元素不会从新行开始显示
		内联元素不能包含块级别元素，内联元素只能出现在块级别元素中。
		块级别元素能够包含其他块级别元素和内联元素
* 使用<div>和<span>元素对元素进行分组
		<span>仅用于分组内联元素
* xml声明(可选)		
		<?xml version="1.0 encoding="UTF-8"?>	
* 文档类型声明
		* Transitional XHTML 1.0 允许使用弃用的标记，但语法更严格
			<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN"
				"http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
		* Strict XHTML 1.0 表明发展趋势，没有弃用的标记，还遵从更严格的语法
			<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
				"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
		* Frameset XHTML 1.0 用于创建使用框架技术的网页
			<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Frameset//EN"
				"http://www.w3.org/TR/xhtml1/DTD/xhtml1-frameset.dtd">
* 核心元素和特性
		* <html>元素
			* 名称空间标识符(Transitional XHTML不严格要求)
				<html xmlns="http://www.w3.org/1999/xhtml">
			* id dir lang xml:lang
		* <head>元素
			* <title>文档标题
			* <base>
			* <object>用于包含图像、JavaScript对象、Flash动画、MP3文件、QuickTime电影及网页的其他类型文件
			* <link>链接到外部文件
			* <style>用于包含CSS规则
			* <script>用于包含脚本
			* <meta>用于包含与文档相关的信息
			* id dir lang xml:lang profile
		* <title>只能包含关于网页标题的文本，不能包含其他任何元素
			id dir lang xml:lang
		* <body>正文内容,支持特性组中所有特性
			* (弃用)background bgcolor alink link vlink text
			* 浏览器专用特性
				language，topmargin,bottommargin,leftmargin,rightmargin,scroll,bgproperties,marginheight,marginwith
* 特性组
		* 核心特性
			* id
				用于唯一标识网页内的任何元素
			* title 
				建议标题，加载元素时的工具提示
			* class 
				指定某个元素属于哪一类元素
				class="className1 className2 className3"
			* style(弃用)
				指定CSS规则
				<p style="font-family:arial; color:#FF0000;">Some text.</p>
		* 国际化特性(il8n特性)
			* dir
				指定文本在浏览器中的显示方向，从左往右还是从右往左
				* ltr 从左向右
				* rtl 从右向左
				<html dir="ltr">
			* lang
				指定文档中使用的主要语言
				xml:lang和lang应同时使用
			* xml:lang
				是lang特性的替代特性
		* UI事件特性
			可以将事件与脚本相关联
			* 公共事件
				onclick ondoubleclick onmousedown onmouseup onmouseover onmousemove onmouseout onkeypress onkeydown onkeyup
			* <body>和<frameset>分别在打开和关闭网页时激活
				onload onunload
			* 表单的事件
				onfocus onblur onsubmit onrest onselect onchange
			
### 链接与导航
* 基本链接
	* 链接到其他网页
		<a href="index.html">home page</a>
		<a href="http://www.baidu.com/" title="百度主页">baidu</a>
	* 链接到E-mail地址
		<a href="mailto:name@example.com" title="邮件链接">name@example.com</a>
* URL
	* Uniform Resource Locator(统一资源定位符)
	* 绝对URL和相对URL
		* 相同目录，只使用该文件的名称
		* 子目录，包含子目录名，紧跟正斜杠/以及链接到的网页的名称
		* 父目录，../上一级目录
		* 根目录，/起始表示根目录
		* <base>元素允许用户指定网页的基URL
			<base href="http://www.exampleSite2.com/"/>
* <a>元素创建链接
	* 源锚点
	* name和id创建目标锚点
		<h2><a id="URL">URLS</a></h2>
		
		<li><a href="#URL">URLS</a></li>
	* 其他特性
		* accesskey提供激活链接的键盘快捷键
			<a id="top" accesskey="t">Back to top</a>
		* charset指示URL所指向的文档的字符编码	
			<a href="http://www.amazon.co.jp" charset="ISO-2022-JP">Amazon Japan</a>
		* coords图像那一部分是该链接的内容
		* hreflang指定原链接所指向的网页的语言
			<a href="http://www.amazon.co.jp/" hreflang="JA">Amazon Japan</a>
		* rel指定与href指定的资源之间的关系（主要浏览器不支持）
		* rev与rel相同（主要浏览器不支持）
		* shape图像映射热点区域
		* tabindex获得焦点的顺序
		* target新窗口中打开链接
			<a href="Page2.html" target"_blank">Page 2</a>
		* title可视化文本工具提示
		* type指定链接的MIME类型
			<a href="index.html" type="text/html">Index</a>
		* 高级E-mail链接
			<a href="mailto:info@example.org?subject=XHTML&cc=sales@example.org"></a>
			属性|目的
			---|---
			subject|E-mail主题
			body|E-mail主体添加一条消息
			cc|抄送，使用&连接
			bcc|密送，使用&连接

### 图像、音频和视频
* <img>元素
	* 附带所有通用特性和UI事件特性之外还可以附带
		src alt align border height width hspace vspace ismap usemap longdesc name
	* src指明图像来源URL
	* alt指明图像的描述
		<img src="sss.gif" alt="">
	* height和width特性
		只定义一个值是图片按宽高比展示
	* align(弃用)
	* border(弃用)
		指定边框,单位是像素
		<img src="images/logo.gif" alt="Wrox Logo" border="2"/>
	* hspace和vspace(弃用)
		<img src="images/logo.gif" alt="Wrox Logo" hspace="10" vspace="14"/>
		用于指定图像周围预留的空白
		css中border和margin能实现相同的效果
	* ismap和usemap图像映射
	* longdesc用于指定包含图像详细描述的文档URL(未得到浏览器广泛支持)
	* name(弃用)是id的前身被id替换
* 图像链接
	<a href="../index.html" title="Click here to return">
		<img src="imges/logo.gif" width="338" height="790" alt="Wrox Logo"/>
	</a>
* 图像映射
	* <img>中使用<map>和<area>
	* <object>中使用<map>
* 图像格式
	* GIF图像
		* 索引颜色格式，适用于单调颜色
			16色 4位
			256色 8位
		* GIF动画
	* JPEG图像
		存储和压缩具有很多种颜色的图像，不适用于单调色高对比度硬边线的图像
	* PNG图像
		用途与GIF类似，产生PNG-24位版本
		* 颜色数量不受限制
		* 使用映射为每个像素提供不同层次的透明度
* 添加Flash、视屏和音频
	* <object>元素
		* 文件名以及存放文件的位置
		* 文件的格式
		* 播放该文件所需要的插件的种类
	* 添加Flash影片
		* <param>
		* <embed>
	* 使用SWFObject添加Flash
		使用JavaScript将Flash添加到网页中
		应当使用<div>存放Flash
	* 为网站添加视屏
		<object>中type特性
	* Flash Video添加视屏
	* 添加语音
		* <object> type特性
		* Flash添加MP3
* <object>
	* 能够附带通用特性和UI事件特性以及
		archive border classid codebase codetype data declare height width hspace vspace name standby tabindex usemap
	* archive
		值以空格隔开的URL列表
	* border(弃用)
		css border代替，显示边框的宽度
	* classid
		指定所需要的应用程序类型(如媒体播放器的类型)，浏览器使用该应用程序处理文件
		classid="clsid:02BF25D5-...."
	* codebase
		提供基URL说明从哪里下载插件
	* codetype
		用于指定播放文件所需要的应用程序或者代码的MIME类型
		<object data="sales.xls" codetype="application/vnd.ms-excel"
	* declare
		声明一个对象，但不实例化该对象
		declare="declare"
	* data
		指向需要处理或播放的文件URL
		data="http://www.example.com/mp3s/newsong.mp3"
	* height和width特性
	* hspace和vspace(弃用)被css margin border替代
	* name(弃用)被id代替
	* standby
		指定文本字符串在加载对象时使用
		standby="Trailer for Harry Potter 27 is loading"
	* tabindex
		用于指定网页中对象的焦点移动顺序
	* usemap
		指示对象是一个图像映射
* <param>
	用于向对象传递参数。
	* name和value
		<param name="src" value="movieTrailer.mov"/>
		<param name="autoplay" value="true"/>
	* valueType
		指示参数的类型是个文件、URL还是另外一个对象
	* type指定链接的MIME类型
		type="audio/mpeg"

### 表格
* 基本表格元素和特性
	* <table>
		* 所有通用特性
		* 基本事件特性
		* align bgcolor border cellpadding cellspacing dir frame rules summary width
		* align(弃用)
			<table align="left">文字会跟随环绕
			取消跟随环绕
			使用CSS中clear或<br clear="left" />
		* bgcolor设置表格背景颜色(弃用)
			bgcolor="red"
			被CSS中的backgroundcolor取代
		* border(弃用)边框宽度
			被CSS中的border取代
		* cellpadding(弃用)单元格内部padding
			被CSS中的padding取代
		* cellspacing(弃用)边框间距
			被CSS中的margin取代
		* dir指示表格中文本方向。
			dir="rtl"
			从右到左
			ltr从左到右
		* frame(弃用)控制表格最外侧边框的外观
			frame="frameType"
			被CSS中border取代
		* rules(弃用)指示哪些内边框显示
			rules="ruleType"
			被CSS中的border取代
		* summary用于描述表格
		* width(弃用)
			指定表格的宽度
			width="500"
	* <tr>
		* 附带5个特性
			align bgcolor char charoff valign
		* align(弃用)
			align="alignment"
			值|目的
			---|---
			eft|内容左对齐
			right|右对齐
			center|居中
			justify|两端对齐
			char|在指定字符的第一个实例周围水平对齐
		* bgcolor(弃用)
		* char指定某个字符对齐(没有被支持)
			char="."
		* charoff与char同时使用指定偏移量(没有被支持)
		* valign(弃用)指定单元格内容垂直对齐方式
			valign="verticalPosition"
			值|目的
			top|内容与顶部对齐
			middle|中心垂直对齐
			bottom|底部对齐
			baseline|从相同的水平线开始对齐
	* <td>和<th>
		<td>表格数据，左对齐，非粗体
		<th>表格表格标题，粗体，中心水平对齐
		* 通用特性和基本事件特性和
		abbr align axis bgcolor char charoff colspan headers height nowrap rowspan scope valign width
		* abbr提供单元格内容缩写版本
		* align(弃用)
		* axis值是单元格所属分类的名称列表
			axis="heavy,old,valuable"
			不会带来格式化效果，而是用于保存数据，可以以编程方式使用这些数据
		* bgcolor(弃用)
			被CSS中的background-color取代
		* char
		* charoff
		* colspan设置单元格所占的列
			colspan="2"
		* header值是标题单元格的id特性值的列表
			主要是支持语音浏览器
		* height(弃用)
			被CSS中height取代
		* nowrap
			阻止文本进行换行
			nowrap="nowrap"
		* rowspan单元格跨行的数量
		* scope可以替代header
			scope="range"
			值|目的
			---|---
			row|单元格包含行的标题信息
			col|列的标题信息
			rowgroup|行组的标题信息(<thead>、<tbody>、<tfoot>创建行中的单元格组)
			colgroup|列组的标题信息(<col>或<colgroup>创建列组)
		* valign(弃用)
		* width(弃用)
	* <caption>表格标题
		<table>
			<captoin>Example</caption>
			<tr>...
	* 表格的部分进行分组
		* colspan占据多列
		* rowspan占据多行
		* 标题、主体和脚注划分表格
		* <colgroup>列分组
				
		
### 表单
* 创建表单
	* 创建任何表单都将位于<form>元素中
	* <form>元素不能包含另一个<form>元素
	* <form>至少需要两个特性
		action method
	* <form>附带所有通用特性、UI事件特性以及：
		enctype accept accept-charset onsubmit onreset
	* 特性
		* action
			指示提交表单时将如何处理数据，通常是服务器中的一个网页或程序
			<form action="http://www.example.or/membership/login.aspx">
		* method两种方式发送数据
			* get方法
			* post方法
		* id唯一标识
		* name(弃用)
		* onsubmit表单校验
		* onreset清空表单
		* enctype
			指定post数据编码方式
			* application/x-www-form-urlencoded
				标准方法，替换非字母字符
			* multipart/form-data
				将数据以多个部分方式进行发送
			默认第一种编码方式，上传文件或非ASCII字符必须使用
			enctype="multipart/form-data"
		* accept-charset以空格或逗号隔开的字符集列表
			accept-charset="utf-8"
		* accept类似accept-charset,以逗号隔开
			用户不能上传与列表中类型不同的文件
			accept="image/gif,image/jpg"
		* target指定在哪个框架或窗口中打开表单
		* <form>元素周围会创建额外的空白
* 表单空件
	* 文本输入
		* <input>单行输入控件
			<form action="http://www.baidu.com/" method="get" name="frmSearch">
				Search:
				<input type="text" name="txtSearch" value="Search for" size="20" maxlength="64"/>
				<input type="submit" value="Submit"/>
			</form>
	
			特性|目的
			---|---
			type|必须的，指定输入控件的类型
			name|必须的，发送给服务器的key，值是用户输入部分
			value|为输入控件提供一个初始值
			size|文本输入控件的宽度，单位为字符
			maxlength|最大字符数
		* 当type为text时还有以下特性
			* 所有通用特性
			* disable、readonly、tabindex和accesskey
		* 密码输入控件
			<input type="password".../>
		* <textarea>多行文本输入控件
				<textarea name="txtFeedback" rows="20" cols="50">Enter your feedback here.
				</textarea>
				内容被视为在一个<pre>元素内编写的，格式都被保留
				特性|目的
				---|---
				name|控件名称
				rows|文本行数，对应文本区域高度
				cols|文本列数，对应文本区域宽度
			* wrap不是XHTML规范
				* off滚动栏
				* virtual自动换行显示,发送数据不换行
				* physical自动换行，发送数据也换行
		* 按钮
			* <input>元素创建按钮，通过指定type类型
				* submit提交
				* reset重置
				* button触发脚本按钮
				特性|目的
				---|---
				type|按钮类型
				name|设置按钮名称
				value|显示的文本，如果给定name，value会作为数据发送给服务器
				onclick|触发脚本，值是应该运行的脚本
			* 按钮使用图像
				type为image
				<input type="image" src="submit.jpg" alt="Submit" name="btnImage"/>
				特性|目的
				---|---
				src|指定图像文件的来源
				alt|为图像提供备选文本
			* <button>创建按钮
		* 复选框
			<input> type为checkbox
		* 单选按钮
			<input> type为radio
			特性|目的
			---|---
			checked|指定前是否默认选中
			size|指示单选按钮的大小
		* <select>选择框	
			* <select>
				<select name="colors">
						<option selected="selected" value="">Select color</option>
						<option  value="red">Red</option>
						<option  value="blue">Blue</option>
						<option  value="green">Green</option>
						<option  value="white">White</option>
				</select>
				特性|目的
				---|---
				name|控件名称
				size|滚动列表，可见行数
				multiple|允许多选<select multiple="multiple">
			* <option>
				特性|目的
				---|---
				value|选中的值
				selected|默认选中
				label|分组设置标签
			* <optgroup>分组
					<optgroup label="no">
						<option selected="selected" value="">Select color</option>
					</optgroup>				
		* 文件选择框
			* <input> type为file，method必须是post
			* <form>enctype值为multipart/form-data
			* <input>accept指示上传文件格式
		* 隐藏控件
			<input>type设置为hidden
		* 对象控件
	* 为控件创建标签和<label>元素
		* for必须与id相同
			<table>
				<tr>
					<td><label for="Uname">UserName</label> </td>
					<td><input type="text"id="Uname" name="txtUserName"/> </td>
				</tr>
				<tr>
					<td><label for="Pwd">PassWord</label></td>
					<td><input type="password" id="Pwd" name="pwd"/></td>
				</tr>
			</table>		
		* 包含元素不用for缺点无法对齐
			<label>UserName<input type="text" id="Uname2" name="textUserName"/></label>
			<label>Password<input type="password" id="Pwd2" name="pwdPassword"/></label>			
	* 使用<fieldset>和<legend>结构化表单
		* <fieldset>创建边框
		* <legend>必须是<fieldset第一个子元素，指定主标题
		   <fieldset>
				<legend><em>登录</em></legend>
				<label>UserName<input type="text" id="Uname2" name="textUserName"/></label><br />
				<label>Password<input type="password" id="Pwd2" name="pwdPassword"/></label>
			</fieldset>		
	* 焦点
		* 焦点移动顺序tabindex,起始值必须是1
		* 访问键，切换快捷键
	* 禁用和只读的控件
		* readonly只读，用户无法改变控件本身的值
		* disable禁用，值无法发送给服务器
		元素|readonly|disabled
		---|---|---
		<textarea>|是|是
		<input type="text"/>|是|是
		<input type="checkbox"/>|否|是
		<input type="radio"/>|否|是
		<input type="submit"/>|否|是
		<input type="reset"/>|否|是
		<input type="button"/>|否|是
		<select>|否|是
		<option>|否|是
		<button>|否|是
		
		特性|readonly|disabled
		---|---|---
		可修改|可使用脚本修改，用户不能修改|当禁用时不能修改
		将发送到服务器|是|当禁用时不能修改
		将接收焦点|是|否
		包含在焦点移动顺序中|是|否
	* 向服务器发送表单数据
		* HTTP get方法
		* HTTP post方法

### 框架
* 简介
	使用<frameset>元素代替<body>元素，定义将网页划分为几行几列。然后使用<frame>元素代表每个框架
	<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Frameset//EN"
		"http://www.w3.org/TR/xhtml1/DTD/xhtml1-frameset.dtd">
	<html>
	<head>
		<title>Frames example</title>
	</head>
	<frameset rows="150,*,100">
		<frame src="top_frame.html"/>
		<frame src="main_frame.html"/>
		<frame src="bottom_frame.html"/>
		<noframes><body>
			...
		</body></noframes>
	</frameset>
	</html>
* <frameset>
	指定浏览器窗口将被划分为多个航和列
	* cols 指定框架集中列的数量
		* 像素
		* 窗口百分比
		* 相对宽度
			cols="3*,2*,1*"
		* 通配符表示网页中剩余未被占据的空间
		* 不指定cols特性，默认值是100%
	* rows 指定框架集中行的数量
	* 浏览器专用扩展
		* border指定框架边框的宽度
		* frameborder是否显示框架之间的边框
		* framespacing只能在Internet Explorer中使用
			指定框架集中框架之间的 空间量
* <frame>
	指示框架集中每个框架的内容，没有与<frame>元素相关的CSS样式
	* src指示应用于框架中的文件
	* name为框架指定名称，这里name没有被id替换
	* frameborder是否显示框架之间的边框
	* marginwith和marginheight
	* noresize阻止用于调整框架的大小
		noresize="noresize"
	* scrolling
		scrolling="yes"
	* longdesc提供链接指向一个对框架内容进行详细描述的网页
		longdesc="framedecription.html"
* <noframes>
	如果用户的浏览器不支持框架，那么<noframes>内容将显示给用户
	必须在<noframes>中放一个<body>
* 框架之间的链接
	<frameset cols="200,*">
		<frame src="frames/linksNav.html"/>
		<frame src="frames/linksMain.html" name="main_page"/>
	</frameset>
	将name设置给target，链接将在name值为main_page的<frame>中打开
	<a href="http://www.wrox.com" target="main_page">Wrox Press</a>
	target特性值
	值|目的
	_self|将网页加载到当前框架中
	_blank|打开新窗口
	_parent|加载到父窗口
	_top|加载到当前窗口，替换任何当前框架
* <base>为网页设置默认目标框架
	<head>
		<base target="main_page"/>
	</head>
* 框架集嵌套
	<frameset rows="*,300,*">
		<frame src="frames/top_frame.html"/>
		<frameset cols="*,400,*">
			<frame src="frames/blank.html"/>
			...
		</frameset>
		<frame src="frames/bottom_frame.html"/>
	</frameset>
* <iframe>创建内联框架或浮动框架
	<body>
	<h1>Floating frame</h1>
	<p>Here you can see a map.
		<iframe src="http://...">
			Cannot see the map?
			<a href="http://...">
			Click here to view our location on Google Maps</a>
		</iframe>
	It should show you where to find us.</p>
	</body>
	* 可以出现在网页中的任何位置
	* <iframe>和</iframe>之间的内容在浏览器不支持浮动框架时才会显示
	* 没有特定于<iframe>的事件或CSS样式
	* src必须有，指示浏览器框架要显示的网页
	* align(弃用)指示浮动框架外部的文本显示方式
	* height和width特性
	* frameborder是否显示框架的边框，值为0则没有
	* longdesc提供链接指向一个对框架内容进行详细描述的网页
	* marginwith和marginheight
	* scrolling指示框架是否应当具有滚动条

### CSS
* 简介
	为元素关联规则而工作
	td {width: 38px;}
	选择器 {属性:值}
* 继承
* CSS规则位置
	* 在<styel>位于<head>中
		<head>
			<title>Internal Style sheet</title>
			<style type="text/css">
				body {
					color: #000000;
					background-color: aquamarine;
					font-family: arial, verdana, sans-serif;
				}

				h1 {
					font-size: 18pt;
				}

				p {
					font-size: 12pt;
				}
			</style>
		</head>
	* 作为元素的style特性
		<td style="font-family:courier; padding:5px; border-style:solid; border-width:1px; border-color:#000000;">
	* <link>
		* 描述两个文档间的联系，对于使用<link>元素创建的链接，两个文档自动相互关联到一起
		* 当用于样式表示，必须附带3个特性：type、rel、href
			<link rel="stylesheet" type="text/css" href="../CSS/interface.css"/>
		* 附带特性
			charset dir href hreflang media rel rev style target type
			* rel指定包含链接的文档和链接到的文档之间的关系
				rel="stylesheet"
			* type指示作为链接目标的文档的MIME类型
				type="text/css"
			* href指定目标文档的URL
				href="../stylesheets/interface.css"
			* hreflang指定了编写特定资源的语言
				hreflang="en-US"
			* media指定了文档准备使用的输出设备
				media="screen"
				值|用途
				---|---
				screen|非分页的计算机屏幕
				tty|具有固定间距字符网格的媒体，如电传打字机设备、终端以及具有有限显示能力的移动设备
				tv|具有低分辨率、彩色屏幕和有限滚动网页能力的TV设备
				print|打印文档，有时称为分页媒体
				projection|投影仪
				handheld|便携式设备，这类设备具有较小的屏幕，依赖于位图图形，并且具有有限的带宽
				braille|Braille触觉反馈设备
				embossed|Braille分页打印机
				aural|语音合成设备
				all|适用于所有设备
		* <style>
			* 总是附带type特性。还可以附带特性
				dir lang media title type
			*　在<head>中使用，在网页中包含样式表规则，而不是链接到一个外部文档
				<head>
					<title>
					<link rel="stylesheet" type="text/css" href="../styles/mySite.css"/》
					<style type="text/css">
						h1 {color: #FF0000;}
					</style>
				</head>
		* 外部样式表的有点
			* 可以不用为每个网页重复相同的样式规则
			* 可以仅通过调整样式表来改变多个网页的外观
			* 一旦网站的访问者在打开第一个网页时下载了CSS样式表，后面的网页就能以更快的速度加载。
			* 样式表可以作为样式模板
			* 可以为同一个文档附加不同的样式表
			* 可以实现模块化开发以及更好的重用性
			* 删除样式表是网站对视力受损的人来说根据有可访问性
* CSS属性
		属性系列|属性名
		---|---
		字体|font、font-family、font-size、font-size-adjust、font-stetch、font-style、font-variant、font-weight
		文本|color、direction、letter-spacing、text-align、text-decoration、text-indent、text-shadow、text-transform、unicode-bidi、white-space、word-spacing
		边框|border、border-bottom、border-bottom-color、border-bottom-style、border-bottom-width、border-color、border-left、border-left-style、with、border-left-with、border-right、border-right-color、border-right-style、border-right-width、border-style、border-top、border-top-color、border-top-styel、border-top-width、boder-with
		内边距|padding、padding-bottom、padding-left、padding-right、padding-top
		背景|Backg、round、background-attachment、background-color、background-image、background-position、background-repeat
		页边距|margin、margin-bottom、margin-left、margin-right、margin-top
		定位|bottom、clip、left、overflow、right、top、vertical-align、z-index
		生成的内容|content、counter-increment、counter-reset、quotes
		外边框|outline、outline-color、outline-style、outline-width
		表格|list-style、list-style-image、list-style-position、list-style-type、marker-offset
		分类|clear、cursor、display、float、position、visibility
* 控制文本
		* 直接影响字体及其外观的属性
		* 对文本具有相同的效果，但是与使用的字体无关的属性
			属性|目的
			---|---
			font|通过该属性将下面的多个属性组合成一个属性
			font-family|指示应当使用的字型或字体系列
			font-size|字体大小
			font-weight|字体是否加粗
			font-style|字体是否斜体
			font-stretch|控制字体字母的宽度
			font-variant|指定字体是否大小写
			font-size-adjust|字符尺寸纵横比
	
			* 字型typeface是字体族，如Arial字体族
			* 字体font是字体族的特定成员，如Arial 12-point粗体
		* font-family
			p.two {font-family: times,"times new roman", serif;}
			通用字体名|字体类型|实例
			---|---|---|---
			serif|具有衬线的字体
			sans-serif|没有衬线的字体
			monospace|固定宽度字体
			cursive|仿效手写的字体
			fantasy|用于标题等内容的修饰性字体
		* font-size指定字体的大小
			* 长度
				px em ex pt in cm pc mm
			* 绝对大小
				xx-small x-small small medium large x-large xx-large
			* 相对大小
				smaller larger
			* 百分比
				2% 10%
		* font-weight加粗
			* 取值
				normal bold bolder lighter 100 200 300 400 500 600 700 800 900
		* font-style倾斜
			* 取值
				normal italic oblique
		* font-variant大写字母较小版本	
			* 取值
				normal samll-caps
		* font-stretch(还没有被主要的浏览器支持)
			* 固定值
				ultra-condensed extra-condensed condensed semi-condensed semi-expanded
				expanded extra-expanded ultra-expanded
			* 相对值
				normal wider narrower
			p {font-family:arial; font-stretch: condensed;}
		* font-size-adjust(还没有被主要的浏览器支持)修改字体的纵横比
* 文本格式化	
	属性|目的
	---|---
	color|文本颜色
	text-align|水平对齐方式
	vertical-align|垂直对齐方式
	text-decoration|下划线、上划线、删除线或闪烁
	text-indent|相对于左边框的缩进距离
	text-transform|指定内容为全部大写、全部小写或者首字母大写
	text-shadow|具有阴影
	letter-spacing|控制字母间的宽度
	word-spacing|控制单词之间的空间量
	white-space|指定空白是否折叠、保留、不能换行
	direction|文本的方向
	* color
		p {color:#ff0000;}
	* text-align
		left right center justify
	* vertical-align
		span.footnote{vertical-align: sub;}
		值|目的
		---|---
		baseline|内容与父元素的基线对齐
		sub|元素成为下标
		super|元素成为上标
		top|内容与最高元素顶部对齐
		text-top|内容与最高文本顶部对齐
		middle|中心垂直对齐
		bottom|最低元素替补对齐
		text-bottom|最低文本的底部对齐
	* text-decoration
		值|目的
		---|---
		underline|内容下方加线
		overline|内容顶部加线
		line-through|内容中间加线
		blink|创建闪烁的文本
	* text-indent缩进元素内文本的第一行
		.indent {text-indent:3em}
	* text-shadow创建投影
		.dropShadow {text-shadow: #999999 10px 10px 3px;}
	* text-transform指定大小写
		值|目的
		---|---
		none|不发生任何改变
		capitalize|单词首字母大写
		uppercase|大写
		lowercase|小写
	* letter-spacing字间距
	* word-spacing单词间距
	* white-space控制是否保留空白
		值|含义
		---|---
		normal|空白折叠
		pre|保留空白
		nowrap|显示的提供<br />后才会换行，否则不换行
		
		.pre {white-space:pre;}
		.nowrap {white-space:nowrap;}
	* direction类似于dir特性
		值|含义
		---|---
		ltr|从左向右
		rtl|从右到左
		inherit|与父元素相同
* 文本伪类		
	* first-letter只应用于第一个字母的规则
		p.introduction:first-letter {font-size:42px;}
	* first-line只应用于第一行
		p.introduction:first-line {font-weight:bold}
* 选择器
	* 通用选择器
		匹配文档中的所有元素类型
		*{}
	* 类型选择器
		h1,h2,h3 {}
	* 类选择器
		.BackgroundNote {}
		p.BackgroundNote {}
		同时拥有多个class值
		<p class="important code"> 
		p.important.code {}
	* id选择器
		id唯一,所以选择器只应用于一个元素
		#abstract 
	* 子选择器
		tb>b {}
		直接子元素
		table>b {}没有意义
	* 派生选择器
		table b{}
		应用于table下所有子元素
	* 相邻兄弟选择器
		h1+p {}
		<h1>后面的<p>元素指定规则
	* 通用兄弟选择器
		h1~p {}
	* 特性选择器
		p[id] {}
		...
* 长度
	* 相对单位
		* px
		* em
		* ex
	* 绝对单位
		pt pc in cm mm
	* 百分比
* 框模型简介
	* border
		* border-color 边框颜色
			* border-bottom-color
			* border-right-color
			* border-top-color
			* border-left-color
		* border-style 实线虚线或双线
			* border-bottom-style
			* border-right-style
			* border-top-style
			* border-left-style
			值|描述
			---|---
			none|没有边框(等价于border-width:0;)
			solid|单条实线
			dotted|一系列点
			dashed|一系列短线
			double|两条实线
			groove|雕刻效果
			ridge|与groove相反
			inset|嵌入效果
			outset|画布外效果
			hidden|和none效果相同
		* border-width 边框宽度
			值可以为 thin medium thick
			* border-bottom-width
			* border-right-width
			* border-top-width
			* border-left-width
		* 简写形式
			p {border: 4px solid red;}
			也可以用
			* border-bottom
			* border-right
			* border-top
			* border-left
	* padding 
		* padding-bottom
		* padding-right
		* padding-top
		* padding-left
	* margin
		* margin-bottom
		* margin-right
		* margin-top
		* margin-left
	* 框的范围
		特性|目的
		---|---
		height|框的高度
		width|框的宽度
		line-height|文本行的高度
		max-height|框的最大高度
		min-height|框的最小高度
		max-width|框的最大宽度
		min-width|框的最小宽度
		* overflow
		值|目的
		---|---
		hidden|溢出内容被隐藏
		scroll|设置滚动
### 更多层叠样式表
* 链接
	* color 链接颜色
	* background-color 链接背景色，类似记号笔绘制效果
	* text-decoration 控制是否具有下划线
	* 4个伪类
		伪类|目的
		---|---
		link|正常状态链接
		visited|已经访问的链接
		hover|鼠标悬停的链接
		active|当前激活的链接
* 背景
	属性|目的
	---|---
	background-color|指定背景颜色
	background-image|指定图像作为背景
	background-repeat|是否重复显示背景图像
	background-attachment|是否固定背景图像位置
	background-position|图像定位位置
	background|简写形式
	* background-color
	* background-image	
		body {background-image:url("images/background.gif") background-color:#cccccc}
	* background-repeat
		值|目的
		---|---
		repeat|重复覆盖整个网页
		repeat-x|水平方向重复
		repeat-y|垂直方向重复
		no-repeat|图像仅显示一次
	* background-position(固定背景的位置)
		值|含义
		---|---
		x% y%|x、y轴百分比
		x y|x、y绝对长度，单位为像素
		left|左边显示
		center|居中显示
		right|右边显示
		top|顶部显示
		bottom|底部显示
	* background-attachment用于水印
		值|目的
		---|---
		fixed|图像不移动
		scroll|设置滚动
	* background简写形式
		* background-color
		* background-image
		* background-repeat
		* background-attachment
		* background-position
		body {background:#cc66ff;url("images/background.gif") fixed no-repeat center;}
* 列表
	属性|目的
	---|---
	list-style-type|控制标记符的形状或外观
	list-style-position|当列表中的某一项占据超过一行的空间时，这个属性指定了标记符与文本的相对位置
	list-style-image|指定图像作为标记符，而不是符号
	list-style|简写形式
	marker-offset|指定标记符与文本间的距离
	* list-style-type
		值|标记符
		---|---
		none|没有标记符
		disc|填充的圆
		circle|空心圆
		square|填充的正方形
		decimal|数字
		decimal-leading-zero|前面加0的数字
		lower-alpha|小写字母
		upper-alpha|大写字母
		lower-roman|小写罗马数字
		upper-roman|大写罗马数字
	* list-style-position
		* inside 标记符在文本块之内
		* outside 标记符在文本块左侧(默认)
	* list-style-image
		指定一幅图像为标记符
	* list-style简写形式
* 表格
	* 表格专用属性
		属性|目的
		---|---
		border-collapse|两个表格边框接触时，边框的显示方式
		border-spacing|指定单元格之间应该有的空白宽度
		caption-side|标题在表格的那一边
		empty-cells|空单元格是否显示边框
		table-layout|强制表格使用指定的尺寸
	* border-collapse
		* collapse 水平边框将折叠，垂直边框将互相邻接
		* separate 遵守独立的规则，从而可以使用附加的属性进行进一步的控制
	* border-spacing
		第一个只用于水平间隔，第二个值用于垂直间隔
		table.two {border-spacing: 2px 4px;}
	* empty-cells空单元格边框显示方式
		值|目的
		---|---
		show|显示边框(默认)
		hide|隐藏边框
		inherit|与父元素相同
	* caption-side
		值|目的
		top|表格上方
		right|表格右边
		bottom|表格下方
		left|表格左边
	* table-layout
		值|目的
		---|---
		auto|查看每个单元格(默认)
		fixed|仅依赖于表格或其单元格指定的宽度
		inherit|与父元素相同
* 外边框
	属性|目的
	---|---
	outline-width|外边框宽度
	outline-sytle|外边框样式
	outline-color|外边框颜色
	outline|简写形式
	* outline-width 必须是长度值或thin、medium、thick
		input {border-width:2px;}
	* outline-sytle 线段样式solid、dotted或dashed
		input {outline-style:solid;}
	* outline-color	外边框颜色
		input{outline-color:#ff0000;}
	* outline 简写形式
* ":focus"伪类和":active"伪类
 元素获取焦点时:focus和激活时:active添加关联样式
 input {border:none;background-color:#dddddd;}
 input:focus {background-color:#c4c4c4}
* 生成的内容
	* ":before"和":after"伪元素
		定义元素的每个实例前面或之后添加文本
		h1:after{
			content: "aaaaaaaaaaaa";
			color:#ff0000;
		}
	* content
		指示内容应当添加到文档中
		值|目的
		---|---
		字符串|插入纯文本，文本不能包含双引号
		URL|指向要插入的图像、文本文件、或HTML文件
		计数器|网页中元素进行编号的计数器
		atrr(x)|元素附带的名称为x的特性的值
		open-quote|插入适当的左双引号
		close-quote|插入适当的右双引号
		no-open-quote|不使用左双引号
		no-close-quote|不使用右双引号
		* 计数器
			body {counter-reset:chapter; counter-reset:section;}
			h1:brefore {content:"Chapter" counter(chapter)":";}
			h2:brefore {content:counter(chapter) "." counter(setction) " ";}
			h1 {counter-increment: chapter;counter-reset:section;}
			h2 {counter-increment: section}
		* 双引号
* 其他属性
	* cursor指定显示的鼠标光标类型
		值|描述
		auto|光标的形状取决于悬停的上下文区域
		crosshair|十字准线或者加号
		default|通常是箭头
		pointer|指示方向的手状形状
		move|握着的手状形状
		e-resize ne-resize nw-resize n-resize se-resize sw-resize s-resize w-resize|指示可以移动某条边
		text|类似于竖线I
		wait|沙漏
		help|问号或者气球
		<url>|光标图像文件的源
	* display将元素强制改为块级别或者内联框。
		a {display: block;}
		p {display: inline;}
		p {display: none}
	* visibility隐藏框
		* visible显示框及内容
		* hidden框及内容不可见
		p.invisible {visibility:hidden;}
* 附加规则
	* @import规则：模块化的样式表
		起始位置导入其他样式表
		@import "mystyle.css"
		@import url("mystyle.css")
	* "!important"
		当两个样式表规则互相冲突的时候可以使用"!improtant"指定某个特定的规则更高的优先级
		p {font-size:18pt !improtant;
			font-weight:bold !important;}
	* @charset
		必须在样式表的起始位置，指定字符集
		@charset "iso-8859-1"
* 使用CSS进行定位和布局
	* 正常流(默认)
		网页中的块级别元素从上向下排列，内联元素从左向右排列
	* position
		指定如何控制框的位置
		值|含义
		---|---
		static|正常流(默认)
		relative|相对他在正常流中的位置有所偏移
		absolute|使用x和y坐标精确定位
		fixed|根据窗口的左上角计算，滚动不改变位置
	* 框偏移属性
		当position指定为relative、absolute、fixed时
		属性可用值top、left、bottom、right
		* 相对定位
			p.two {
				position: relative:
				left: 40px;
				top: -40px;
			}
		* 绝对定位
			绝对定位的框独立于正常流之外
		* 固定定位
			从正常流中独立出来，滚动不改变位置
		* z-index
			值是一个数字，数字越大，元素的显示就会越接近顶部
		* float浮动定位
			将元素独立于正常流之外，并且将它尽可能远的放在包含框的左边或右边
			值|目的
			---|---
			left|框浮动在包含元素的左边，内容流动到它的右边
			right|框浮动在包含元素的右边，内容流动到它的左边
			none|框不浮动，仍然位于正常流中的位置
			inherit|与父元素相同
		* clear
			指示没有任何内容出现在指定的位置
			left、right、both、none

### 设计问题
* 字体尺寸
	所有浏览器默认尺寸16px
* CSS重置
	浏览器默认会为某些元素添加页边距和内边距
	table，caption,tbody,tfoot,thead,tr,th,td{
		margin:0;
		padding:0;
		border:0;
		outline:0;
		font-size:100%;
		vertical-align:baseline;
		background:transparent;
	}
	body{line-height:1;}

### JavaScript
* JS嵌入(body、head或外部文件)
	* 添加到<script>元素中，type设置为text/javascript
		<p>
			<script type="text/javascript">
				document.write("body 中的js")
			</script>
		</p>		
	* src引入外部文件
		<script type="text/javascript" src="my_js.js"></script>
	* 注释
		//
		/*  */
	* <noscript>
		禁用JS时的替代内容
	* 数据类型
		* number
		* string
		* boolean
		* null
		* undefined
* 文档对象模型(DOM)
	对象|意义
	---|---
	document|代表整个文档
	anchor|代表所有锚点
	applet|代表所有小程序
	area|代表<area>图像映射
	forms|代表所有<form>标签
	image|代表所有图像
	link|代表所有超链接
	forms具有子对象:Button、CheckBox、FileUpload、Hidden、Option、Password、Radio、Reset、Select、Submit、Text、TextArea.
	* .调用
		document.links[0].href
	* document
		属性名称|目的|读/写
		---|---|---
		alinkColor|指定链接的颜色|读写
		bgcolor|指定背景颜色|读写
		fgcolor|前景文本的颜色|读写
		lastModified|文档最近一次修改的日期|只读
		linkColor|指定链接的颜色|读写
		referrer|用户出发网页的URL|只读
		title|网页标题|只读
		vlinkColor|链接被单击后的颜色|读写
		
		方法名|目的
		---|---
		write(string)|向文档添加文本或元素
		writeln(string)|末尾添加新行
	* forms
		属性名称|目的|读/写
		---|---|---
		action|指定<form>中的action特性值|读写
		length|给出表单控件的总数量|只读
		method|<form>中method特性的值|读写
		name|<form>中name特性的值|只读
		target|<form>中target特性的值|读写
		
		方法名称|目的
		---|---
		reset()|将表单设置为默认值
		submit()|提交表单
	* 表单元素
		属性|所属元素|目的|读/写
		---|---|---|---|---
		checked|复选和单选按钮|选中返回true，没有返回false|读写
		disabled|除了hidden之外的所有元素|当禁用并且用户无法与其交互时返回true|读写
		form|所有元素|返回元素所在表单的引用|只读
		length|选择框|<select>中选项的数量|只读
		name|所有元素|name特性的值|只读
		selectedIndex|选择框|当前选中的项的索引号|读写
		type|所有元素|表单控件的类型|只读
		value|所有元素|访问元素的value特性或输入文本的内容|读写

		方法名称|所属元素|目的
		---|---
		blur()|除了hidden外所有元素|将焦点从当前活动的元素移动到Tab键顺序中的下一个元素
		click()|除了text元素之外的所有元素|模拟用户在元素上单击鼠标
		focus()|除了hidden之外的所有元素|将焦点赋予钙元素
		select()|除了hidden之外的所有元素|选择该元素中的文本
	* images
		属性|目的|读/写
		---|---|---
		border|<img>元素的border特性，使用像素指定边框的宽度|读写
		complete|指示是否已经成功加载了图像|只读
		height|图像的高度|读写
		hspace|图像上下间隔|读写
		lowsrc|指定一个低分辨率版本的图像|读写
		name|name特性|读写
		src|src特性|读写
		vspace|左右间隔|读写
		width|图像宽度|读写
	* 对象的不同类型
		* W3C DOM
		* 内置对象
		* 自定义对象
* 使用JS编程
	* 声明变量不是必须的
		var userName
	* 定义函数
		function calculateArea(width,height){
			area=width * height
			return area
		}
	* 对象
		* 字符串对象
		* 日期对象Date
		* 数学对象Math
		* 数组对象Array
			方法|目的
			---|---
			concat()|连接两个或多个数组
			join(separator)|使用给定的元素连接
			reverse()|以相反顺序返回数组
			slice()|返回数组的指定部分
			sort()|返回经过排序的数组
		* 窗口对象
			每个浏览器窗口和框架都对应于一个窗口对象
			属性|目的
			---|---
			closed|窗口是否已关闭
			defaultStatus|定义窗口状态栏中显示的默认消息
			document|文档对象
			frames|当前窗口中所有已命名子框架的引用的数组
			history|访问URL的历史对象
			location|当前窗口的URL
			name|窗口的名称
			status|定义状态栏中显示的临时信息
			statusbar|指示状态栏是否可见 window.statusbar[.visible=false]
			toolbar|指示工具栏是否可见 window.toolbar[.visible=false]
			top|多个窗口中对上面浏览器的引用
			window|当前窗口或框架
			
			方法|目的
			altert()|显示警告框
			back()|与浏览器back键相同
			blur()|移除焦点
			close()|关闭窗口
			confirm()|生成确认对话框
			focus()|获取焦点
			forward()|等价于单击浏览器forward按钮
			home()|转到浏览器主页
			moveBy(x,y)|移动窗口
			moveTo(x,y)|将窗口移动到(x,y)
			open(URL,name[,features])|打开一个新的浏览器窗口
			print()|打印当前窗口的内容
			prompt()|创建一个对话框，让用户输入内容
			stop()|与浏览器中的stop按钮相同
* 事件
	* 窗口事件
	* 用户事件
	事件|目的|具有该事件的元素
	---|---|---
	onload|文档已经完成加载|<body>、<frameset>
	onunload|文档从窗口或框架中卸载或删除|<body>、<frameset>
	onclick|单击鼠标|大多数元素
	ondblclick|双击鼠标|大多数元素
	onmousedown|鼠标按下|大多数元素
	onmouseup|释放鼠标|大多数元素
	onmouseover|光标移动到元素上|大多数元素
	onmousemove|光标在元素上移动|大多数元素
	onmouseout|光标移出元素|大多数元素
	onkeypress|按下并释放键|大多数元素
	onkeydown|按住键|大多数元素
	onkeyup|释放键|大多数元素
	onfocus|元素获得交点|<a>、<area>、<button>、<input>、<label>、<select>、<textarea>
	onblur|元素失去焦点|<a>、<area>、<button>、<input>、<label>、<select>、<textarea>
	onsubmit|提交表单|<form>
	onreset|重置表单|<form>
	onselect|用户选择了文本字段中的某些文本|<input>、<textarea>
	onchange|失去焦点并且值已改变|<input>、<select>、<textarea>
	
### 使用JS
* 表单验证
	 <script type="text/javascript">
			function validate(form){
				returnValue=true;
				userName=form.txtUserName.value;
				password1=form.txtPassword.value;
				password2=form.txtPassword2.value;

				if(userName.length<6){
					returnValue=false;
					document.getElementById("txtUserName").nextSibling.innerHTML="最少6个字符"
					frmRegister.txtPassword.value="";
					frmRegister.txtPassword2.value="";
					frmRegister.txtUserName.focus();
				}
				return returnValue;
			}
		</script>
	</head>
	<body>
	<form name="frmRegister" method="post" action="register.aspx" onsubmit="return validate(this);">
		<div>
			<label for="txtUserName">Username:</label>
			<input type="text" name="txtUserName" id="txtUserName" size="12"/><span class="msg"></span>
		</div>
		<div>
			<label for="txtPassword">Password:</label>
			<input type="password" name="txtPassword" id="txtPassword" size="12"/>
		</div>
		<div>
			<label for="txtPassword2">Confirm your password:</label>
			<input type="password" name="txtPassword2" id="txtPassword2" size="12"/>
		</div>
		<div>
			<input type="submit" value="Log in"/>
		</div>
	</form>
	</body>
	* replace()
	* test()方法和正则表达式
		if(!/^\d+(\.\d{1,2})?$/.test(amountEntered)){...}
	* 选择框选项
		* select对象具有selectedIndex属性
			form.select.selectedIndex
		* 获取的是选项的值而不是index
			form.select.options[selected].value
	* 单选按钮
		form.radSuit[i].checked
	* 复选框
		form.chkSuit[i].checked
* 增强表单
	* 为第一个表单设置焦点
		<body onload="document.frmRegister.txtUserName.focus();">
	* 自动移动焦点
		onkeyup="if(this.value.length>=6){
            this.form.txtPassword.focus();
        }"
	* 禁用文本输入框
		 document.frmRegister.login.disabled=true;	
	* 大小写转换
		* toLowerCase()
		* toUpperCase()
		onblur="this.value=this.value.toUpperCase()"
	* 删除头尾空格
		substring()
	* 选择文本区域内容
		* focus()+select()
			ele=document.frmRegister.login;
			ele.focus();
			ele.select();
* JavaScript库
	* Prototype和Scriptaculous库创建动画、轻型窗、拖放可排序列表
	* JQuery创建模态窗口
	* MochiKit创建可排序的表格
	* YUI库创建日历和文本框输入自动完成
	
### 发布网站
* <meta>
	* 特性
		* 通用特性
			dir、lang、xml:lang、title
		* 特有特性
			schema、name、content、http-equiv
	* name和content
		* name和description
			<meta name="decription" content="...."/>
		* name和keywords
			<meta name="keywords" content="php,computer,programming,..."/>
		* name和robots
			阻止程序索引网页跟踪网页中的链接
			<meta name="robots" content="noindex, nofollow"/>
			值|含义
			---|---
			all|索引所有网页
			none|不索引任何网页
			index|索引当前网页
			noindex|不索引当前网页
			follow|跟踪网页中的链接
			nofollow|不跟踪网页中的链接
	* http-equiv和content
		* 使网页过期
			<meta http-equiv="expires" content="Fri, 16 April 2010 23:59:59 GMT"/>
		* 阻止浏览器缓存网页
			<meta http-equiv="pragma" content="no-cache"
		* 刷新和重定向网页
			<meta http-equiv="refresh" content="10;URL=http://..."/>
		* 指定作者
			<meta http-equiv="author" content="Jon Duckett"/>
		* 设置字符编码
			<meta http-equiv="Content-Type" content="ISO-8859-1"/>
	* scheme
		<meta scheme="usa" name="date" content="04-16-1975"
		<meta scheme="Europe" name="date" content="16-04-75"
* 测试网站
	http://validator.w3.org在线检查
	Dreamweaver检查
* 发布网站
	* 获取域名
	* 主机托管
	* FTP
* 公布网站

### HTML5
* 文档类型声明
	<!DOCTYPE html>
* 样式标记被删除
	包括<big>、<center>、<font>、<s>、<strike>、<tt>、<u>但任然可以工作
* 新语义
	* <nav>显示导航部分
	* <header>引导性或导航内容的题头
	* <footer>用于脚注信息，如版权以及作者信息
	* <article>文档中的一个独立部分，如博客条目或一篇报纸文章
	* <section>文档或应用程序的通用部分
	* <hgroup>包含独立部分的题头
	* <aside>表示只与其余内容略微相关的内容
	* <figure>为视频或图像关联一个标题
	* <progress>表示任务完成情况
	* <command>用户可以调用的命令
	* <time>表示日期或时间
* <input>元素的type新值
	* tel用于电话号码
	* search用于搜索
	* url 用于网页路径
	* email用于email
	* datetime特性添加日期和时间
	* date用于日期没有时区的
	* month用于具有年份和月份的日期
	* week用于具有星期数和年份的日期
	* datetime-local具有时区
	* number用于数值
	* range用于具有额外信息的数值
	* color用于使用16进制代码或指定的颜色
* 新的多媒体元素
	<audio><video>不依赖于插件
* 新的API
	* 离线数据存储
	* 地理位置
	* 画布
	* 基于时间的媒体回放
	* 拖放
	* 跨文档消息传送































































































































































