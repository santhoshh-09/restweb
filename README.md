# Ex.07 Restaurant Website
## Date:08.12.26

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
Publish the website in the given URL.

## PROGRAM:
~~~ index.html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Crave Station | Home</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <header>
        <div class="logo">CRAVE <span>STATION</span></div>
        <nav>
            <a href="index.html" class="active">Home</a>
            <a href="products.html">Products</a>
            <a href="contact.html">Contact</a>
        </nav>
    </header>

    <section class="hero">
        <div class="hero-content">
            <p class="tagline">WELCOME TO CRAVE STATION</p>
            <h1>Good Food.<br><span>Great Moments.</span></h1>
            <p>Fresh flavours, delicious meals and unforgettable tastes. Your favourite food destination is here!</p>
            <a href="products.html" class="btn">Explore Our Menu</a>
        </div>
    </section>

    <section class="section">
        <h2>Why Choose <span>Us?</span></h2>
        <p class="section-desc">We make every meal special with quality ingredients and amazing flavours.</p>

        <div class="features">
            <div class="feature-card">
                <div class="feature-icon">🍔</div>
                <h3>Fresh Food</h3>
                <p>Every dish is prepared fresh with carefully selected ingredients.</p>
            </div>

            <div class="feature-card">
                <div class="feature-icon">⭐</div>
                <h3>Great Taste</h3>
                <p>Enjoy delicious food made to satisfy your cravings.</p>
            </div>

            <div class="feature-card">
                <div class="feature-icon">🚀</div>
                <h3>Quick Service</h3>
                <p>We make sure your favourite food reaches you without delay.</p>
            </div>
        </div>
    </section>

    <section class="special">
        <div>
            <p class="tagline">MADE WITH LOVE</p>
            <h2>Every Bite is a <span>Delight!</span></h2>
            <p>From tasty burgers to cheesy pizzas, discover food that makes you come back for more.</p>
            <a href="products.html" class="btn">View Products</a>
        </div>

        <img src="https://images.unsplash.com/photo-1568901346375-23c9450c58cd?w=700" alt="Delicious burger">
    </section>

    <footer>
        <h3>CRAVE <span>STATION</span></h3>
        <p>Good Food. Great Moments.</p>
        <p class="copyright">© 2026 Crave Station. All Rights Reserved.</p>
    </footer>

</body>
</html>

products.html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Crave Station | Products</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <header>
        <div class="logo">CRAVE <span>STATION</span></div>
        <nav>
            <a href="index.html">Home</a>
            <a href="products.html" class="active">Products</a>
            <a href="contact.html">Contact</a>
        </nav>
    </header>

    <section class="page-banner">
        <p class="tagline">TASTY FOOD, HAPPY MOOD</p>
        <h1>Our <span>Products</span></h1>
        <p>Explore our delicious range of customer favourites.</p>
    </section>

    <section class="section">
        <h2>Our <span>Menu</span></h2>
        <p class="section-desc">Freshly prepared and full of flavour.</p>

        <div class="food-grid">

            <div class="food-card">
                <img src="https://images.unsplash.com/photo-1568901346375-23c9450c58cd?w=600" alt="Classic Burger">
                <div class="food-info">
                    <h3>Classic Burger</h3>
                    <p>Juicy burger with fresh vegetables and special sauce.</p>
                    <h4>₹149</h4>
                </div>
            </div>

            <div class="food-card">
                <img src="https://images.unsplash.com/photo-1579751626657-72bc17010498?w=600" alt="Cheese Pizza">
                <div class="food-info">
                    <h3>Cheese Pizza</h3>
                    <p>Delicious pizza topped with cheese and fresh toppings.</p>
                    <h4>₹249</h4>
                </div>
            </div>

            <div class="food-card">
                <img src="https://images.unsplash.com/photo-1569718212165-3a8278d5f624?w=600" alt="Noodles">
                <div class="food-info">
                    <h3>Veg Noodles</h3>
                    <p>Hot and tasty noodles tossed with fresh vegetables.</p>
                    <h4>₹129</h4>
                </div>
            </div>

            <div class="food-card">
                <img src="https://images.unsplash.com/photo-1601050690597-df0568f70950?w=600" alt="Samosa">
                <div class="food-info">
                    <h3>Crispy Samosa</h3>
                    <p>Golden crispy snack with a delicious filling.</p>
                    <h4>₹49</h4>
                </div>
            </div>

            <div class="food-card">
                <img src="https://images.unsplash.com/photo-1574071318508-1cdbab80d002?w=600" alt="Veg Supreme Pizza">
                <div class="food-info">
                    <h3>Veg Supreme Pizza</h3>
                    <p>A flavourful pizza loaded with fresh toppings.</p>
                    <h4>₹279</h4>
                </div>
            </div>

            <div class="food-card">
                <img src="https://images.unsplash.com/photo-1572490122747-3968b75cc699?w=600" alt="Chocolate Milkshake">
                <div class="food-info">
                    <h3>Chocolate Milkshake</h3>
                    <p>Rich and creamy chocolate drink.</p>
                    <h4>₹99</h4>
                </div>
            </div>

        </div>
    </section>

    <footer>
        <h3>CRAVE <span>STATION</span></h3>
        <p>Good Food. Great Moments.</p>
        <p class="copyright">© 2026 Crave Station. All Rights Reserved.</p>
    </footer>

</body>
</html>

contact.html

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Crave Station | Contact</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <header>
        <div class="logo">CRAVE <span>STATION</span></div>
        <nav>
            <a href="index.html">Home</a>
            <a href="products.html">Products</a>
            <a href="contact.html" class="active">Contact</a>
        </nav>
    </header>

    <section class="page-banner">
        <p class="tagline">WE WOULD LOVE TO HEAR FROM YOU</p>
        <h1>Contact <span>Us</span></h1>
        <p>Have a question? Get in touch with our team.</p>
    </section>

    <section class="contact-section">

        <div class="contact-info">
            <h2>Get In <span>Touch</span></h2>
            <p>Visit us or contact us for more information. We are always happy to serve you!</p>

            <div class="info-item">
                <div class="info-icon">📍</div>
                <div>
                    <h3>Our Address</h3>
                    <p>Avadi, Chennai, Tamil Nadu</p>
                </div>
            </div>

            <div class="info-item">
                <div class="info-icon">📞</div>
                <div>
                    <h3>Phone Number</h3>
                    <p>+91 98765 43210</p>
                </div>
            </div>

            <div class="info-item">
                <div class="info-icon">✉️</div>
                <div>
                    <h3>Email Address</h3>
                    <p>cravestation@example.com</p>
                </div>
            </div>

            <div class="info-item">
                <div class="info-icon">🕒</div>
                <div>
                    <h3>Opening Hours</h3>
                    <p>Monday - Sunday: 10 AM - 10 PM</p>
                </div>
            </div>
        </div>

        <div class="contact-box">
            <h2>Visit <span>Crave Station</span></h2>
            <p>Good food is always waiting for you!</p>
            <img src="https://images.unsplash.com/photo-1517248135467-4c7edcad34c4?w=700" alt="Restaurant interior">
            <a href="products.html" class="btn">Explore Our Menu</a>
        </div>

    </section>

    <footer>
        <h3>CRAVE <span>STATION</span></h3>
        <p>Good Food. Great Moments.</p>
        <p class="copyright">© 2026 Crave Station. All Rights Reserved.</p>
    </footer>

</body>
</html>

style.css
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: Arial, sans-serif;
    background-color: #fffaf2;
    color: #222;
}

/* HEADER */

header {
    background-color: #171717;
    color: white;
    padding: 20px 8%;
    display: flex;
    justify-content: space-between;
    align-items: center;
}

.logo {
    font-size: 25px;
    font-weight: bold;
    letter-spacing: 1px;
}

.logo span,
footer span {
    color: #ff8c32;
}

nav {
    display: flex;
    gap: 30px;
}

nav a {
    color: white;
    text-decoration: none;
    font-size: 16px;
    transition: 0.3s;
}

nav a:hover,
nav a.active {
    color: #ff8c32;
}

/* HOME HERO */

.hero {
    min-height: 500px;
    background: linear-gradient(90deg, rgba(0,0,0,0.85), rgba(0,0,0,0.35)),
    url("https://images.unsplash.com/photo-1555939594-58d7cb561ad1?w=1400") center/cover;
    display: flex;
    align-items: center;
    padding: 60px 10%;
    color: white;
}

.hero-content {
    max-width: 550px;
}

.tagline {
    color: #ff8c32;
    font-size: 14px;
    font-weight: bold;
    letter-spacing: 2px;
    margin-bottom: 15px;
}

.hero h1 {
    font-size: 55px;
    line-height: 1.15;
    margin-bottom: 20px;
}

.hero h1 span,
.section h2 span,
.special h2 span,
.page-banner h1 span,
.contact-info h2 span,
.contact-box h2 span {
    color: #ff8c32;
}

.hero-content > p:not(.tagline) {
    font-size: 17px;
    line-height: 1.7;
    margin-bottom: 30px;
    color: #eee;
}

.btn {
    display: inline-block;
    background-color: #ff8c32;
    color: #171717;
    padding: 13px 25px;
    border-radius: 5px;
    text-decoration: none;
    font-weight: bold;
    transition: 0.3s;
}

.btn:hover {
    background-color: #e8751d;
    transform: translateY(-2px);
}

/* GENERAL SECTIONS */

.section {
    padding: 65px 8%;
    text-align: center;
}

.section h2 {
    font-size: 32px;
    margin-bottom: 12px;
}

.section-desc {
    color: #666;
    margin-bottom: 35px;
    line-height: 1.6;
}

/* FEATURES */

.features {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 25px;
    margin-top: 35px;
}

.feature-card {
    background: white;
    padding: 30px 22px;
    border-radius: 10px;
    box-shadow: 0 4px 15px rgba(0,0,0,0.07);
    transition: 0.3s;
}

.feature-card:hover,
.food-card:hover {
    transform: translateY(-6px);
}

.feature-icon {
    font-size: 38px;
    margin-bottom: 15px;
}

.feature-card h3 {
    margin-bottom: 12px;
    font-size: 20px;
}

.feature-card p {
    color: #666;
    line-height: 1.6;
}

/* SPECIAL SECTION */

.special {
    background-color: #211f1c;
    color: white;
    padding: 60px 10%;
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 40px;
}

.special div {
    max-width: 500px;
}

.special h2 {
    font-size: 34px;
    margin-bottom: 18px;
}

.special p:not(.tagline) {
    color: #ddd;
    line-height: 1.7;
    margin-bottom: 25px;
}

.special img {
    width: 42%;
    height: 270px;
    object-fit: cover;
    border-radius: 12px;
}

/* INNER PAGE BANNER */

.page-banner {
    background-color: #211f1c;
    color: white;
    text-align: center;
    padding: 65px 20px;
}

.page-banner h1 {
    font-size: 42px;
    margin-bottom: 12px;
}

.page-banner p:last-child {
    color: #ddd;
}

/* PRODUCTS */

.food-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 28px;
    margin-top: 35px;
}

.food-card {
    background: white;
    border-radius: 10px;
    overflow: hidden;
    text-align: left;
    box-shadow: 0 4px 15px rgba(0,0,0,0.08);
    transition: 0.3s;
}

.food-card img {
    width: 100%;
    height: 210px;
    object-fit: cover;
}

.food-info {
    padding: 20px;
}

.food-info h3 {
    font-size: 20px;
    margin-bottom: 10px;
}

.food-info p {
    color: #666;
    line-height: 1.5;
    min-height: 48px;
    font-size: 14px;
}

.food-info h4 {
    color: #f07824;
    font-size: 21px;
    margin-top: 15px;
}

/* CONTACT */

.contact-section {
    padding: 65px 9%;
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 50px;
    align-items: center;
}

.contact-info h2,
.contact-box h2 {
    font-size: 30px;
    margin-bottom: 15px;
}

.contact-info > p,
.contact-box > p {
    color: #666;
    line-height: 1.7;
    margin-bottom: 25px;
}

.info-item {
    display: flex;
    align-items: center;
    gap: 18px;
    margin: 25px 0;
}

.info-icon {
    background-color: #ffead8;
    padding: 13px;
    border-radius: 8px;
    font-size: 22px;
}

.info-item h3 {
    margin-bottom: 6px;
    font-size: 17px;
}

.info-item p {
    color: #666;
    font-size: 14px;
}

.contact-box {
    background: white;
    padding: 25px;
    border-radius: 12px;
    box-shadow: 0 4px 18px rgba(0,0,0,0.08);
}

.contact-box img {
    width: 100%;
    height: 230px;
    object-fit: cover;
    border-radius: 8px;
    margin-bottom: 20px;
}

/* FOOTER */

footer {
    background-color: #171717;
    color: white;
    text-align: center;
    padding: 30px 15px;
}

footer h3 {
    font-size: 23px;
    margin-bottom: 10px;
}

footer p {
    color: #ccc;
    font-size: 14px;
}

footer .copyright {
    margin-top: 18px;
    color: #888;
}

/* RESPONSIVE DESIGN */

@media (max-width: 768px) {

    header {
        flex-direction: column;
        gap: 18px;
    }

    nav {
        gap: 18px;
    }

    .hero {
        min-height: 430px;
        padding: 45px 7%;
    }

    .hero h1 {
        font-size: 40px;
    }

    .features,
    .food-grid {
        grid-template-columns: repeat(2, 1fr);
    }

    .special {
        flex-direction: column;
        align-items: flex-start;
    }

    .special img {
        width: 100%;
    }

    .contact-section {
        grid-template-columns: 1fr;
    }
}

@media (max-width: 480px) {

    .features,
    .food-grid {
        grid-template-columns: 1fr;
    }

    .logo {
        font-size: 22px;
    }

    nav a {
        font-size: 14px;
    }

    .hero h1 {
        font-size: 34px;
    }

    .page-banner h1 {
        font-size: 34px;
    }
}
~~~

## OUTPUT:
![alt text](<Screenshot 2026-12-09 120156.png>)
![alt text](<Screenshot 2026-12-09 120234.png>)
![alt text](<Screenshot 2026-12-09 120314.png>)
## RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
