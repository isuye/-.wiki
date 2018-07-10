/*  全局  */
*{
	box-sizing: border-box;
	margin:0;
}
body{
	width: 1200px;
	margin:0 auto;
}

/*  头部  */
header{
	background-color: black;
	width: 100%;
}
.allhead{
	
	
	color: white;
	width: 960px;
	height: 70px;
	margin:0 auto;
}
.logo{
	font-size: 30px;
	float: left;	
    line-height:70px; 
}

div.two{
	overflow:hidden;
	
	
}
p.two{
	float: right;
	margin-left:15px;
	text-decoration: underline;


}
/*  banner  */
.banner{
	background-color: #3ebb02;
}
.bannerall{
	height: 150px;
	width: 960px;
	margin:0 auto;
	display: flex;
	align-items:  flex-end ;
    justify-content:  flex-end ;
     list-style-type: none;
}
.bannerall li a {
	width:20px;
	height: 23px;
	border:1px solid black;
	margin:2px;
	text-align: center;
	background-color: #9cf986;
	list-style-type: none;
	display: inline-block;
    text-decoration: none;
}

.bannerall li a:focus, .bannerall li a:hover{
	background-color: white;
	height: 30px;
}

/*   主导航 */
.naviga{
	
	width: 960px;
	height: 65px;
	margin:0 auto;
	display: flex;	
    align-items:  flex-end ;
}
.nav{	
	
	list-style-type: none;
}
.naviga li a{
   display: inline-block;
   text-decoration: none;
   width: 80px;
   line-height: 3;
   background-color: grey;
   color: black;
   text-align: center;
   border: 1px solid black;
   border-radius: 10px;
  
}
.naviga li a:focus, .naviga li a:hover{
	background-color: white;
	
}

/*  内容区域  */
.artall{
	width: 960px;
	margin:0 auto;
	
}	
.artone {
	display: flex;
	flex: 1;
	align-items: center;
	justify-content: space-around;
}
.arttwo{
	display: flex;
	flex: 1;
	align-items: center;
	justify-content: space-around;
}
.artthree{
	display: flex;
	flex: 1;
	align-items: center;
	justify-content: space-around;
}
.art{
	border:1px solid grey;
	padding: 70px;
	margin: 5px;
	flex:1;
	text-align: center;
	
}
/*  底部  */

footer{
	background-color: grey;
	height: 70px;
	color: white;
	text-align: center;
	padding-top: 10px;
	margin-top: 10px;
}

