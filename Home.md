Welcome to the new-file wiki!
<!DOCTYPE html>
<html>
<head>
    <title>Netflix - Single Page Website</title>
    <style>
        /* CSS styles go here */
        body {
            font-family: Arial, sans-serif;
            margin: 0;
            padding: 0;
            background-color: #000;
            color: #fff;
        }

        .header {
            padding: 20px;
            background-color: #000;
        }

        .logo {
            color: #e50914;
            font-size: 24px;
            font-weight: bold;
        }

        .navigation {
            display: flex;
            justify-content: flex-end;
            margin-top: 20px;
        }

        .navigation a {
            margin: 0 10px;
            color: #fff;
            text-decoration: none;
        }

        .hero {
            background-image: url('https://example.com/hero-image.jpg');
            background-size: cover;
            height: 600px;
        }

        .hero-content {
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            height: 100%;
            padding: 20px;
            text-align: center;
        }

        .hero-title {
            font-size: 48px;
            margin-bottom: 20px;
        }

        .hero-description {
            font-size: 24px;
            margin-bottom: 40px;
        }

        .cta-button {
            padding: 10px 20px;
            background-color: #e50914;
            color: #fff;
            font-size: 24px;
            border: none;
            border-radius: 4px;
            cursor: pointer;
        }

        .cta-button:hover {
            background-color: #ff3e51;
        }

        .footer {
            padding: 20px;
            background-color: #000;
            text-align: center;
        }

        .footer-text {
            font-size: 16px;
        }
    </style>
</head>
<body>
    <header class="header">
        <div class="logo">Netflix</div>
        <nav class="navigation">
            <a href="#">Home</a>
            <a href="#">TV Shows</a>
            <a href="#">Movies</a>
            <a href="#">My List</a>
        </nav>
    </header>

    <section class="hero">
        <div class="hero-content">
            <h1 class="hero-title">Unlimited movies, TV shows, and more.</h1>
            <p class="hero-description">Watch anywhere. Cancel anytime.</p>
            <button class="cta-button">Get Started</button>
        </div>
    </section>

    <footer class="footer">
        <p class="footer-text">&copy; 2023 Netflix. All rights reserved.</p>
    </footer>
</body>
</html>