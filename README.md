# Ex.05 Complex Problem: Restaurant Website

## AIM:

To develop a static Restaurant website to display the food items and services provided by them.

## DESIGN STEPS:

Step 1:
Requirement collection.

Step 2:
Creating the layout using HTML and CSS.

Step 3:
Updating the sample content.

Step 4:
Choose the appropriate style and color scheme.

Step 5:
Validate the layout in various browsers.

Step 6:
Validate the HTML code.

Step 7:
Publish the website in Localhost.

## PROGRAM:
```
index.html

<!DOCTYPE html>
<html>
<head>
    <title>Spice Garden Restaurant</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <header>
        <h1>SPICE GARDEN</h1>
        <p>Authentic Taste, Amazing Experience</p>
    </header>

    <nav>
        <a href="index.html">Home</a>
        <a href="menu.html">Menu</a>
        <a href="administration.html">Administration</a>
        <a href="contact.html">Contact Us</a>
    </nav>

    <section class="banner">
        <h2>Welcome to Spice Garden</h2>
        <p>Enjoy Delicious Food With Your Family</p>
        <a href="menu.html" class="btn">Explore Our Menu</a>
    </section>

    <section class="about">
        <h2>About Our Restaurant</h2>
        <p>
            Welcome to Spice Garden Restaurant.
            We serve delicious and fresh food
            prepared with love and care.
            Enjoy our traditional flavours
            and wonderful dining experience.
        </p>
    </section>

    <footer>
        <p>Designed by PRAVEEN KUMAR M(26018091)</p>
        <p>© 2026 Spice Garden Restaurant</p>
    </footer>

</body>
</html>

#menu.html

<!DOCTYPE html>
<html>
<head>
    <title>Our Menu - Spice Garden</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <header>
        <h1>SPICE GARDEN</h1>
        <p>Our Delicious Food Menu</p>
    </header>

    <nav>
        <a href="index.html">Home</a>
        <a href="menu.html">Menu</a>
        <a href="administration.html">Administration</a>
        <a href="contact.html">Contact Us</a>
    </nav>

    <section class="about">
        <h2>Our Food Menu</h2>
        <p>Fresh, tasty and delicious food for everyone!</p>
    </section>

    <section class="menu-container">

        <div class="food-card">
            <img src="https://images.unsplash.com/photo-1565557623262-b51c2513a641?w=500" alt="Chicken Biryani">
            <h3>Chicken Biryani</h3>
            <p>₹220</p>
        </div>

        <div class="food-card">
            <img src="https://images.unsplash.com/photo-1589302168068-964664d93dc0?w=500" alt="Mutton Biryani">
            <h3>Mutton Biryani</h3>
            <p>₹280</p>
        </div>

        <div class="food-card">
            <img src="https://images.unsplash.com/photo-1603894584373-5ac82b2ae398?w=500" alt="Butter Chicken">
            <h3>Butter Chicken</h3>
            <p>₹250</p>
        </div>

        <div class="food-card">
            <img src="https://images.unsplash.com/photo-1601050690597-df0568f70950?w=500" alt="Samosa">
            <h3>Samosa</h3>
            <p>₹40</p>
        </div>

        <div class="food-card">
            <img src="https://images.unsplash.com/photo-1567188040759-fb8a883dc6d8?w=500" alt="Paneer Curry">
            <h3>Paneer Curry</h3>
            <p>₹180</p>
        </div>

        <div class="food-card">
            <img src="https://images.unsplash.com/photo-1540189549336-e6e99c3679fe?w=500" alt="Vegetable Salad">
            <h3>Vegetable Salad</h3>
            <p>₹120</p>
        </div>

        <div class="food-card">
            <img src="https://images.unsplash.com/photo-1571091718767-18b5b1457add?w=500" alt="Burger">
            <h3>Veg Burger</h3>
            <p>₹100</p>
        </div>

        <div class="food-card">
            <img src="https://images.unsplash.com/photo-1565299624946-b28f40a0ae38?w=500" alt="Pizza">
            <h3>Pizza</h3>
            <p>₹200</p>
        </div>

        <div class="food-card">
            <img src="https://images.unsplash.com/photo-1569718212165-3a8278d5f624?w=500" alt="Noodles">
            <h3>Veg Noodles</h3>
            <p>₹150</p>
        </div>

        <div class="food-card">
            <img src="https://images.unsplash.com/photo-1559847844-5315695dadae?w=500" alt="Dosa">
            <h3>Masala Dosa</h3>
            <p>₹90</p>
        </div>

        <div class="food-card">
            <img src="https://images.unsplash.com/photo-1574071318508-1cdbab80d002?w=500" alt="Pasta">
            <h3>White Sauce Pasta</h3>
            <p>₹170</p>
        </div>

        <div class="food-card">
            <img src="https://images.unsplash.com/photo-1563805042-7684c019e1cb?w=500" alt="Ice Cream">
            <h3>Ice Cream</h3>
            <p>₹80</p>
        </div>

    </section>

    <footer>
        <p>Designed by PRAVEEN KUMAR M</p>
        <p>© 2026 Spice Garden Restaurant</p>
    </footer>

</body>
</html>

#Administration.html

<!DOCTYPE html>
<html>
<head>
    <title>Administration - Spice Garden</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <header>
        <h1>SPICE GARDEN</h1>
        <p>Meet Our Administration Team</p>
    </header>

    <nav>
        <a href="index.html">Home</a>
        <a href="menu.html">Menu</a>
        <a href="administration.html">Administration</a>
        <a href="contact.html">Contact Us</a>
    </nav>

    <section class="about">
        <h2>Our Management Team</h2>
        <p>Meet the people behind our restaurant's success.</p>
    </section>

    <section class="team-container">

        <div class="team-card">
            <img src="https://randomuser.me/api/portraits/men/32.jpg" alt="Restaurant Manager">
            <h3>Arun Kumar</h3>
            <p>Restaurant Manager</p>
        </div>

        <div class="team-card">
            <img src="https://randomuser.me/api/portraits/women/44.jpg" alt="Assistant Manager">
            <h3>Priya</h3>
            <p>Assistant Manager</p>
        </div>

        <div class="team-card">
            <img src="https://randomuser.me/api/portraits/men/45.jpg" alt="Head Chef">
            <h3>Rahul</h3>
            <p>Head Chef</p>
        </div>

        <div class="team-card">
            <img src="https://randomuser.me/api/portraits/women/68.jpg" alt="Accountant">
            <h3>Divya</h3>
            <p>Accountant</p>
        </div>

        <div class="team-card">
            <img src="https://randomuser.me/api/portraits/men/75.jpg" alt="Supervisor">
            <h3>Karthik</h3>
            <p>Supervisor</p>
        </div>

        <div class="team-card">
            <img src="https://randomuser.me/api/portraits/women/65.jpg" alt="Customer Relations Officer">
            <h3>Meena</h3>
            <p>Customer Relations Officer</p>
        </div>

    </section>

    <footer>
        <p>Designed by PRAVEEN KUMAR M</p>
        <p>© 2026 Spice Garden Restaurant</p>
    </footer>

</body>
</html>

#Contact.html
<!DOCTYPE html>
<html>
<head>
    <title>Contact Us - Spice Garden</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <header>
        <h1>SPICE GARDEN</h1>
        <p>We Would Love to Hear From You</p>
    </header>

    <nav>
        <a href="index.html">Home</a>
        <a href="menu.html">Menu</a>
        <a href="administration.html">Administration</a>
        <a href="contact.html">Contact Us</a>
    </nav>

    <section class="about">
        <h2>Contact Us</h2>
        <p>Feel free to contact us for any enquiries.</p>
    </section>

    <section class="contact-container">

        <div class="contact-card">
            <h3>Our Address</h3>
            <p>Spice Garden Restaurant</p>
            <p>Anna Nagar, Chennai, Tamil Nadu</p>
        </div>

        <div class="contact-card">
            <h3>Phone Number</h3>
            <p>+91 98765 43210</p>
        </div>

        <div class="contact-card">
            <h3>Email Address</h3>
            <p>spicegarden@example.com</p>
        </div>

        <div class="contact-card">
            <h3>Opening Hours</h3>
            <p>Monday - Sunday</p>
            <p>10:00 AM - 10:00 PM</p>
        </div>

    </section>

    <footer>
        <p>Designed by PRAVEEN KUMAR M</p>
        <p>© 2026 Spice Garden Restaurant</p>
    </footer>

</body>
</html>

#style.css

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: Arial, sans-serif;
    background-color: #fffaf0;
}

header {
    background-color: #174b35;
    color: white;
    text-align: center;
    padding: 25px;
}

nav {
    background-color: #263c2f;
    text-align: center;
    padding: 15px;
}

nav a {
    color: white;
    text-decoration: none;
    margin: 20px;
    font-size: 17px;
}

.banner {
    background: linear-gradient(
        rgba(0,0,0,0.5),
        rgba(0,0,0,0.5)
    ), url("https://images.unsplash.com/photo-1517248135467-4c7edcad34c4");
    background-size: cover;
    background-position: center;
    color: white;
    text-align: center;
    padding: 130px 20px;
}

.banner h2 {
    font-size: 40px;
    margin-bottom: 15px;
}

.banner p {
    font-size: 20px;
    margin-bottom: 25px;
}

.btn {
    background-color: #d6a34a;
    color: white;
    padding: 12px 25px;
    text-decoration: none;
    border-radius: 5px;
}

.about {
    text-align: center;
    padding: 50px;
}

.about h2 {
    color: #174b35;
    margin-bottom: 20px;
}

.about p {
    line-height: 1.8;
}

footer {
    background-color: #174b35;
    color: white;
    text-align: center;
    padding: 20px;
}
.menu-container {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 25px;
    padding: 30px 50px;
}

.food-card {
    background-color: white;
    text-align: center;
    padding: 15px;
    border-radius: 10px;
    box-shadow: 0 3px 10px rgba(0,0,0,0.15);
}

.food-card img {
    width: 100%;
    height: 200px;
    object-fit: cover;
    border-radius: 8px;
}

.food-card h3 {
    color: #174b35;
    margin: 12px;
}

.food-card p {
    color: #b8860b;
    font-weight: bold;
    font-size: 18px;
}

@media (max-width: 700px) {
    .menu-container {
        grid-template-columns: repeat(2, 1fr);
        padding: 20px;
    }
}
.team-container {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 25px;
    padding: 30px 50px;
}

.team-card {
    background-color: white;
    text-align: center;
    padding: 20px;
    border-radius: 10px;
    box-shadow: 0 3px 10px rgba(0,0,0,0.15);
}

.team-card img {
    width: 150px;
    height: 150px;
    border-radius: 50%;
    object-fit: cover;
}

.team-card h3 {
    color: #174b35;
    margin: 12px;
}

.team-card p {
    color: #b8860b;
    font-weight: bold;
}

@media (max-width: 700px) {
    .team-container {
        grid-template-columns: repeat(2, 1fr);
        padding: 20px;
    }
}
.contact-container {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 25px;
    padding: 30px 50px;
}

.contact-card {
    background-color: white;
    padding: 35px;
    text-align: center;
    border-radius: 10px;
    box-shadow: 0 3px 10px rgba(0,0,0,0.15);
}

.contact-card h3 {
    color: #174b35;
    margin-bottom: 15px;
}

.contact-card p {
    line-height: 1.8;
}

@media (max-width: 700px) {
    .contact-container {
        grid-template-columns: 1fr;
        padding: 20px;
    }

    nav a {
        display: inline-block;
        margin: 8px;
    }
}
```

## OUTPUT:
<img width="1635" height="902" alt="Screenshot 2026-12-18 105154" src="https://github.com/user-attachments/assets/b7d44a2d-b46a-41f7-83bb-d0f16c6e6466" />
<img width="1632" height="903" alt="Screenshot 2026-12-18 105339" src="https://github.com/user-attachments/assets/deed06b2-db45-46ae-ad23-0c5c439736ec" />
<img width="1642" height="826" alt="Screenshot 2026-12-18 105409" src="https://github.com/user-attachments/assets/4489588c-2bdd-4318-95a0-0e2f4b6b37e6" />
<img width="1637" height="897" alt="Screenshot 2026-12-18 105437" src="https://github.com/user-attachments/assets/4b170abd-602a-4724-9062-043252868d2d" />


## RESULT:
The program for designing static Restaurant website using HTML and CSS is completed successfully.
