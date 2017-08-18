<!DOCTYPE html>
<html lang="en">
<head>
	<meta charset="UTF-8">
	<title>Document</title>
	<style>
	* {
		padding: 0;
		margin: 0;
	}
	.container { 
  width: 200px;
  height: 260px;
  position: relative;
  perspective: 800px;
} 
   #card {
   	width: 100%;
   	height: 100%;
   	position: absolute;
   	transform-style: preserve-3d;
   	transition: transform 1s;
   }  
   #card figure {
   	display: block;
   	position: absolute;
   	width: 100%;
   	height: 100%;
   	backface-visibility: hidden;

   } 
   #card .front {
  background: red;
}
#card .back {
  background: blue;
  transform: rotateY( 180deg );
} 
#card { transform-origin: right center; }  
#card:hover {
  transform: translateX( -100% ) rotateY( -180deg );
  /*transform: translateX( 100% ) ;*/
}    

	</style>
</head>
<body>
<section class="container">
  <div id="card">
    <figure class="front ">1</figure>
    <figure class="back ">2</figure>
  </div>

</section>
	
</body>
</html>

这是今天学的卡片翻转的小demo。今天主要去学习CSS3的动画效果。首先要在父元素上使用perspective属性，其中.container的perspective效果只对直接后代元素起作用，在这个例子中是#card。为了让#card的后代元素也继承父元素的perspective效果，并且是在同一个3D空间中，可以在#card元素上使用transform-style: preserve-3d属性。如果没有设置3D transform-style，卡片的表面将是扁平的，也不会有卡片的翻转效果。也知道了默认情况下中心点transform-origin是位于水平和垂直的中间（50 % 50% 或 center center），有时候需要设置它来改变翻转的中心点。