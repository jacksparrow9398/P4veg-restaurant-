# P4veg-restaurant-<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>PS4 Pure Veg Restaurant</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:Arial, sans-serif;
}

body{
    background:#111;
    color:white;
}

header{
    background:#000;
    padding:15px 50px;
    display:flex;
    justify-content:space-between;
    align-items:center;
    position:sticky;
    top:0;
    z-index:1000;
}

.logo{
    color:#ff0000;
    font-size:28px;
    font-weight:bold;
}

nav a{
    color:white;
    text-decoration:none;
    margin-left:20px;
    transition:.3s;
}

nav a:hover{
    color:#ff0000;
}

.hero{
    height:100vh;
    background:url('https://images.unsplash.com/photo-1546833999-b9f581a1996d?auto=format&fit=crop&w=1500&q=80');
    background-size:cover;
    background-position:center;
    display:flex;
    justify-content:center;
    align-items:center;
    text-align:center;
}

.hero-content{
    background:rgba(0,0,0,0.7);
    padding:40px;
    border-radius:15px;
}

.hero h1{
    font-size:60px;
    color:#ff0000;
}

.hero p{
    margin-top:15px;
    font-size:22px;
}

.btn{
    display:inline-block;
    margin-top:20px;
    padding:12px 25px;
    background:#ff0000;
    color:white;
    text-decoration:none;
    border-radius:8px;
}

section{
    padding:70px 10%;
}

.section-title{
    text-align:center;
    font-size:40px;
    color:#ff0000;
    margin-bottom:40px;
}

.about{
    text-align:center;
    line-height:1.8;
}

.menu-grid{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
    gap:25px;
}

.card{
    background:#1c1c1c;
    border-radius:12px;
    overflow:hidden;
    transition:.3s;
}

.card:hover{
    transform:translateY(-8px);
}

.card img{
    width:100%;
    height:220px;
    object-fit:cover;
}

.card-content{
    padding:20px;
}

.card h3{
    color:#ff0000;
    margin-bottom:10px;
}

.gallery{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
    gap:15px;
}

.gallery img{
    width:100%;
    height:250px;
    object-fit:cover;
    border-radius:10px;
}

.review{
    background:#1a1a1a;
    padding:20px;
    margin:15px 0;
    border-left:5px solid red;
}

.order-form{
    max-width:600px;
    margin:auto;
}

.order-form input,
.order-form select,
.order-form textarea{
    width:100%;
    padding:12px;
    margin:10px 0;
    border:none;
    border-radius:6px;
}

.order-form button{
    width:100%;
    padding:12px;
    background:red;
    color:white;
    border:none;
    border-radius:6px;
    cursor:pointer;
}

.contact{
    text-align:center;
    line-height:2;
}

footer{
    text-align:center;
    background:black;
    padding:20px;
    margin-top:30px;
}

@media(max-width:768px){
.hero h1{
font-size:40px;
}
}
</style>
</head>
<body>

<header>
<div class="logo">PS4 Pure Veg</div>

<nav>
<a href="#about">About</a>
<a href="#menu">Menu</a>
<a href="#gallery">Gallery</a>
<a href="#reviews">Reviews</a>
<a href="#order">Order</a>
<a href="#contact">Contact</a>
</nav>
</header>

<section class="hero">
<div class="hero-content">
<h1>PS4 Pure Veg Restaurant</h1>
<p>Pure Taste • Traditional Sweets • Delicious Snacks</p>
<a href="#order" class="btn">Order Online</a>
</div>
</section>

<section id="about">
<h2 class="section-title">About Us</h2>

<div class="about">
<p>
Welcome to PS4 Pure Veg Restaurant.
We serve authentic vegetarian meals, traditional sweets,
and crispy snacks prepared using fresh ingredients and
traditional recipes.
</p>
</div>
</section>

<section id="menu">
<h2 class="section-title">Popular Menu</h2>

<div class="menu-grid">

<div class="card">
<img src="https://images.unsplash.com/photo-1589302168068-964664d93dc0">
<div class="card-content">
<h3>South Indian Thali</h3>
<p>₹180</p>
</div>
</div>

<div class="card">
<img src="https://images.unsplash.com/photo-1630383249896-424e482df921">
<div class="card-content">
<h3>Masala Dosa</h3>
<p>₹90</p>
</div>
</div>

<div class="card">
<img src="https://images.unsplash.com/photo-1601050690597-df0568f70950">
<div class="card-content">
<h3>Gulab Jamun</h3>
<p>₹60</p>
</div>
</div>

<div class="card">
<img src="https://images.unsplash.com/photo-1626500155537-93690c24099e">
<div class="card-content">
<h3>Samosa</h3>
<p>₹25</p>
</div>
</div>

</div>
</section>

<section id="gallery">
<h2 class="section-title">Food Gallery</h2>

<div class="gallery">
<img src="https://images.unsplash.com/photo-1589301760014-d929f3979dbc">
<img src="https://images.unsplash.com/photo-1585937421612-70a008356fbe">
<img src="https://images.unsplash.com/photo-1606491956689-2ea866880c84">
<img src="https://images.unsplash.com/photo-1631452180519-c014fe946bc7">
</div>
</section>

<section id="reviews">
<h2 class="section-title">Customer Reviews</h2>

<div class="review">
★★★★★ Best vegetarian restaurant. Amazing taste!
</div>

<div class="review">
★★★★★ Traditional sweets are excellent.
</div>

<div class="review">
★★★★★ Perfect place for family dining.
</div>

</section>

<section id="order">
<h2 class="section-title">Online Ordering</h2>

<form class="order-form">

<input type="text" placeholder="Customer Name" required>

<input type="tel" placeholder="Phone Number" required>

<select>
<option>Select Item</option>
<option>South Indian Thali</option>
<option>Masala Dosa</option>
<option>Gulab Jamun</option>
<option>Samosa</option>
</select>

<textarea rows="5" placeholder="Delivery Address"></textarea>

<button type="submit">Place Order</button>

</form>
</section>

<section id="contact">
<h2 class="section-title">Contact Us</h2>

<div class="contact">
<p>📍 PS4 Pure Veg Restaurant</p>
<p>📞 +91 XXXXX XXXXX</p>
<p>📧 info@ps4restaurant.com</p>
<p>🕒 Open Daily: 7:00 AM - 10:00 PM</p>
</div>

</section>

<footer>
© 2026 PS4 Pure Veg Restaurant. All Rights Reserved.
</footer>

</body>
</html>
