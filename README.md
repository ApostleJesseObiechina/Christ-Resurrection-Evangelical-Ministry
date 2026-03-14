# Christ-Resurrection-Evangelical-Ministry
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Christ Resurrection Evangelical Ministry</title>
    <!-- Font Awesome 6 (free) for icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Roboto, system-ui, sans-serif;
        }

        body {
            background-color: #faf7f2;
            color: #2d2d2a;
            line-height: 1.6;
        }

        /* main container */
        .wrapper {
            max-width: 1200px;
            margin: 0 auto;
            padding: 20px 25px;
            background-color: white;
            box-shadow: 0 0 30px rgba(0,0,0,0.05);
        }

        /* header section with church name & apostle */
        .header {
            text-align: center;
            padding: 25px 10px 15px;
            border-bottom: 3px solid #b8860b;
            background: linear-gradient(145deg, #ffffff 0%, #fcf8f0 100%);
        }

        .church-name {
            font-size: 2.5rem;
            font-weight: 700;
            letter-spacing: 1px;
            color: #2c5f2d;       /* deep green – resurrection / life */
            text-transform: uppercase;
            word-spacing: 5px;
            text-shadow: 2px 2px 0 #e6d5b8;
        }

        .apostle-line {
            font-size: 1.6rem;
            font-weight: 400;
            color: #8b5a2b;
            margin-top: 8px;
            border-top: 1px dashed #d4af37;
            display: inline-block;
            padding: 12px 30px 0;
        }

        .apostle-line i {
            color: #b76e2e;
            margin: 0 10px;
            font-size: 1.4rem;
        }

        .set-man {
            font-weight: 600;
            background-color: #f0e3cc;
            padding: 5px 20px;
            border-radius: 40px;
            display: inline-block;
            margin-top: 12px;
            font-size: 1.3rem;
            color: #3a281b;
            border-left: 5px solid #b8860b;
        }

        /* venue row – prominent */
        .venue-card {
            background: #2d5e2c;   /* green base */
            color: white;
            padding: 18px 25px;
            border-radius: 60px 20px 20px 60px;
            margin: 30px 0 20px;
            display: flex;
            flex-wrap: wrap;
            align-items: center;
            justify-content: center;
            gap: 15px 30px;
            box-shadow: 0 8px 0 #1e3f1d;
            border: 2px solid #f3c26b;
        }

        .venue-card i {
            font-size: 2.2rem;
            color: #ffd966;
            filter: drop-shadow(2px 2px 0 #7b3f00);
        }

        .venue-text {
            font-size: 1.4rem;
            font-weight: 500;
            letter-spacing: 0.5px;
        }

        .venue-text strong {
            font-weight: 800;
            background: #ffb347;
            color: #1f3a1f;
            padding: 5px 18px;
            border-radius: 40px;
            margin-left: 12px;
            font-size: 1.5rem;
        }

        /* main grid: left schedule, right card */
        .content-grid {
            display: grid;
            grid-template-columns: 1fr 0.9fr;
            gap: 30px;
            margin: 35px 0 30px;
        }

        /* ----- schedule table styled ----- */
        .schedule-section {
            background: #fefcf7;
            border-radius: 30px;
            padding: 20px 20px 25px;
            box-shadow: 0 10px 20px rgba(0,40,0,0.08);
            border: 2px solid #e9dbbd;
        }

        .section-title {
            font-size: 2rem;
            font-weight: 700;
            color: #2c5f2d;
            border-left: 12px solid #d4a017;
            padding-left: 20px;
            margin-bottom: 25px;
            display: flex;
            align-items: center;
            gap: 12px;
        }

        .section-title i {
            color: #c57c1e;
            font-size: 2rem;
        }

        .day-list {
            list-style: none;
        }

        .day-item {
            display: flex;
            align-items: center;
            background: white;
            margin-bottom: 15px;
            border-radius: 50px;
            padding: 8px 20px 8px 8px;
            box-shadow: 0 4px 6px rgba(0,0,0,0.03);
            border: 1px solid #eedbba;
            transition: all 0.2s;
        }

        .day-item:hover {
            transform: scale(1.01);
            border-color: #b8860b;
            background: #fef9e6;
        }

        .day-badge {
            background: #1f4f1f;
            color: white;
            font-weight: 700;
            font-size: 1.4rem;
            width: 65px;
            height: 65px;
            display: flex;
            align-items: center;
            justify-content: center;
            border-radius: 50%;
            margin-right: 20px;
            box-shadow: 0 5px 0 #0a2f0a;
            border: 2px solid #f5c542;
            text-transform: uppercase;
        }

        .day-details {
            flex: 1;
            font-size: 1.2rem;
        }

        .day-name {
            font-weight: 700;
            color: #2c3e2c;
            font-size: 1.5rem;
            margin-right: 15px;
        }

        .activity-name {
            background: #f0e7d3;
            padding: 4px 16px;
            border-radius: 30px;
            font-weight: 600;
            color: #5a3e1f;
            display: inline-block;
            margin: 5px 0 3px;
        }

        .time {
            font-size: 1.2rem;
            font-weight: 600;
            color: #ac4f0e;
            display: inline-block;
            background: #ffefd2;
            padding: 3px 16px;
            border-radius: 30px;
            margin-left: 10px;
        }

        .time i {
            margin-right: 6px;
            color: #b1590e;
        }

        /* extra activities (wed, sat) special note */
        .extra-activity {
            background: #e3dac9;
            border-radius: 30px;
            padding: 10px 20px;
            margin-top: 10px;
            font-size: 1.2rem;
            display: flex;
            flex-wrap: wrap;
            justify-content: space-between;
            align-items: center;
            border-left: 10px solid #a37c46;
        }

        .extra-item {
            display: flex;
            align-items: center;
            gap: 12px;
        }

        .extra-item i {
            font-size: 1.8rem;
            color: #895e2b;
        }

        /* right panel - apostle / venue highlight */
        .profile-panel {
            background: linear-gradient(145deg, #2d572c, #1e431e);
            color: white;
            border-radius: 40px 40px 30px 30px;
            padding: 28px 20px 30px;
            box-shadow: 12px 12px 0 #b47d44;
            border: 3px solid #fad275;
            height: fit-content;
        }

        .panel-icon {
            font-size: 3rem;
            text-align: center;
            background: #efc476;
            color: #2d4a1e;
            width: 90px;
            height: 90px;
            margin: 0 auto 20px;
            display: flex;
            align-items: center;
            justify-content: center;
            border-radius: 50%;
            border: 5px solid white;
        }

        .apostle-name {
            font-size: 2rem;
            font-weight: 700;
            line-height: 1.2;
            text-align: center;
            background: #fcdc9c;
            color: #1e3b1e;
            padding: 15px 5px;
            border-radius: 50px;
            margin-bottom: 25px;
            border: 2px solid #aa7c3f;
        }

        .info-row {
            display: flex;
            gap: 16px;
            align-items: center;
            background: #3b6d3a;
            padding: 16px 20px;
            border-radius: 60px;
            margin: 18px 0;
            font-size: 1.3rem;
            border: 2px solid #ebc27a;
        }

        .info-row i {
            font-size: 2.2rem;
            color: #ffd98c;
            min-width: 40px;
        }

        .venue-full {
            font-size: 1.3rem;
            background: #f8e1b0;
            color: #1f3f1f;
            padding: 20px;
            border-radius: 40px;
            text-align: center;
            font-weight: 600;
            margin-top: 20px;
            border: 3px dotted #a76f2c;
        }

        .venue-full i {
            margin-right: 10px;
            color: #a86517;
        }

        /* friday & sunday featured */
        .featured-days {
            display: flex;
            gap: 15px;
            margin: 20px 0 0;
        }

        .featured-day {
            flex: 1;
            background: #b47d44;
            border-radius: 30px;
            padding: 18px 5px;
            text-align: center;
            color: #1b2f1b;
            font-weight: bold;
            border: 3px solid #fad88c;
        }

        .featured-day span {
            font-size: 2rem;
            display: block;
        }

        /* footer with kaduna address */
        .footer-address {
            background: #27241d;
            color: #f6e3c5;
            padding: 30px 25px;
            border-radius: 80px 20px 20px 80px;
            margin-top: 40px;
            display: flex;
            flex-wrap: wrap;
            align-items: center;
            justify-content: space-between;
            font-size: 1.3rem;
            border-left: 15px solid #dba551;
        }

        .footer-address i {
            color: #f3b85c;
            margin-right: 15px;
            font-size: 2rem;
        }

        .footer-address strong {
            color: #fad68f;
            font-size: 1.6rem;
            margin: 0 8px;
        }

        .map-link {
            background-color: #d6a14b;
            color: #1e3a1e;
            padding: 12px 30px;
            border-radius: 40px;
            text-decoration: none;
            font-weight: 700;
            display: inline-flex;
            align-items: center;
            gap: 8px;
            border: 3px solid #ffe39b;
        }

        .map-link:hover {
            background: #e5b55c;
        }

        /* responsive */
        @media (max-width: 850px) {
            .content-grid {
                grid-template-columns: 1fr;
            }
            .church-name {
                font-size: 2rem;
            }
        }

        @media (max-width: 550px) {
            .day-item {
                flex-wrap: wrap;
            }
            .day-badge {
                width: 55px;
                height: 55px;
                font-size: 1.2rem;
            }
        }

        /* small tweaks */
        .crem-tent {
            font-weight: 800;
            background: gold;
            color: #1b4b1b;
            padding: 2px 16px;
            border-radius: 30px;
        }
        .gold-border {
            border: 2px solid #c9a459;
        }
    </style>
</head>
<body>
    <div class="wrapper">
        <!-- header with ministry name and apostle -->
        <div class="header">
            <h1 class="church-name">Christ resurrection <br> Evangelical Ministry</h1>
            <div class="apostle-line">
                <i class="fas fa-dove"></i> Set Man <i class="fas fa-cross"></i>
            </div>
            <div class="set-man">
                <i class="fas fa-user-tie"></i> Apostle Jesse Obiechina <i class="fas fa-crown" style="color: #d4af37;"></i>
            </div>
        </div>

        <!-- big venue banner (Crem tent) -->
        <div class="venue-card">
            <i class="fas fa-map-pin"></i>
            <span class="venue-text"><i class="fas fa-tent"></i> <span class="crem-tent">CREM TENT</span> — official meeting place</span>
            <i class="fas fa-arrow-right"></i>
            <span class="venue-text"><strong>24 Fadan Kaje Street, Narayi, Kaduna</strong></span>
        </div>

        <!-- Grid with main schedule and profile card -->
        <div class="content-grid">
            <!-- LEFT: full weekly schedule -->
            <div class="schedule-section">
                <h2 class="section-title"><i class="fas fa-calendar-alt"></i> Weekly gatherings</h2>
                <ul class="day-list">
                    <!-- Friday -->
                    <li class="day-item">
                        <div class="day-badge">FRI</div>
                        <div class="day-details">
                            <span class="day-name">Friday</span>
                            <div class="activity-name">Power service / breakthrough hour</div>
                            <span class="time"><i class="far fa-clock"></i> 5:00 pm – 7:00 pm</span>
                        </div>
                    </li>
                    <!-- Sunday -->
                    <li class="day-item">
                        <div class="day-badge">SUN</div>
                        <div class="day-details">
                            <span class="day-name">Sunday</span>
                            <div class="activity-name">Celebration service · Word & worship</div>
                            <span class="time"><i class="far fa-clock"></i> 9:00 am (sharp)</span>
                        </div>
                    </li>
                </ul>

                <!-- additional activities: Wednesday prayer & Saturday choir -->
                <div class="extra-activity">
                    <div class="extra-item">
                        <i class="fas fa-pray"></i>
                        <span><strong style="font-size:1.4rem;">Wednesday</strong> Prayer meeting <span class="time" style="background:#b8860b; color:white;"><i class="fas fa-hourglass-half"></i> 4:00 pm</span></span>
                    </div>
                    <div class="extra-item">
                        <i class="fas fa-music"></i>
                        <span><strong style="font-size:1.4rem;">Saturday</strong> Choir rehearsals <span class="time" style="background:#b8860b; color:white;"><i class="fas fa-hourglass-half"></i> 4:00 pm</span></span>
                    </div>
                </div>

                <!-- mini venue reminder inside schedule (fit) -->
                <div style="background: #ffe9ca; border-radius: 30px; padding: 15px; margin-top: 25px; border: 2px solid #be8b4a;">
                    <i class="fas fa-tent" style="color:#865e2e; font-size:2rem; float:left; margin-right:15px;"></i>
                    <p style="font-size:1.2rem;"><strong>All services @ CREM TENT</strong><br>24 Fadan Kaje Street, Narayi Kaduna</p>
                </div>
            </div>

            <!-- RIGHT: Apostle Jesse & venue focus -->
            <div class="profile-panel">
                <div class="panel-icon">
                    <i class="fas fa-user-graduate"></i>
                </div>
                <div class="apostle-name">
                    <i class="fas fa-chess-queen"></i> Apostle Jesse Obiechina <i class="fas fa-chess-queen"></i>
                </div>
                <div class="info-row">
                    <i class="fas fa-calendar-check"></i>
                    <span>Set Man · Christ Resurrection Evangelical Ministry</span>
                </div>
                <div class="info-row">
                    <i class="fas fa-tent"></i>
                    <span><strong>CREM TENT</strong> (main sanctuary)</span>
                </div>
                <div class="info-row">
                    <i class="fas fa-street-view"></i>
                    <span>24 Fadan Kaje St, Narayi</span>
                </div>
                <!-- highlight days again -->
                <div class="featured-days">
                    <div class="featured-day"><i class="fas fa-sun"></i><span>Fri</span>5pm</div>
                    <div class="featured-day"><i class="fas fa-church"></i><span>Sun</span>9am</div>
                </div>
                <div class="venue-full">
                    <i class="fas fa-map-marked-alt"></i> CREM TENT, behind NNPC filling station (Narayi)
                </div>
            </div>
        </div>

        <!-- Wednesday & Saturday explicitly repeated (for clarity) -->
        <div style="display: flex; gap: 20px; flex-wrap: wrap; justify-content: center; margin: 20px 0 15px;">
            <div style="background: #efdbb6; padding: 12px 35px; border-radius: 40px; font-size: 1.4rem; border: 3px solid #6b4226;"><i class="fas fa-praying-hands" style="color:#3f621b;"></i> Wed prayer 4pm</div>
            <div style="background: #d4c2a2; padding: 12px 35px; border-radius: 40px; font-size: 1.4rem; border: 3px solid #6b4226;"><i class="fas fa-microphone-alt" style="color:#915e1e;"></i> Sat choir rehearsal 4pm</div>
        </div>

        <!-- footer address block -->
        <div class="footer-address">
            <div>
                <i class="fas fa-location-dot"></i>
                <span><strong>CREM TENT</strong> | No. 24 Fadan Kaje Street, Narayi, Kaduna, Nigeria.</span>
            </div>
            <a href="#" class="map-link" title="Click for directions (demo)"><i class="fas fa-map"></i> Get directions</a>
        </div>

        <!-- tiny copyright / creed -->
        <div style="text-align: center; margin-top: 30px; color: #6b4f2e; border-top: 2px dotted #d4a373; padding-top: 15px;">
            <i class="fas fa-cross" style="color: #9c6f3f;"></i> Christ Resurrection Evangelical Ministry — Set Man Apostle Jesse Obiechina <i class="fas fa-cross" style="color: #9c6f3f;"></i><br>
            <span style="font-size: 1rem;">✝️ Friday 5–7pm • Sunday 9am • Wed 4pm prayer • Sat 4pm choir ✝️</span>
        </div>
    </div>
</body>
</html>