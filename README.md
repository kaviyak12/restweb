# Ex.05 Complex Problem: Restaurant Website
## Date:

## AIM:
To develop a static Restaurant website to display the food items and services provided by them.

## DESIGN STEPS:

### Step 1:
Requirement collection.

### Step 2:
Creating the layout using HTML and CSS.

### Step 3:
Updating the sample content.

### Step 4:
Choose the appropriate style and color scheme.

### Step 5:
Validate the layout in various browsers.

### Step 6:
Validate the HTML code.

### Step 7:
Publish the website in Localhost.

## PROGRAM:
```
<!DOCTYPE html>
<html>
<head>
<title>Vaalai Restaurant</title>
<meta name="viewport" content="width=device-width, initial-scale=1">
<style>
body {
  margin: 0;
  font-family: Arial;
  background: #fff5e4;
  color: #234535;
}
header, footer {
  background: #234535;
  color: white;
  text-align: center;
  padding: 20px;
}
nav a {
  color: white;
  text-decoration: none;
  margin: 10px;
}
nav a:hover { color: gold; }
section { padding: 30px 7%; }

.banner {
  background: #f3d69b;
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 30px;
  border-radius: 12px;
}
.banner h2 {
  font-family: Georgia;
  font-size: 55px;
}
.plate {
  width: 40%;
  aspect-ratio: 1;
  background: #638344;
  border: 10px solid #bb9656;
  border-radius: 50%;
  display: grid;
  place-items: center;
}
.dosa {
  width: 82%;
  height: 28%;
  background: #dc962e;
  border-radius: 15% 40% 20% 10%;
  transform: rotate(-15deg);
}
.grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 15px;
}
.card {
  background: white;
  border: 1px solid #d8bb86;
  padding: 15px;
  text-align: center;
  border-radius: 8px;
}
.card img {
  width: 100%;
  height: 150px;
  object-fit: cover;
}
@media(max-width:650px) {
  .grid { grid-template-columns: repeat(2, 1fr); }
  .banner { flex-direction: column; }
  .plate { width: 75%; }
}
</style>
</head>
<body>

<header>
  <h1>Vaalai Restaurant</h1>
  <nav>
    <a href="#home">Home</a>
    <a href="#menu">Menu</a>
    <a href="#admin">Administration</a>
    <a href="#contact">Contact Us</a>
  </nav>
</header>

<section id="home">
  <div class="banner">
    <div>
      <h2>Welcome to Vaalai</h2>
      <p>Enjoy fresh and traditional South Indian food.</p>
    </div>
    <div class="plate">
      <div class="dosa"></div>
    </div>
  </div>
  <h2>Our Restaurant</h2>
  <p>We serve tasty meals made with fresh ingredients.</p>
</section>

<section id="menu">
  <h2>Menu</h2>
  <div class="grid">
    <div class="card">Masala Dosa<br>₹90</div>
    <div class="card">Idli<br>₹50</div>
    <div class="card">Pongal<br>₹80</div>
    <div class="card">Vada<br>₹60</div>
    <div class="card">Uthappam<br>₹95</div>
    <div class="card">Rava Dosa<br>₹100</div>
    <div class="card">Meals<br>₹140</div>
    <div class="card">Lemon Rice<br>₹85</div>
    <div class="card">Curd Rice<br>₹75</div>
    <div class="card">Biryani<br>₹160</div>
    <div class="card">Kesari<br>₹55</div>
    <div class="card">Coffee<br>₹40</div>
  </div>
</section>

<section id="admin">
  <h2>Administration</h2>
  <div class="grid">
    <div class="card">
      <img src="https://i.pravatar.cc/300?img=47" alt="Portrait">
      <h3>Meera</h3>Manager
    </div>
    <div class="card">
      <img src="https://i.pravatar.cc/300?img=12" alt="Portrait">
      <h3>Arun</h3>Chef
    </div>
    <div class="card">
      <img src="https://i.pravatar.cc/300?img=44" alt="Portrait">
      <h3>Divya</h3>Assistant Manager
    </div>
    <div class="card">
      <img src="https://i.pravatar.cc/300?img=33" alt="Portrait">
      <h3>Vijay</h3>Sous Chef
    </div>
    <div class="card">
      <img src="https://i.pravatar.cc/300?img=45" alt="Portrait">
      <h3>Nila</h3>Guest Relations
    </div>
    <div class="card">
      <img src="https://i.pravatar.cc/300?img=13" alt="Portrait">
      <h3>Karthik</h3>Supervisor
    </div>
  </div>
</section>

<section id="contact">
  <h2>Contact Us</h2>
  <p>12 Temple Road, Chennai, Tamil Nadu</p>
  <p>Phone: +91 44 0000 0000</p>
  <p>Email: hello@vaalai.example</p>
</section>

<footer>Designed by Kaviya K</footer>
</body>
</html>
```


## OUTPUT:
<img width="1100" height="720" alt="image" src="https://github.com/user-attachments/assets/f8988b42-1a67-4982-a263-3f9c7379f72d" />



## RESULT:
The program for designing static Restaurant website using HTML and CSS is completed successfully.
