<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Neha Praween weds Sarfaraz Khan - Wedding Invitation</title>
    <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@600;700;900&family=Cormorant+Garamond:wght@400;500;600&family=Lora:wght@400;500;600&display=swap" rel="stylesheet">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        :root {
            --primary-green: #00493A;
            --primary-white: #FFFFFE;
            --accent-gold: #C4A747;
            --light-green: #E8F5F2;
            --text-dark: #1a1a1a;
        }

        html {
            scroll-behavior: smooth;
        }

        body {
            font-family: 'Cormorant Garamond', serif;
            background-color: var(--primary-white);
            color: var(--text-dark);
            line-height: 1.8;
            overflow-x: hidden;
        }

        /* Islamic Decorative Elements */
        .islamic-star {
            display: inline-block;
            margin: 0 0.25rem;
            color: var(--accent-gold);
            text-shadow: 0 0 10px rgba(196, 167, 71, 0.5);
            animation: twinkle 2s ease-in-out infinite;
        }

        @keyframes twinkle {
            0%, 100% { opacity: 0.7; }
            50% { opacity: 1; }
        }

        .moon {
            position: absolute;
            font-size: 3rem;
            opacity: 0.15;
            animation: floatMoon 8s ease-in-out infinite;
        }

        .moon-top-right {
            top: 10%;
            right: 5%;
        }

        .moon-bottom-left {
            bottom: 15%;
            left: 3%;
        }

        @keyframes floatMoon {
            0%, 100% { transform: translateY(0px) rotate(0deg); }
            50% { transform: translateY(-30px) rotate(5deg); }
        }

        .stars-container {
            position: absolute;
            width: 100%;
            height: 100%;
            pointer-events: none;
        }

        .star {
            position: absolute;
            width: 2px;
            height: 2px;
            background: var(--accent-gold);
            border-radius: 50%;
            opacity: 0.6;
            animation: starTwinkle 3s ease-in-out infinite;
        }

        @keyframes starTwinkle {
            0%, 100% { opacity: 0.3; }
            50% { opacity: 1; }
        }

        .lantern {
            position: absolute;
            font-size: 2.5rem;
            opacity: 0.2;
            animation: swingLantern 4s ease-in-out infinite;
        }

        .lantern-left {
            top: 20%;
            left: 2%;
        }

        .lantern-right {
            top: 15%;
            right: 2%;
        }

        @keyframes swingLantern {
            0%, 100% { transform: translateX(0px) rotate(-5deg); }
            50% { transform: translateX(10px) rotate(5deg); }
        }

        .mosque {
            position: absolute;
            font-size: 4rem;
            opacity: 0.08;
        }

        .mosque-bottom {
            bottom: 5%;
            right: 5%;
        }

        /* Enhanced Green Theme */
        .events-section {
            background: linear-gradient(135deg, var(--light-green) 0%, rgba(232, 245, 242, 0.7) 100%);
        }

        .family-section {
            background: linear-gradient(135deg, var(--light-green) 0%, rgba(232, 245, 242, 0.7) 100%);
        }

        .invitation-card {
            background: linear-gradient(135deg, var(--light-green) 0%, var(--primary-white) 100%);
            border: 3px solid var(--primary-green);
        }

        .event-card {
            background: var(--primary-white);
            border-left: 6px solid var(--primary-green);
            box-shadow: 0 5px 20px rgba(0, 73, 58, 0.12);
        }

        .event-card:hover {
            border-left-color: var(--accent-gold);
            box-shadow: 0 15px 40px rgba(0, 73, 58, 0.2);
        }

        .section-title {
            color: var(--primary-green);
        }

        .section-title::after {
            background: linear-gradient(90deg, var(--primary-green), var(--accent-gold));
        }

        .notes-container {
            background: linear-gradient(135deg, var(--light-green) 0%, var(--primary-white) 100%);
            border: 2px dashed var(--primary-green);
        }

        .notes-container h3 {
            color: var(--primary-green);
        }

        /* Green accents in family cards */
        .family-info {
            background: linear-gradient(135deg, rgba(0, 73, 58, 0.05) 0%, var(--primary-white) 100%);
            border: 2px solid var(--primary-green);
            box-shadow: 0 8px 25px rgba(0, 73, 58, 0.1);
        }

        /* Hero Section */
        .hero {
            min-height: 100vh;
            background: linear-gradient(135deg, var(--primary-green) 0%, #004d40 100%);
            display: flex;
            align-items: center;
            justify-content: center;
            position: relative;
            overflow: hidden;
            padding: 2rem;
        }

        .hero::before {
            content: '';
            position: absolute;
            top: 0;
            right: -100px;
            width: 400px;
            height: 400px;
            background: var(--light-green);
            border-radius: 50%;
            opacity: 0.1;
            animation: float 6s ease-in-out infinite;
        }

        .hero::after {
            content: '';
            position: absolute;
            bottom: -100px;
            left: -100px;
            width: 300px;
            height: 300px;
            background: var(--accent-gold);
            border-radius: 50%;
            opacity: 0.08;
            animation: float 8s ease-in-out infinite reverse;
        }

        @keyframes float {
            0%, 100% { transform: translateY(0px); }
            50% { transform: translateY(20px); }
        }

        .hero-content {
            text-align: center;
            color: var(--primary-white);
            position: relative;
            z-index: 2;
            animation: fadeInDown 1s ease-out;
        }

        .islamic-greeting {
            font-size: 1.3rem;
            letter-spacing: 3px;
            margin-bottom: 1.5rem;
            opacity: 0.95;
            font-weight: 500;
        }

        .hero h1 {
            font-family: 'Playfair Display', serif;
            font-size: 4rem;
            font-weight: 900;
            margin-bottom: 1rem;
            line-height: 1.1;
            text-shadow: 2px 2px 8px rgba(0, 0, 0, 0.2);
            letter-spacing: -1px;
        }

        .couple-names {
            font-size: 2.5rem;
            margin: 2rem 0;
            font-weight: 700;
            letter-spacing: 2px;
        }

        .couple-names .bride {
            display: inline;
            margin: 0 0.75rem;
            font-family: 'Playfair Display', serif;
            font-size: 3.5rem;
            font-weight: 900;
            background: linear-gradient(120deg, var(--accent-gold), #E8A826);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
            text-shadow: 
                0 0 10px rgba(196, 167, 71, 0.5),
                0 0 20px rgba(196, 167, 71, 0.3),
                0 0 30px rgba(196, 167, 71, 0.2);
            filter: drop-shadow(0 0 15px rgba(196, 167, 71, 0.4))
                    drop-shadow(0 0 25px rgba(196, 167, 71, 0.2));
            animation: gradientShift 3s ease infinite;
            letter-spacing: 1px;
        }

        .couple-names .groom {
            display: inline;
            margin: 0 0.75rem;
            font-family: 'Playfair Display', serif;
            font-size: 3.5rem;
            font-weight: 900;
            color: var(--accent-gold);
            text-shadow: 
                0 0 10px rgba(196, 167, 71, 0.5),
                0 0 20px rgba(196, 167, 71, 0.3),
                0 0 30px rgba(196, 167, 71, 0.2);
            filter: drop-shadow(0 0 15px rgba(196, 167, 71, 0.4))
                    drop-shadow(0 0 25px rgba(196, 167, 71, 0.2));
            animation: gradientShift 3s ease infinite;
            letter-spacing: 1px;
        }

        @keyframes gradientShift {
            0%, 100% {
                filter: brightness(1) drop-shadow(0 0 15px rgba(196, 167, 71, 0.4)) drop-shadow(0 0 25px rgba(196, 167, 71, 0.2));
            }
            50% {
                filter: brightness(1.3) drop-shadow(0 0 25px rgba(196, 167, 71, 0.6)) drop-shadow(0 0 35px rgba(196, 167, 71, 0.3));
            }
        }

        .divider {
            width: 80px;
            height: 3px;
            background: var(--accent-gold);
            margin: 2rem auto;
            border-radius: 2px;
            box-shadow: 0 2px 8px rgba(196, 167, 71, 0.3);
        }

        .date-location {
            font-size: 1.3rem;
            margin-top: 2rem;
            opacity: 0.95;
            font-weight: 700;
            font-family: 'Playfair Display', serif;
            letter-spacing: 1px;
        }

        .date-location p {
            color: #FFB6B6;
            text-shadow: 
                0 0 10px rgba(139, 0, 0, 0.5),
                0 0 20px rgba(139, 0, 0, 0.3),
                0 0 30px rgba(139, 0, 0, 0.2);
            filter: drop-shadow(0 0 15px rgba(139, 0, 0, 0.4))
                    drop-shadow(0 0 25px rgba(139, 0, 0, 0.2));
        }

        .date-location p:last-child {
            margin-top: 1rem;
        }

        .map-link {
            color: #FFB6B6;
            text-decoration: none;
            cursor: pointer;
            transition: all 0.3s ease;
            display: inline-block;
            padding: 0.5rem 1rem;
            border-radius: 5px;
        }

        .map-link:hover {
            background-color: rgba(255, 182, 182, 0.2);
            transform: scale(1.05);
        }

        .scroll-indicator {
            position: absolute;
            bottom: 30px;
            left: 50%;
            transform: translateX(-50%);
            animation: bounce 2s infinite;
            opacity: 0.8;
            font-size: 1.5rem;
        }

        @keyframes bounce {
            0%, 20%, 50%, 80%, 100% { transform: translateX(-50%) translateY(0); }
            40% { transform: translateX(-50%) translateY(-10px); }
            60% { transform: translateX(-50%) translateY(-5px); }
        }

        @keyframes fadeInDown {
            from {
                opacity: 0;
                transform: translateY(-30px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        /* Invitation Card */
        .invitation-section {
            padding: 80px 2rem;
            max-width: 900px;
            margin: 0 auto;
            background: var(--primary-white);
        }

        .invitation-card {
            background: linear-gradient(135deg, var(--light-green) 0%, var(--primary-white) 100%);
            border: 2px solid var(--primary-green);
            border-radius: 10px;
            padding: 4rem;
            text-align: center;
            position: relative;
            box-shadow: 0 10px 40px rgba(0, 73, 58, 0.1);
            animation: slideUp 0.8s ease-out;
        }

        @keyframes slideUp {
            from {
                opacity: 0;
                transform: translateY(30px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        .card-header {
            margin-bottom: 2.5rem;
        }

        .card-header h2 {
            font-family: 'Playfair Display', serif;
            font-size: 2.5rem;
            color: var(--primary-green);
            margin-bottom: 1rem;
            font-weight: 700;
        }

        .card-header p {
            font-size: 1.1rem;
            color: var(--primary-green);
            letter-spacing: 2px;
            font-weight: 500;
        }

        .invitation-content {
            text-align: left;
            margin: 2rem 0;
            line-height: 2;
        }

        .invitation-content p {
            font-size: 1.1rem;
            margin-bottom: 1.5rem;
            color: var(--text-dark);
        }

        .respect-line {
            font-size: 1.15rem;
            color: var(--primary-green);
            font-weight: 600;
            margin: 2rem 0;
            font-style: italic;
        }

        /* Event Details */
        .events-section {
            padding: 80px 2rem;
            background: var(--light-green);
        }

        .events-container {
            max-width: 900px;
            margin: 0 auto;
        }

        .events-title {
            font-family: 'Playfair Display', serif;
            font-size: 2.5rem;
            text-align: center;
            color: var(--primary-green);
            margin-bottom: 4rem;
            font-weight: 700;
            position: relative;
        }

        .events-title::after {
            content: '';
            display: block;
            width: 80px;
            height: 3px;
            background: var(--accent-gold);
            margin: 1rem auto 0;
            border-radius: 2px;
        }

        .events-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 2.5rem;
            margin-bottom: 3rem;
        }

        .event-card {
            background: var(--primary-white);
            border-left: 5px solid var(--primary-green);
            padding: 2.5rem;
            border-radius: 8px;
            text-align: center;
            transition: all 0.3s ease;
            animation: fadeInUp 0.8s ease-out;
            box-shadow: 0 5px 20px rgba(0, 73, 58, 0.08);
        }

        .event-card:hover {
            transform: translateY(-8px);
            box-shadow: 0 15px 40px rgba(0, 73, 58, 0.15);
            border-left-color: var(--accent-gold);
        }

        .event-card h3 {
            font-family: 'Playfair Display', serif;
            font-size: 1.8rem;
            color: var(--primary-green);
            margin-bottom: 1rem;
            font-weight: 700;
        }

        .event-card p {
            font-size: 1rem;
            color: var(--text-dark);
            margin: 0.5rem 0;
            line-height: 1.8;
        }

        .event-time {
            font-size: 1.1rem;
            color: var(--accent-gold);
            font-weight: 600;
            margin-top: 1rem;
        }

        @keyframes fadeInUp {
            from {
                opacity: 0;
                transform: translateY(30px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        /* Important Notes */
        .notes-section {
            padding: 80px 2rem;
            background: var(--primary-white);
        }

        .notes-container {
            max-width: 900px;
            margin: 0 auto;
            background: linear-gradient(135deg, var(--light-green) 0%, var(--primary-white) 100%);
            border: 2px dashed var(--primary-green);
            border-radius: 8px;
            padding: 3rem;
            text-align: center;
        }

        .notes-container h3 {
            font-family: 'Playfair Display', serif;
            font-size: 2rem;
            color: var(--primary-green);
            margin-bottom: 2rem;
            font-weight: 700;
        }

        .notes-container p {
            font-size: 1.1rem;
            color: var(--text-dark);
            margin-bottom: 1.5rem;
            line-height: 2;
        }

        .highlight {
            color: var(--primary-green);
            font-weight: 600;
            font-size: 1.15rem;
        }

        /* Family Details Section */
        .family-section {
            padding: 80px 2rem;
            background: var(--light-green);
        }

        .family-container {
            max-width: 900px;
            margin: 0 auto;
        }

        .family-title {
            font-family: 'Playfair Display', serif;
            font-size: 2.5rem;
            text-align: center;
            color: var(--primary-green);
            margin-bottom: 4rem;
            font-weight: 700;
            position: relative;
        }

        .family-title::after {
            content: '';
            display: block;
            width: 80px;
            height: 3px;
            background: var(--accent-gold);
            margin: 1rem auto 0;
            border-radius: 2px;
        }

        .family-info {
            background: var(--primary-white);
            padding: 3rem;
            border-radius: 8px;
            box-shadow: 0 5px 20px rgba(0, 73, 58, 0.08);
            text-align: center;
            animation: fadeInUp 0.8s ease-out;
        }

        .family-info h4 {
            font-family: 'Playfair Display', serif;
            font-size: 1.8rem;
            color: var(--primary-green);
            margin-bottom: 1rem;
            font-weight: 700;
        }

        .family-info p {
            font-size: 1.1rem;
            color: var(--text-dark);
            margin: 0.75rem 0;
            line-height: 2;
        }

        .location-highlight {
            background: linear-gradient(120deg, rgba(0, 73, 58, 0.1) 0%, rgba(196, 167, 71, 0.1) 100%);
            padding: 2rem;
            border-radius: 8px;
            margin-top: 2rem;
        }

        /* Footer */
        footer {
            background: var(--primary-green);
            color: var(--primary-white);
            padding: 3rem 2rem;
            text-align: center;
            font-size: 1rem;
            line-height: 1.8;
        }

        footer p {
            margin: 0.75rem 0;
        }

        .footer-divider {
            width: 60px;
            height: 2px;
            background: var(--accent-gold);
            margin: 1.5rem auto;
            border-radius: 1px;
        }

        /* Responsive Design */
        @media (max-width: 768px) {
            .hero h1 {
                font-size: 2.5rem;
            }

            .couple-names {
                font-size: 1.3rem;
            }

            .invitation-card {
                padding: 2rem;
            }

            .card-header h2 {
                font-size: 1.8rem;
            }

            .events-grid {
                grid-template-columns: 1fr;
            }

            .events-title,
            .family-title,
            .notes-container h3 {
                font-size: 1.8rem;
            }

            .islamic-greeting {
                font-size: 1rem;
            }

            .date-location {
                font-size: 1rem;
            }
        }

        @media (max-width: 480px) {
            .hero {
                padding: 1rem;
                min-height: 80vh;
            }

            .hero h1 {
                font-size: 1.8rem;
                margin-bottom: 0.5rem;
            }

            .couple-names {
                font-size: 1rem;
                margin: 1rem 0;
            }

            .invitation-section,
            .events-section,
            .notes-section,
            .family-section {
                padding: 60px 1rem;
            }

            .invitation-card {
                padding: 1.5rem;
                border-radius: 8px;
            }

            .invitation-content p {
                font-size: 1rem;
            }

            .event-card {
                padding: 1.5rem;
            }

            .family-info {
                padding: 1.5rem;
            }

            .family-info h4 {
                font-size: 1.3rem;
            }
        }

        /* Decorative Corners */
        .corner-design {
            position: relative;
        }
