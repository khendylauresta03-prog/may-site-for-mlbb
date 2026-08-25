<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>KHEN CURT MLBB ROLE  | Mobile Legends</title>

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: Arial, sans-serif;
        }

        body {
            background: #050b18;
            color: white;
        }

        /* NAVBAR */
        nav {
            height: 75px;
            background: rgba(3, 10, 25, 0.95);
            display: flex;
            align-items: center;
            justify-content: space-between;
            padding: 0 8%;
            position: fixed;
            width: 100%;
            top: 0;
            z-index: 100;
            border-bottom: 1px solid #168cff;
        }

        nav h2 {
            color: #4db8ff;
            letter-spacing: 2px;
        }

        nav a {
            color: white;
            text-decoration: none;
            margin-left: 30px;
            transition: 0.3s;
        }

        nav a:hover {
            color: #42baff;
        }

        /* HERO */
        .hero {
            min-height: 100vh;
            display: flex;
            align-items: center;
            padding: 100px 8% 50px;
            background:
                linear-gradient(
                    90deg,
                    rgba(2, 8, 20, 0.95),
                    rgba(2, 8, 20, 0.55),
                    rgba(2, 8, 20, 0.8)
                ),
                url("https://images.unsplash.com/photo-1542751371-adc38448a05e")
                center/cover;
        }

        .hero-content {
            max-width: 600px;
        }

        .hero h1 {
            font-size: 70px;
            color: #42baff;
            text-shadow: 0 0 20px #168cff;
            margin-bottom: 15px;
        }

        .hero h2 {
            font-size: 30px;
            margin-bottom: 20px;
        }

        .hero p {
            font-size: 18px;
            line-height: 1.7;
            color: #d5e7ff;
            margin-bottom: 30px;
        }

        .btn {
            display: inline-block;
            padding: 14px 30px;
            margin-right: 10px;
            border-radius: 6px;
            text-decoration: none;
            font-weight: bold;
            color: white;
            background: #087ee8;
            border: 1px solid #42baff;
            transition: 0.3s;
        }

        .btn:hover {
            background: #42baff;
            color: #031020;
            box-shadow: 0 0 20px #168cff;
        }

        .btn2 {
            background: transparent;
        }

        /* ABOUT */
        .about {
            padding: 90px 8%;
            text-align: center;
            background: #081226;
        }

        .about h2 {
            font-size: 40px;
            color: #42baff;
            margin-bottom: 20px;
        }

        .about p {
            max-width: 750px;
            margin: auto;
            color: #c8d8ed;
            line-height: 1.8;
            font-size: 17px;
        }

        /* CARDS */
        .cards-section {
            padding: 80px 8%;
            background: #050b18;
        }

        .cards-section h2 {
            text-align: center;
            font-size: 40px;
            color: #42baff;
            margin-bottom: 50px;
        }

        .cards {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 25px;
        }

        .card {
            background: linear-gradient(145deg, #0c1d38, #071020);
            border: 1px solid #174b7d;
            border-radius: 15px;
            padding: 35px;
            text-align: center;
            transition: 0.3s;
        }

        .card:hover {
            transform: translateY(-10px);
            border-color: #42baff;
            box-shadow: 0 0 25px rgba(66,186,255,0.3);
        }

        .card .icon {
            font-size: 50px;
            margin-bottom: 20px;
        }

        .card h3 {
            color: #42baff;
            margin-bottom: 15px;
        }

        .card p {
            color: #b8c9dd;
            line-height: 1.6;
        }

        /* FOOTER */
        footer {
            text-align: center;
            padding: 30px;
            background: #020712;
            border-top: 1px solid #174b7d;
            color: #9db1c9;
        }

        footer span {
            color: #42baff;
        }

        /* MOBILE */
        @media (max-width: 800px) {

            nav {
                padding: 0 5%;
            }

            nav h2 {
                font-size: 18px;
            }

            nav a {
                margin-left: 10px;
                font-size: 13px;
            }

            .hero {
                text-align: center;
                justify-content: center;
            }

            .hero h1 {
                font-size: 50px;
            }

            .hero h2 {
                font-size: 24px;
            }

            .cards {
                grid-template-columns: 1fr;
            }
        }
    </style>
</head>

<body>

    <!-- NAVIGATION -->
    <nav>
        <h2>⚔ KHENDY CURT</h2>

        <div>
            <a href="#home">Home</a>
            <a href="#about">About</a>
            <a href="#heroes">Heroes</a>
        </div>
    </nav>


    <!-- HERO -->
    <section class="hero" id="home">

        <div class="hero-content">

            <h1>KHENDY CURT</h1>

            <h2>Mobile Legends: Bang Bang</h2>

            <p>
                Welcome to Khendy Curt! A gaming-inspired website
                dedicated to the exciting world of Mobile Legends.
                Choose your hero, build your strategy, and enter
                the Land of Dawn.
            </p>

            <a href="#heroes" class="btn">
                ENTER NOW
            </a>

            <a href="#about" class="btn btn2">
                LEARN MORE
            </a>

        </div>

    </section>


    <!-- ABOUT -->
    <section class="about" id="about">

        <h2>ABOUT KHENDY CURT</h2>

        <p>
            KHENDY CURT is a personal Mobile Legends themed website.
            It features a dark gaming design, glowing effects,
            hero information, and a simple layout that works on
            both computers and mobile phones.
        </p>

    </section>


    <!-- HEROES -->
    <section class="cards-section" id="heroes">

        <h2>HERO ROLES</h2>

        <div class="cards">

            <div class="card">
                <div class="icon">⚔️</div>
                <h3>Fighter</h3>
                <p>
                    Strong heroes that can fight enemies up close
                    and deal heavy damage.
                </p>
            </div>

            <div class="card">
                <div class="icon">🏹</div>
                <h3>Marksman</h3>
                <p>
                    Long-range heroes that deal powerful physical
                    damage during battles.
                </p>
            </div>

            <div class="card">
                <div class="icon">🔮</div>
                <h3>Mage</h3>
                <p>
                    Heroes that use powerful magical abilities
                    to control the battlefield.
                </p>
            </div>

        </div>

    </section>


    <!-- FOOTER -->
    <footer>

        <p>
            © 2026 <span>KHENDY CURT</span> |
            Mobile Legends Fan Website
        </p>

    </footer>

</body>
</html># may-site-for-mlbb
