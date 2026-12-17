# Ex.06 Complex Problem: Restaurant Website
## Date:15/12/2026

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
home.html
<html>
<head>
    <title>WORLD OF TASTE - Home</title>
    <link rel="stylesheet" href="home.css">
</head>
<body>

    <header>
        <h1><i>WORLD OF TASTE</i></h1>
        <p><i>Fresh Food, Great Taste</i></p>
        <br>
        <a href="home.html">Home</a>
        <a href="menu.html">Menu</a>
        <a href="admin.html">Admin</a>
        <a href="contact.html">Contact</a>
    </header>

    <div class="box">
        <h2><i>Welcome to WORLD OF TASTE</i></h2>
        <p><i>We serve fresh, delicious, and homemade food every day.</i></p>
        <p><i>Our chefs use only the finest ingredients to create mouth-watering dishes that will leave you wanting more.</i></p>
        <p><i>Visit us with your family and friends for a wonderful taste experience of the world.</i></p>
    </div>

    <div class="box">
        <h2>Our Timings</h2>
        <h3>Monday to Friday</h3>
        <p>10:00 AM - 10:00 PM</p>
        <h3>Saturday and Sunday</h3>
        <p>9:00 AM - 11:00 PM</p>
    </div>

    <footer>
        <p>A Ashik Basha(26018692)&copy;</p>
    </footer>

</body>
</html>

home.css
body {
    margin: 0;
    padding: 0;
    background-color: lightgray;
    color: black;
    text-align: center;
}

header {
    background-color: black;
    color: white;
    padding: 25px;
    text-align: center;
}

header h1 {
    font-size: 34px;
    letter-spacing: 2px;
    margin: 10px;
}

header a {
    color: white;
    text-decoration: none;
    font-weight: bold;
    padding: 10px;
    margin: 5px;
}

.box {
    background-color: white;
    margin: 25px;
    padding: 25px;
    border-radius: 10px;
    text-align: center;
}

h2 {
    color: black;   
    font-size: 26px;
}

h3 {
    color: blue;
    font-size: 18px;
}

p {
    font-size: 16px;
}

footer {

    width:100%;
    bottom: 0;
    left: 0;
    background-color: black;    
    color: white;
    padding: 15px;
    font-size: 14px;
    text-align: center;
}

menu.html
<html>
<head>
    <title>WORLD OF TASTE - Menu</title>
    <link rel="stylesheet" href="menu.css">
</head>
<body>

    <header>
        <h1>Our Menu</h1>
        <p>Choose your favorite taste food</p>
        <br>
        <a href="home.html">Home</a>
        <a href="menu.html">Menu</a>
        <a href="admin.html">Admin</a>
        <a href="contact.html">Contact</a>
    </header>

    <div class="menu-box">

        <div class="box">
            <div class="pic1"></div>
            <h2>dosa</h2>
            <h3>Rs. 120</h3>
            <p><i>Hot and nice fresh crespy.</i></p>
        </div>

        <div class="box">
            <div class="pic2"></div>
            <h2>Paneer Tikka</h2>
            <h3>Rs. 220</h3>
            <p><i>Grilled cottage cheese with mild spices.</i></p>
        </div>

        <div class="box">
            <div class="pic3"></div>
            <h2>Mutton Biryani</h2>
            <h3>Rs. 250</h3>
            <p><i>Basmati rice cooked with fresh mutton.</i></p>
        </div>

        <div class="box">
            <div class="pic4"></div>
            <h2>Gulab Jamun</h2>
            <h3>Rs. 90</h3>
            <p><i>Warm sweet dumplings in sugar syrup.</i></p>
        </div>

    </div>

    <footer>
        <p>A ASHIK BASHA(26018692)&copy;</p>
    </footer>

</body>
</html>

menu.css
body {
    margin: 0;
    padding: 0;
    background-color: gray;
    color: black;
    text-align: center;
}

header {
    background-color: black;
    color: white;
    padding: 25px;
    text-align: center;
}

header h1 {
    font-size: 34px;
    letter-spacing: 2px;
    margin: 10px;
}

header a {
    color: white;
    text-decoration: none;
    font-weight: bold;
    padding: 10px;
    margin: 5px;
}

.menu-box {
    display: flex;
    justify-content: center;
    flex-wrap: wrap;
    padding: 20px;
}

.box {
    background-color: white;
    width: 240px;
    margin: 15px;
    padding: 20px;
    border-radius: 10px;
    text-align: center;
}

.pic1 {
    width: 240px;
    height: 160px;
    background-image: url("dosa.jpg");
    background-size: cover;
    background-position: center;
    border-radius: 10px;
}

.pic2 {
    width: 240px;
    height: 160px;
    background-image: url("paneer tikka.jpg");
    background-size: cover;
    background-position: center;
    border-radius: 10px;
}

.pic3 {
    width: 240px;
    height: 160px;
    background-image: url("mutton biryani.png");
    background-size: cover;
    background-position: center;
    border-radius: 10px;
}

.pic4 {
    width: 240px;
    height: 160px;
    background-image: url("gulab jamun.png");
    background-size: cover;
    background-position: center;
    border-radius: 10px;
}

h2 {
    color: blue;
    font-size: 22px;
}

h3 {
    color: black;
    font-size: 18px;
}

p {
    font-size: 15px;
}

footer {
    position: fixed;
    width:100%;
    bottom: 0;
    left: 0;
    width: 100%;
    background-color:  black;
    color: white;
    padding: 15px;
    font-size: 14px;
    text-align: center;
}

admin.html
<html>
<head>
    <title>WORLD OF TASTE - Admin</title>
    <link rel="stylesheet" href="admin.css">
</head>
<body>

    <header>
        <h1>Administration</h1>
        <p>Meet Our Management Team</p>
        <br>
        <a href="home.html">Home</a>
        <a href="menu.html">Menu</a>
        <a href="admin.html">Admin</a>
        <a href="contact.html">Contact</a>
    </header>

    <div class="admin-box">

        <div class="box">
            <div class="pic1"></div>
            <h2>A Ashik Basha</h2>
            <h3><i>Founder and CEO</i></h3>
            <p><i>Leads the restaurant vision and quality.</i></p>
        </div>

        <div class="box">
            <div class="pic2"></div>
            <h2>chief</h2>
            <h3><i>Head Chef</i></h3>
            <p><i>Creates recipes and manages the kitchen.</i></p>
        </div>

        <div class="box">
            <div class="pic3"></div>
            <h2>schin chan</h2>
            <h3><i>Restaurant Manager</i></h3>
            <p><i>Handles daily operations and guests.</i></p>
        </div>

        <div class="box">
            <div class="pic4"></div>
            <h2>hamen</h2>
            <h3><i>Service Manager</i></h3>
            <p><i>Supervises staff and dining service.</i></p>
        </div>

    </div>

    <footer>
        <p>A Ashik Basha(26018692)&copy;</p>
    </footer>

</body>
</html>

admin.css
body {
    margin: 0;
    padding: 0;
    padding-bottom: 70px;
    font-family: Arial, sans-serif;
    background-color: lightgray;
    color: black;
    text-align: center;
}

header {
    background-color: black;
    color: white;
    padding: 25px;
    text-align: center;
}

header h1 {
    font-size: 34px;
    letter-spacing: 2px;
    margin: 10px;
}

header a {
    color: white;
    text-decoration: none;
    font-weight: bold;
    padding: 10px;
    margin: 5px;
}

.admin-box {
    display: flex;
    justify-content: center;
    flex-wrap: wrap;
    padding: 20px;
}

.box {
    background-color: white;
    width: 240px;
    margin: 15px;
    padding: 20px;
    border-radius: 10px;
    text-align: center;
}

.pic1 {
    width: 240px;
    height: 400px;
    background-image: url("CEO.jpg");
    background-size: cover;
    background-position: center;
    border-radius: 10px;
}

.pic2 {
    width: 240px;
    height: 400px;
    background-image: url("chef.jpeg");
    background-size: cover;
    background-position: center;
    border-radius: 10px;
}

.pic3 {
    width: 240px;
    height: 400px;
    background-image: url("restaurant manager.jpeg");
    background-size: cover;
    background-position: center;
    border-radius: 10px;
}

.pic4 {
    width: 240px;
    height: 400px;
    background-image: url("service manager.jpeg");
    background-size: cover;
    background-position: center;
    border-radius: 10px;
}

h2 {
    color: blue;
    font-size: 22px;
}

h3 {
    color: gray;
    font-size: 18px;
}

p {
    font-size: 15px;
}

footer {
    position:fixed;
    width:100%;
    bottom: 0;
    left: 0;
    width: 100%;
    background-color: black;
    color: white;
    padding: 15px;
    font-size: 14px;
    text-align: center;
}

contact.html
<html>
<head>
    <title>WORLD OF TASTE - Contact</title>
    <link rel="stylesheet" href="contact.css">
</head>
<body>

    <header>
        <h1>Contact Us</h1>
        <p>We would love to hear from you</p>
        <br>
        <a href="home.html">Home</a>
        <a href="menu.html">Menu</a>
        <a href="admin.html">Admin</a>
        <a href="contact.html">Contact</a>
    </header>

    <div class="box">
        <h2><i>Our Address</i></h2>
        <p><i>123 Main Street, Anna Nagar, Chennai</i></p>

        <h2><i>Phone Number</i></h2>
        <p><b>+91 98999 45591</b></p>

        <h2><i>Email</i></h2>
        <p><i>worldoftaste@email.com</i></p>
    </div>

    <footer>
        <p>A Ashik basha(26018692)&copy;</p>
    </footer>

</body>
</html>

contact.css
body {
    margin: 0;
    padding: 0;
    background-color: lightgray;
    color: black;
    text-align: center;
}
header {
    background-color: black;
    color: white;
    padding: 25px;
    text-align: center;
}

header h1 {
    font-size: 34px;
    letter-spacing: 2px;
    margin: 10px;
}

header a {
    color: white;
    text-decoration: none;
    font-weight: bold;
    padding: 10px;
    margin: 5px;
}

.box {
    background-color: white;
    margin: 25px;
    padding: 25px;
    border-radius: 10px;
    text-align: center;
}

h2 {
    color: blue;
    font-size: 24px;
}

p {
    font-size: 16px;
}

footer {
    position:fixed;
    bottom: 0;
    left: 0;
    width:100%;
    background-color: black;
    color: white;
    padding: 15px;
    font-size: 14px;
    text-align: center;
}

```

## OUTPUT:
![alt text](<Screenshot 2026-12-14 181109.png>)
![alt text](<Screenshot 2026-12-14 181135.png>)
![alt text](<Screenshot 2026-12-14 183253.png>)
![alt text](<Screenshot 2026-12-14 182725.png>)

## RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
