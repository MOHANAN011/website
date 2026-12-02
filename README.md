# Ex.05 Restaurant Website
# Date: 02-12-2026
# AIM:
To develop a static Restaurant website to display the food items and services provided by them.

# DESIGN STEPS:
## Step 1:
Requirement collection.

## Step 2:
Creating the layout using HTML and CSS.

## Step 3:
Updating the sample content.

## Step 4:
Choose the appropriate style and color scheme.

## Step 5:
Validate the layout in various browsers.

## Step 6:
Validate the HTML code.

## Step 7:
Publish the website in the given URL.

# PROGRAM:
"""

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Olive & Thyme | Restaurant</title>

    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>

    <link href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Playfair+Display:wght@600;700;800&display=swap"
          rel="stylesheet">

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            background-color: #f7f5ef;
            color: #283b32;
            font-family: "DM Sans", sans-serif;
        }

        a {
            color: inherit;
        }

        .container {
            width: 90%;
            max-width: 1250px;
            margin: auto;
        }

        /* Header */

        header {
            padding: 30px 0;
        }

        .header-content {
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 30px;
        }

        .logo {
            display: flex;
            align-items: center;
            gap: 12px;
            text-decoration: none;
        }

        .logo-icon {
            font-size: 42px;
            color: #426b51;
        }

        .logo-name {
            font-family: "Playfair Display", serif;
            font-size: 27px;
            font-weight: 800;
            letter-spacing: 3px;
            color: #365544;
        }

        nav {
            display: flex;
            align-items: center;
            gap: 35px;
        }

        nav a {
            text-decoration: none;
            font-size: 14px;
            font-weight: 600;
            transition: color 0.3s;
        }

        nav a:hover {
            color: #b17b42;
        }

        .nav-button {
            background-color: #365544;
            color: white;
            padding: 13px 22px;
            border-radius: 5px;
        }

        .nav-button:hover {
            background-color: #b17b42;
            color: white;
        }

        /* Hero section */

        .hero {
            position: relative;
            min-height: 390px;
            display: flex;
            align-items: center;
            overflow: hidden;
            border-radius: 15px;
            background-image:
                linear-gradient(
                    90deg,
                    rgba(20, 37, 28, 0.85),
                    rgba(20, 37, 28, 0.15)
                ),
                url("https://images.unsplash.com/photo-1473093295043-cdd812d0e601?auto=format&fit=crop&w=1600&q=85");

            background-size: cover;
            background-position: center;
        }

        .hero-content {
            padding: 55px;
            max-width: 700px;
            color: white;
        }

        .hero-label {
            display: inline-block;
            background-color: #d4a96c;
            color: #263c2e;
            padding: 8px 15px;
            border-radius: 3px;
            font-size: 12px;
            font-weight: 700;
            letter-spacing: 2px;
            margin-bottom: 20px;
        }

        .hero h1 {
            font-family: "Playfair Display", serif;
            font-size: clamp(36px, 5vw, 58px);
            line-height: 1.15;
            margin-bottom: 20px;
        }

        .hero p {
            font-size: 15px;
            line-height: 1.8;
            max-width: 530px;
            margin-bottom: 25px;
        }

        .hero-button {
            display: inline-block;
            background-color: #d4a96c;
            color: #263c2e;
            padding: 14px 25px;
            border-radius: 4px;
            text-decoration: none;
            font-weight: 700;
        }

        .hero-button:hover {
            background-color: white;
        }

        /* Information cards */

        .section-heading {
            text-align: center;
            margin: 55px 0 30px;
        }

        .section-heading span {
            color: #b17b42;
            text-transform: uppercase;
            letter-spacing: 3px;
            font-size: 12px;
            font-weight: 700;
        }

        .section-heading h2 {
            font-family: "Playfair Display", serif;
            font-size: 36px;
            margin-top: 10px;
        }

        .cards {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 25px;
        }

        .card {
            background-color: #ffffff;
            border-radius: 10px;
            overflow: hidden;
            border: 1px solid #e8e3d9;
            transition: transform 0.3s, box-shadow 0.3s;
        }

        .card:hover {
            transform: translateY(-5px);
            box-shadow: 0 12px 25px rgba(40, 59, 50, 0.10);
        }

        .card-image {
            width: 100%;
            height: 220px;
            object-fit: cover;
            display: block;
        }

        .card-content {
            padding: 25px;
        }

        .card h3 {
            font-family: "Playfair Display", serif;
            font-size: 24px;
            margin-bottom: 15px;
            color: #365544;
        }

        .card p {
            color: #666d65;
            font-size: 14px;
            line-height: 1.8;
            margin-bottom: 20px;
        }

        .card-link {
            display: inline-block;
            color: #a36e36;
            font-size: 14px;
            font-weight: 700;
            text-decoration: none;
            border-bottom: 1px solid #a36e36;
            padding-bottom: 3px;
        }

        .card-link:hover {
            color: #365544;
            border-color: #365544;
        }

        /* Opening hours */

        .hours {
            list-style: none;
            margin: 10px 0 20px;
        }

        .hours li {
            display: flex;
            justify-content: space-between;
            gap: 10px;
            padding: 10px 0;
            border-bottom: 1px solid #e8e3d9;
            font-size: 13px;
        }

        .hours li span:last-child {
            font-weight: 700;
            color: #365544;
        }

        .hours .closed {
            color: #a36e36;
        }

        /* Footer */

        footer {
            margin-top: 65px;
            background-color: #283b32;
            color: #f7f5ef;
            padding: 30px 0;
        }

        .footer-content {
            display: flex;
            justify-content: space-between;
            align-items: center;
            gap: 20px;
            flex-wrap: wrap;
        }

        .footer-content p {
            font-size: 13px;
            line-height: 1.8;
            color: #d7ded8;
        }

        .footer-links {
            display: flex;
            gap: 20px;
        }

        .footer-links a {
            text-decoration: none;
            font-size: 13px;
            color: #d7ded8;
        }

        .footer-links a:hover {
            color: #d4a96c;
        }

        /* Responsive design */

        @media (max-width: 900px) {
            .cards {
                grid-template-columns: repeat(2, 1fr);
            }

            .header-content {
                flex-direction: column;
            }

            nav {
                flex-wrap: wrap;
                justify-content: center;
                gap: 20px;
            }
        }

        @media (max-width: 600px) {
            .container {
                width: 92%;
            }

            .logo-name {
                font-size: 23px;
            }

            nav {
                gap: 15px;
            }

            nav a {
                font-size: 12px;
            }

            .hero {
                min-height: 430px;
                background-position: center;
            }

            .hero-content {
                padding: 25px;
            }

            .hero p {
                font-size: 13px;
            }

            .cards {
                grid-template-columns: 1fr;
            }

            .section-heading h2 {
                font-size: 29px;
            }

            .footer-content {
                flex-direction: column;
                align-items: flex-start;
            }
        }
    </style>
</head>

<body>

    <!-- Header -->
    <header>
        <div class="container header-content">

            <a href="#home" class="logo">
                <span class="logo-icon">🍃</span>
                <span class="logo-name">OLIVE & THYME</span>
            </a>

            <nav>
                <a href="#home">Home</a>
                <a href="#menu">Our Menu</a>
                <a href="#about">About Us</a>
                <a href="#hours">Contact</a>
                <a href="#booking" class="nav-button">Book a Table</a>
            </nav>

        </div>
    </header>

    <!-- Hero Banner -->
    <main class="container" id="home">

        <section class="hero">

            <div class="hero-content">

                <span class="hero-label">FRESH FLAVOURS, EVERY DAY</span>

                <h1>
                    A Taste of<br>
                    Something Special
                </h1>

                <p>
                    Discover delicious food, fresh ingredients, and
                    unforgettable moments at Olive & Thyme.
                    Your favourite table is waiting for you.
                </p>

                <a href="#menu" class="hero-button">
                    Explore Our Menu
                </a>

            </div>

        </section>

        <!-- Cards Section -->
        <section id="about">

            <div class="section-heading">
                <span>Discover Olive & Thyme</span>
                <h2>Good Food, Good Moments</h2>
            </div>

            <div class="cards">

                <!-- Card 1 -->
                <article class="card" id="menu">

                    <img
                        class="card-image"
                        src="https://images.unsplash.com/photo-1547592180-85f173990554?auto=format&fit=crop&w=900&q=80"
                        alt="Fresh and colourful restaurant salad"
                    >

                    <div class="card-content">

                        <h3>Fresh From Our Kitchen</h3>

                        <p>
                            Enjoy a wonderful selection of freshly prepared
                            dishes made with seasonal ingredients.
                            From colourful salads to delicious main courses,
                            every meal is made with care.
                        </p>

                        <a href="#booking" class="card-link">
                            Discover Our Menu →
                        </a>

                    </div>

                </article>

                <!-- Card 2 -->
                <article class="card" id="booking">

                    <img
                        class="card-image"
                        src="https://images.unsplash.com/photo-1555939594-58d7cb561ad1?auto=format&fit=crop&w=900&q=80"
                        alt="Grilled food served fresh from the kitchen"
                    >

                    <div class="card-content">

                        <h3>Reserve Your Table</h3>

                        <p>
                            Make your next meal memorable.
                            Whether it is a family gathering, a casual lunch,
                            or a special celebration, we have the perfect
                            place for you.
                        </p>

                        <a href="mailto:reservations@oliveandthyme.example"
                           class="card-link">
                            Book Your Table →
                        </a>

                    </div>

                </article>

                <!-- Card 3 -->
                <article class="card" id="hours">

                    <img
                        class="card-image"
                        src="https://images.unsplash.com/photo-1556911220-e15b29be8c8f?auto=format&fit=crop&w=900&q=80"
                        alt="Warm and welcoming restaurant interior"
                    >

                    <div class="card-content">

                        <h3>Visit Our Restaurant</h3>

                        <p>
                            Step into a warm and welcoming space where
                            delicious food meets friendly service.
                            We look forward to making your visit special.
                        </p>

                        <ul class="hours">
                            <li>
                                <span>Monday – Friday</span>
                                <span>12 PM – 10 PM</span>
                            </li>

                            <li>
                                <span>Saturday</span>
                                <span>12 PM – 11 PM</span>
                            </li>

                            <li>
                                <span>Sunday</span>
                                <span>12 PM – 9 PM</span>
                            </li>
                        </ul>

                        <a href="mailto:hello@oliveandthyme.example"
                           class="card-link">
                            Contact Us →
                        </a>

                    </div>

                </article>

            </div>

        </section>

    </main>

    <!-- Footer -->
    <footer>
        <div class="container footer-content">

            <p>
                © 2026 Olive & Thyme Restaurant.<br>
                Fresh food. Wonderful moments.
            </p>

            <div class="footer-links">
                <a href="#home">Home</a>
                <a href="#menu">Menu</a>
                <a href="#booking">Reservations</a>
                <a href="#hours">Contact</a>
            </div>

        </div>
    </footer>

</body>
</html>

"""
# OUTPUT:
![alt text](<Screenshot 2026-12-02 232019.png>)

![alt text](<Screenshot 2026-12-02 232044.png>)
# RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
