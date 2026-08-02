# Web_Ex-3
<!DOCTYPE html>
<html>

<head>

<meta charset="UTF-8">

<meta name="viewport" content="width=device-width, initial-scale=1.0">

<style>

*{
margin:0;
padding:0;
box-sizing:border-box;
}

body{
font-family:Arial;
background-color:lightyellow;
line-height:1.6;
}

/* Header */

header{
background-color:lightpink;
color:black;
text-align:center;
padding:20px;
}

header img{
width:80px;
height:80px;
border-radius: 50%;
}

/* Navigation */

nav{
background:lightblue;
}

nav ul{
display:flex;
justify-content:center;
list-style:none;
}

nav ul li{
padding:15px;
}

nav ul li a{
text-decoration:none;
color:black;
font-weight:bold;
}

nav ul li:hover{
background-color:pink;
}

/* Banner */

.banner img{
width:100%;
height:auto;
}

/* About */

.about{
padding:20px;
text-align:center;
}

/* Albums */

.albums{
display:flex;
gap:20px;
padding:20px;
justify-content:center;
flex-wrap:wrap;
}

.card{

background:white;

width:250px;

padding:15px;

text-align:center;

border-radius:10px;

box-shadow:0px 0px 5px gray;

}

.card img{

width:100%;

height:auto;

border-radius:10px;

}

button{

margin-top:10px;

padding:10px;

background:darkblue;

color:white;

border:none;

cursor:pointer;

}

button:hover{

background:lightpink;

}

/* Gallery */

.gallery{

display:flex;

justify-content:center;

gap:20px;

padding:20px;

flex-wrap:wrap;

}

.gallery img{

width:180px;

height:180px;

border-radius:10px;

}

/* Contact */

.contact{

padding:20px;

text-align:center;

}

/* Footer */

footer{

background:lightpink;

color:black;

text-align:center;

padding:15px;

}

/* Tablet */

@media screen and (max-width:992px){

.albums{

flex-wrap:wrap;

}

.card{

width:45%;

}

}

/* Mobile */

@media screen and (max-width:768px){

nav ul{

flex-direction:column;

text-align:center;

}

.albums{

flex-direction:column;

align-items:center;

}

.card{

width:90%;

}

.gallery{

flex-direction:column;

align-items:center;

}

button{

width:100%;

}

}

</style>
</head>

<body>
<header>

<img src="logo.jpg">

<h1>Melody Beats Music Band</h1>

<p>Feel the Rhythm...Enjoy the Music!</p>

</header>

<nav>

<ul>

<li><a href="#about">About</a></li>

<li><a href="#albums">Albums</a></li>

<li><a href="#gallery">Gallery</a></li>

<li><a href="#contact">Contact</a></li>

</ul>

</nav>

<div class="banner">

<img src="band.jpg">

</div>
<section class="about" id="about">

<h2>About Us</h2>

<p>

Melody Beats Music Band performs live concerts,

music festivals and cultural programs.

</p>

</section>
<section class="albums" id="albums">

<div class="card">

<img src="album.jpg">

<h3>Melody Album</h3>

<p>Pop Music Collection</p>

<button>Read More</button>

</div>

<div class="card">

<img src="guitar.webp">

<h3>Guitar Show</h3>

<p>Live Guitar Performance</p>

<button>Read More</button>

</div>

<div class="card">

<img src="drums.jpg">

<h3>Drum Beats</h3>

<p>Powerful Drum Performance</p>

<button>Read More</button>

</div>

</section>
<section class="gallery" id="gallery">

<img src="concert.jpg">

<img src="album.jpg">

<img src="guitar.webp">

<img src="drums.jpg">

</section>
<section class="contact" id="contact">

<h2>Contact Us</h2>

<p>Email : melodybeats@gmail.com</p>

<p>Phone : +91 9876543210</p>

</section>

<footer>

<h3>Melody Beats Music Band</h3>

<p>© 2026 Melody Beats Music Band</p>

</footer>

</body>

</html>

