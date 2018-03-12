<!doctype html>
<html>
<head>
<meta charset="utf-8">
<title>无标题文档</title>
<style>
div{ margin:100px auto; border:1px solid #ccc; width:600px; text-align:center; padding:30px;}
input{ width:500px; height:50px; font-size:50px; text-align:center; margin-bottom:20px; padding:30px; border-radius:10px}
button{ height:40px; width:60px;}
</style>
<script src="jquery-1.11.3.min.js"></script>
<script>
var names='鸡蛋炒饼,鸡蛋炒饭,肉炒饼,炸酱面,鸡蛋炒面,肉丝汤面,老干妈炒饭,西红柿鸡蛋凉面,尖椒肉丝凉面,西红柿鸡蛋汤面,扬州炒饭,肉炒面,手工素水饺,手工肉水饺,土豆丝盖饭（面）,西红柿鸡蛋盖饭（面）,麻辣豆腐盖饭（面）,尖椒土豆片盖饭（面）,尖椒豆皮盖饭（面）,洋葱炒鸡蛋盖饭（面）,蒜台炒鸡蛋盖饭（面）,黄瓜火腿盖饭（面）,尖椒鸡蛋盖饭（面）,尖椒肉丝盖饭（面）,青椒肉丝盖饭（面）,宫保鸡丁盖饭（面）,辣子鸡丁盖饭（面）,酸菜肉丝盖饭（面）,溜肉片盖饭（面）,孜然火腿盖饭（面）,蒜台炒肉盖饭（面）,油菜炒肉盖饭（面）,肉末烧茄子盖饭（面）,鱼香肉丝盖饭（面）,地三鲜盖饭（面）,木须肉盖饭（面）,韭菜鸡蛋盖饭（面）,回锅肉盖饭（面）,小炒肉盖饭（面）,孜然肉片盖饭（面）,红烧肉盖饭（面）,尖椒肥肠盖饭（面）';
var arr=names.split(',');

$(function(){
	var timer;
	
	$("button:first").click(function(){
		clearInterval(timer);
		timer=setInterval(function(){
			//抽随机数
			var num=parseInt(Math.random()*arr.length);
			$("input").val(arr[num]);
		},20);
	});
	
	$('button:last').click(function(){
		clearInterval(timer)
	});

});





</script>
</head>

<body>
<div>
	<h2>今天该吃什么？</h2>
	<input type="text" readonly value="点菜">
    <br>
	<button type="button">开始</button>
	<button type="button">停</button>

</div>
</body>
</html>
