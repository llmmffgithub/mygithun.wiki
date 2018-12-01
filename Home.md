


课 程 实 验 报 告

专 业 年 级    16级         信管    
课 程 名 称  网站设计与WEB开发    
指 导 教 师     王           欢      
学 生 姓 名      李      茂      芳  
学       号    20160107000732       
实 验 日 期     2018.11. 5             
实 验 地 点    笃行楼A栋501        
实 验 成 绩                          
file:///D:/%E6%96%B0%E5%BB%BA%E6%96%87%E4%BB%B6%E5%A4%B9/My%20TiddlyWiki.html
https://v.qq.com/x/page/o0712oisqwq.html

教务处制
2018年11月04日
实验项目
名称	实验二     
实验
目的及要求	目的：
1.熟悉网页布局的原理
2.熟悉基于table的布局方法
3.熟悉基于div+css的布局方法
进一步熟悉dreamweaver工具的使用
要求：
1.提供步骤三中的页面浏览效果截图
2.提供步骤三的所完成页面的html源代码
3.提供步骤三中所创建的外部样式表文件的源代码
4.提供步骤四完成页面的浏览效果截图及源代码


实验
内容	1.利用table完成简单的两栏式布局
2.利用div+css完成简单的两栏式布局
3.利用div+css完成简单的三栏式布局
4.  还原示范页面







实验步骤	

步骤一：运行截图


步骤一：代码

<title>步骤一</title>
</head>

<body>
<table align="center" width="900px" height="700" border="0" cellspacing="3" cellpadding="0">
  <tr>
    <td colspan="2" bgcolor="#00FFFF">&nbsp;</td>
  </tr>
  <tr>
    <td bgcolor="#9900CC" width="650px">&nbsp;</td>
    <td bgcolor="#999999" width="247px">&nbsp;</td>
  </tr>
  <tr>
    <td colspan="2" bgcolor="#00FFFF">&nbsp;</td>
  </tr>
</table




步骤二：


1.打开dreamweaver，新建一页面
2.对页面进行一些基本设置，如标题，页面边距等等
3.【插入】>【div标签】，弹出如下对话框，输入ID名，如图


4.打开【新建CSS规则】>选择器类型【ID】>选择规则定义【新建样式表文件】>【确定】>【文件名】>【确定】>【背景】选择好背景颜色>【方框】选择好模块高度和宽度等>【确定】。
如图：









步骤三 利用div+css 完成如下三栏式布局
源代码：
<html xmlns="http://www.w3.org/1999/xhtml">
<head>
<meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
<title>实验二</title>
<link href="shiyaner.css" rel="stylesheet" type="text/css" />
</head>
<body>
<div id="a">&nbsp;</div>
<div id="b">&nbsp;</div>
<div id="c">&nbsp;</div>
<div id="d">&nbsp;</div>
<div id="e">&nbsp;</div>
</body>
</html>
CSS代码如下：
@charset "utf-8";
#a {
	background-color: #0F0;
	margin: 3px;
	height: 121px;
	width: 900px;
}
#b {
	background-color: #FF0;
	margin: 3px;
	float: left;
	height: 300px;
	width:350px;
}
#c {
	background-color: #3FF;
	float:left;
	margin: 3px;
	height: 300px;
	width: 297px;
}
#d {
	background-color: #9FF;
	margin: 3px;
	float: left;
	height: 300px;
	width: 247px;
}
#e {
	background-color: #636;
	margin: 3px;
	clear: both;
	height: 142px;
	width: 900px;
}
结果：





步骤四 制作简单的页面
页面截图：


源代码：
<html xmlns="http://www.w3.org/1999/xhtml">
<head>
<meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
<title>实验二</title>

<style type="text/css">
#box1{
	float:left;
	width:512px;
	height:310px;
	border:1px solid #c8d4e2;
	}
.m{
	font-size:14px;
	font-weight:500;
	color:#004499;
	margin:4px 4px;
}
#one {
	background-color: #CCC;
	width: 512px;
	border:1px solid #c8d4e2;
}
.la {
	background-color: #e9edf6;
	float: left;
	height: 30px;
	width:308px;
	border:1px solid #c8d4e2; 
}
a{
	font-size:12px; text-decoration:none;
	}
a:link{
	color:#004499;
	}
.lb {
	background-color: #e9edf6;
	float: right;
	height: 30px;
	width: 200px;
	border:1px solid #c8d4e2;
}
#lc {
	background-color: #fff;
	clear: both;
	float: left;
	width:311px;
	border-bottom:1px solid #c8d4e2;
	border-right:1px solid #c8d4e2;
}
.p{	
	font-size:14px;
	font-weight:700;
	color:#004499;
}
.u{
	font-size:14px;
	}
#ld {
	background-color: #FFF;
	float:left;
	clear:right;
	width: 198px;
	margin:1px;
}
#ld img{
	padding:6px;
	margin:10px 10px;
	}
#lf {
	background-color: #FFF;
	clear: both;
	float: left;
	width: 310px;
	border-bottom:1px solid #c8d4e2;
	border-right:1px solid #c8d4e2;
}
#le {
	background-color: #FFF;
	clear: right;
	float: left;
	width: 200px;
}
#le img{
	padding:6px;
	margin:10px 10px;
}

#lg {
	background-color: #FFF;
	clear: both;
	float: left;
	width: 310px;
	height:30px;
	color:#5e6e8f;
	font-size:12px;
	border-right:1px solid #c8d4e2;
}
#box2 {
	background-color: #FFF;
	float: left;
	width: 302px;
	height:310px;
	margin-left:15px;
	border:1px solid #c8d4e2;
}
#ra {
	background-color: #E9EDF6;
	height: 30px;
	width: 302px;
	font-size:14px;
	color:#5e6e8f;
}
#nav4{
	width:302;
	height:25;
	margin:10px 10px;
	font-size:12px;
	color:#5e6e8f;
	}
#rc {
	background-color: #066;
	width: 302px;
}
.rtu {
	background-color: #fff;
	float: left;
	height: 85px;
	width: 80px;
	margin-top:5px;
	margin-right:5px;
	margin-left:25px;
}
.rtu img{
	margin-top:8px;
	margin-left:8px;
	margin-right:8px;
	margin-bottom:3px;
	}
.rtu1 {
	background-color: #fff;
	margin: 5px;
	float: left;
	height: 85px;
	width: 80px;
}
.rtu1 img{
	margin-top:8px;
	margin-left:8px;
	margin-right:8px;
	margin-bottom:3px;
}
.rtu2 {
	background-color: #fff;
	margin: 5px;
	float: left;
	height: 85px;
	width: 80px;
}
.rtu2 img{
	margin-top:8px;
	margin-left:8px;
	margin-right:8px;
	margin-bottom:3px;
}
#rd {
	background-color: #fff;
	clear: both;
	float: left;
	width: 150px;
}
#re {
	background-color: #fff;
	clear: right;
	float: left;
	width: 150px;
}
</style>
</head>

<body>
<div id="box1">
<div id="one">
  <div class="la"><span class="p">购物</span></div>
  <div class="lb"><span class="m">品牌正品每周团购低至2折</span></div>
</div>

<div id="lc">
  <ul class="u">
  <span class="p">当季必备军式女风衣 排扣立领修身128包邮</span>
  <li><a href="#">【活动】skii神仙水88元换购 6款美妆明星低至29</a></li>
  <li><a href="#">【团购】俏皮葫芦形施华洛晶钻 首饰组199包邮</a></li>
  <li><a href="#">【人气】超酷海陆空冬装特价 限时一周399-50</a></li>
  <li><a href="#">【限量】韩国777镀金限量新品 个人美容礼盒79</a></li>
  </ul>
  </div>
  
  <div id="ld">
  <img src="1.png" /><br />
  <a href="#">&nbsp; &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;施华洛晶钻4件套礼盒¥199</a>
  </div>
  
<div id="lf">
  <ul class="u">
  <li><a href="#">【独家】英伦棒球衫当季潮爆 日本进口晶钻表75折</a></li>
  <li><a href="#">【限定】秋冬美妆套装5折起 飞利浦亚都小家电节</a></li>
  <li><a href="#">【热卖】DG超闪女表新品5折 esprit冬装3折起</a></li>
  <li><a href="#">【特惠】原装进口超Q创意品 乐扣收纳锅具10元起</a></li>
  </ul>
  </div>
  
  <div id="le"><img src="2.png![](http://www.360doc.com/content/17/0629/14/40371466_667467553.shtml)"  /><br />
   <a href="#">&nbsp; &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;国际大牌明星品换购¥29起</a>
  </div>
  
  <div id="lg"> <a href="#">&nbsp; &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;奢华频道 精品团购 限时特卖 人气品牌 飞利浦</a></div>
  </div>
  
<div id="box2">
  <div id="ra"><span class="p">旅游</span></div>
  <div id="nav4">&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp;
  <a href="#">免签旅行</a>&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;
  <a href="#">特色活动</a>&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;
  <a href="#">商务服务</a>&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;
  <a href="#">旅行社区</a>
  </div>
  
  <div id="rc">
    <div class="rtu"><img src="3.png"  /><br /> <a href="#">仲秋爱尔兰</a></div>
    <div class="rtu1"><img src="4.png" /><br /> <a href="#">马代超值优惠</a></div>
    <div class="rtu2"><img src="5.png" /><br /> <a href="#">出国不用签证</a></div>
</div>
    
<div id="rd">
  <ul class="u">
  <span class="p">超级优惠</span>
  <li><a href="#">9千元马代童话之岛</a></li>
  <li><a href="#">总统度假岛屿你也有</a></li>
  <li><a href="#">6千巴厘七日自由行</a></li>
  <li><a href="#">塞班岛直飞5千起</a></li>
  <li><a href="#">8千天堂岛激情生活具10元起</a></li>
  </ul>
   </div>
   
  <div id="re">
  <ul class="u">
  <span class="p">精品战略</span>
  <li><a href="#">隐身胜地狄娃岛</a></li>
  <li><a href="#">埃及的历险与浪漫</a></li>
  <li><a href="#">冰河世纪南极大探险</a></li>
  <li><a href="#">1万体验奢华海龟岛</a></li>
  <li><a href="#">奢华民丹岛7千元起</a></li>
  </ul>
  </div>
   
</body>
</html>




实验环境	
Windows10


实验结果与
分析	
 结果：可以通过浏览器访问出所创建的网页。
file:///C:/Users/Administrator/Desktop/table.html
分析：
首先，通过此次试验，创建网站的确有难度，但只要肯下功夫，想学的更多，就不会再觉得难；但相比于之前所做的实验，这次的难度有了一定程度的提升。
其次是对Dreamweaver先关工具更为熟悉，如CSS、DIV等工具的使用，这样便利于下次的实践操作，提升自己的动手操作能力。
再次是这次的实验结果浏览起来时更加地美观、视觉冲击感强，我想这也是我日后学习的方向，向更加精美的方向去学习网页制作，严格要求自己。
最后在Dreamweaver的使用过程中难免会遇到一些问题，但问题本身并不可怕，可怕的是我们没有改正问题的决心。所以在遇到问题时要及时改正，向老师请教、向同学请教或者从网上找学习资源。

教师评语	




https://github.com/llmmffgithub/mygithun.wiki.git



![](http://www.360doc.com/content/17/0629/14/40371466_667467553.shtml)