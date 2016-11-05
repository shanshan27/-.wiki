HTML5测试题
1.输入完网(http://www.cnblogs.com/)址按下回车，到看到网页这个过程中发生了什么？
(1)域名解析

(2)发起TCP的3次握手

(3)建立TCP连接后发起http请求

(4)服务器端响应http请求，浏览器得到html代码

(5)浏览器解析html代码，并请求html代码中的资源

(6)浏览器对页面进行渲染呈现给用户
2.<!DOCTYPE> 声明帮助浏览器正确地显示网页。
3.<base> 标签为页面上的所有链接规定默认地址或默认目标
Eg:
<head>
<base href="http://www.w3school.com.cn/images/" />
<base target="_blank" />
</head>
4.<link> 标签最常用于连接样式表：
Eg:
<head>
<link rel="stylesheet" type="text/css" href="mystyle.css" />
</head>
5.<style> 标签用于为 HTML 文档定义样式信息。
Eg:
<head>
<style type="text/css">
body {background-color:yellow}
p {color:blue}
</style>
</head>
6.元数据（metadata）是关于数据的信息。
<meta> 标签提供关于 HTML 文档的元数据。元数据不会显示在页面上，但是对于机器	是可读的。
典型的情况是，meta 元素被用于规定页面的描述、关键词、文档的作者、最后修改时	间以及其他元数据。
<meta> 标签始终位于 head 元素中。
元数据可用于浏览器（如何显示内容或重新加载页面），搜索引擎（关键词），或其他 web 	服务。
Eg:
针对搜索引擎的关键词
一些搜索引擎会利用 meta 元素的 name 和 content 属性来索引页面。

下面的 meta 元素定义页面的描述：
<meta name="description" content="Free Web tutorials on HTML, CSS, XML" />

下面的 meta 元素定义页面的关键词：
<meta name="keywords" content="HTML, CSS, XML" />
name 和 content 属性的作用是描述页面的内容。
7.在某些个别的情况下，比如属性值本身就含有双引号，那么必须使用单引号.
Eg:
name='Bill "HelloWorld" Gates'
8.标题（Heading）是通过 <h1> - <h6> 等标签进行定义的。
9.段落是通过 <p> 标签定义的。
10.在不产生一个新段落的情况下进行换行（新行），请使用 <br /> 标签.
11.HTML 链接是通过 <a> 标签进行定义的。
Eg:
<a href="http://www.w3school.com.cn">This is a link</a>
12.HTML 图像是通过 <img> 标签进行定义的。
Eg:
<img src="w3school.jpg" width="104" height="142" />
注: 图像的名称和尺寸是以属性的形式提供的。
13.<hr /> 标签在 HTML 页面中创建水平线。
14.<!--这是一段注释。注释不会在浏览器中显示。-->
15.文本格式化标签
标签	描述
<b>	定义粗体文本。
<big>	定义大号字。
<em>	定义着重文字。
<i>	定义斜体字。
<small>	定义小号字。
<strong>	定义加重语气。
<sub>	定义下标字。
<sup>	定义上标字。
<ins>	定义插入字。
<del>	定义删除字。
<s>	不赞成使用。使用 <del> 代替。
<strike>	不赞成使用。使用 <del> 代替。
<u>	不赞成使用。使用样式（style）代替。
16.引用标签
标签	描述
<b>	定义粗体文本。
<big>	定义大号字。
<em>	定义着重文字。
<i>	定义斜体字。
<small>	定义小号字。
<strong>	定义加重语气。
<sub>	定义下标字。
<sup>	定义上标字。
<ins>	定义插入字。
<del>	定义删除字。
<s>	不赞成使用。使用 <del> 代替。
<strike>	不赞成使用。使用 <del> 代替。
<u>	不赞成使用。使用样式（style）代替。
17.img的alt与title有什么区别？
   Alt是资源不能正常加载的时候显示的内容，title是鼠标悬浮在资源上显示的内容。
18.strong与em有什么差异？
   Strong是粗体，em是斜体。
19.使用 Target 属性，你可以定义被链接的文档在何处显示。
    Eg：
<a href="http://www.w3school.com.cn/" target="_blank">Visit W3School!</a>
20.命名锚的语法
<a name="label">锚（显示在页面上的文本）</a>
Eg：
(1).我们在 HTML 文档中对锚进行命名（创建一个书签）：
       <a name="tips">基本的注意事项 - 有用的提示</a>

(2).我们在同一个文档中创建指向该锚的链接：
   <a href="#tips">有用的提示</a>

也可以在其他页面中创建指向该锚的链接：
<a href="http://www.w3school.com.cn/html/html_links.aspx#tips">有用的提示</a>
21.src和href有什么区别？
<script src ="js.js"></script>
<link href="common.css" rel="stylesheet"/>

Src是引入，href是引用。
22.Cell spacing 增加单元格之间的距离
Eg：
<table border="1" cellspacing="40">

23.Cell padding 创建单元格内容与边框间的空白
Eg：
<table border="1" cellpadding="40">
    
24.无序列表
<ul>
<li>Coffee</li>
<li>Milk</li>
</ul>

25.有序标签
<ol>
<li>Coffee</li>
<li>Milk</li>
</ol>
26.自定义标签
<dl>
   <dt>计算机</dt>
   <dd>用来计算的仪器 ... ...</dd>
   <dt>显示器</dt>
   <dd>以视觉方式显示信息的装置 ... ...</dd>
</dl>



