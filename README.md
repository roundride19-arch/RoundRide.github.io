# RoundRide.github.io
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Round Ride by Functional Boxing Club</title>
    <link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@300;400;600;700;800;900&family=Oswald:wght@400;500;700&display=swap" rel="stylesheet">
    <style>
        :root {
            --red: #FF2D2D;
            --blue: #1E3A8A;
            --white: #FFFFFF;
            --black: #0A0A0A;
            --dark-gray: #1a1a1a;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Montserrat', sans-serif;
            background-color: var(--black);
            color: var(--white);
            overflow-x: hidden;
        }

        nav {
            position: fixed;
            top: 0;
            width: 100%;
            background: rgba(10, 10, 10, 0.95);
            backdrop-filter: blur(10px);
            z-index: 1000;
            padding: 1rem 5%;
            border-bottom: 2px solid var(--red);
        }

        .nav-container {
            max-width: 1400px;
            margin: 0 auto;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo-text {
            font-family: 'Oswald', sans-serif;
            font-size: 1.8rem;
            font-weight: 700;
            letter-spacing: 2px;
        }

        .logo-text .round {
            color: var(--red);
        }

        .logo-text .ride {
            color: var(--blue);
        }

        .nav-links {
            display: flex;
            gap: 2rem;
            list-style: none;
            align-items: center;
        }

        .nav-links a {
            color: var(--white);
            text-decoration: none;
            font-weight: 600;
            font-size: 0.9rem;
            text-transform: uppercase;
            letter-spacing: 1px;
            transition: color 0.3s;
            position: relative;
        }

        .nav-links a::after {
            content: '';
            position: absolute;
            bottom: -5px;
            left: 0;
            width: 0;
            height: 2px;
            background: var(--red);
            transition: width 0.3s;
        }

        .nav-links a:hover::after {
            width: 100%;
        }

        .nav-links a:hover {
            color: var(--red);
        }

        .contact-btn {
            background: linear-gradient(90deg, var(--red), var(--blue));
            padding: 0.6rem 1.5rem;
            border-radius: 50px;
            color: white !important;
            font-weight: 700;
            transition: transform 0.3s, box-shadow 0.3s;
        }

        .contact-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 5px 20px rgba(255,45,45,0.4);
        }

        .contact-btn::after {
            display: none !important;
        }

        .hero {
            margin-top: 70px;
            min-height: 90vh;
            background: linear-gradient(135deg, rgba(255,45,45,0.1) 0%, rgba(30,58,138,0.1) 100%);
            display: flex;
            align-items: center;
            justify-content: center;
            text-align: center;
            position: relative;
            overflow: hidden;
            padding: 4rem 2rem;
        }

        .hero::before {
            content: '';
            position: absolute;
            top: -50%;
            left: -50%;
            width: 200%;
            height: 200%;
            background: radial-gradient(circle, rgba(255,45,45,0.1) 0%, transparent 70%);
            animation: pulse 4s ease-in-out infinite;
        }

        @keyframes pulse {
            0%, 100% { transform: scale(1); opacity: 0.5; }
            50% { transform: scale(1.1); opacity: 0.8; }
        }

        .hero-content {
            position: relative;
            z-index: 2;
            max-width: 900px;
        }

        .hero-badge {
            display: inline-block;
            background: linear-gradient(90deg, var(--red), var(--blue));
            padding: 0.5rem 2rem;
            border-radius: 50px;
            font-weight: 700;
            font-size: 0.9rem;
            letter-spacing: 3px;
            text-transform: uppercase;
            margin-bottom: 2rem;
            animation: slideDown 0.8s ease-out;
            cursor: pointer;
            transition: transform 0.3s, box-shadow 0.3s;
            border: none;
            color: white;
            font-family: 'Montserrat', sans-serif;
        }

        .hero-badge:hover {
            transform: translateY(-3px);
            box-shadow: 0 10px 30px rgba(255,45,45,0.4);
        }

        @keyframes slideDown {
            from { opacity: 0; transform: translateY(-30px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .hero h1 {
            font-family: 'Oswald', sans-serif;
            font-size: clamp(3rem, 8vw, 6rem);
            font-weight: 900;
            line-height: 1;
            margin-bottom: 1rem;
            text-transform: uppercase;
            letter-spacing: 4px;
        }

        .hero h1 .round {
            color: var(--red);
            display: block;
        }

        .hero h1 .ride {
            color: var(--blue);
            display: block;
        }

        .hero-subtitle {
            font-size: 1.5rem;
            color: var(--white);
            opacity: 0.9;
            margin-bottom: 0.5rem;
            font-weight: 300;
            letter-spacing: 5px;
            text-transform: uppercase;
        }

        .hero-byline {
            font-size: 1rem;
            color: var(--red);
            font-weight: 600;
            letter-spacing: 3px;
            text-transform: uppercase;
            margin-bottom: 2rem;
        }

        .cta-button {
            display: inline-block;
            background: linear-gradient(90deg, var(--red), #ff5e5e);
            color: var(--white);
            padding: 1rem 3rem;
            border-radius: 50px;
            text-decoration: none;
            font-weight: 700;
            font-size: 1.1rem;
            text-transform: uppercase;
            letter-spacing: 2px;
            transition: transform 0.3s, box-shadow 0.3s;
            border: none;
            cursor: pointer;
            position: relative;
            overflow: hidden;
        }

        .cta-button:hover {
            transform: translateY(-3px);
            box-shadow: 0 10px 30px rgba(255,45,45,0.4);
        }

        section {
            padding: 5rem 5%;
            max-width: 1400px;
            margin: 0 auto;
        }

        .section-title {
            font-family: 'Oswald', sans-serif;
            font-size: clamp(2rem, 5vw, 3.5rem);
            text-align: center;
            margin-bottom: 3rem;
            text-transform: uppercase;
            letter-spacing: 4px;
            position: relative;
            display: inline-block;
            left: 50%;
            transform: translateX(-50%);
        }

        .section-title::after {
            content: '';
            position: absolute;
            bottom: -10px;
            left: 50%;
            transform: translateX(-50%);
            width: 80px;
            height: 4px;
            background: linear-gradient(90deg, var(--red), var(--blue));
        }

        .schedule {
            background: var(--dark-gray);
            position: relative;
            overflow: hidden;
        }

        .schedule::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            height: 5px;
            background: linear-gradient(90deg, var(--red), var(--blue));
        }

        .schedule-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 2rem;
            margin-top: 3rem;
        }

        .day-card {
            background: linear-gradient(145deg, #1a1a1a, #0f0f0f);
            border-radius: 20px;
            padding: 2rem;
            border: 1px solid rgba(255,255,255,0.1);
            transition: transform 0.3s, border-color 0.3s;
            position: relative;
            overflow: hidden;
        }

        .day-card::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 5px;
            background: linear-gradient(90deg, var(--red), var(--blue));
        }

        .day-card:hover {
            transform: translateY(-5px);
            border-color: var(--red);
        }

        .day-name {
            font-family: 'Oswald', sans-serif;
            font-size: 1.8rem;
            color: var(--red);
            margin-bottom: 1.5rem;
            text-transform: uppercase;
            letter-spacing: 2px;
        }

        .time-block {
            margin-bottom: 1.5rem;
        }

        .time-label {
            font-size: 0.85rem;
            text-transform: uppercase;
            letter-spacing: 2px;
            color: var(--blue);
            font-weight: 700;
            margin-bottom: 0.5rem;
            display: flex;
            align-items: center;
            gap: 0.5rem;
        }

        .time-label::before {
            content: '◆';
            color: var(--red);
            font-size: 0.6rem;
        }

        .hours-list {
            display: flex;
            flex-wrap: wrap;
            gap: 0.5rem;
        }

        .hour-pill {
            background: rgba(30, 58, 138, 0.3);
            border: 1px solid var(--blue);
            padding: 0.4rem 0.8rem;
            border-radius: 20px;
            font-size: 0.85rem;
            font-weight: 600;
            transition: all 0.3s;
        }

        .hour-pill:hover {
            background: var(--blue);
            transform: scale(1.05);
        }

        .pricing {
            background: var(--black);
        }

        .pricing-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 2rem;
            margin-top: 3rem;
        }

        .pricing-card {
            border-radius: 25px;
            padding: 2.5rem 2rem;
            text-align: center;
            position: relative;
            overflow: hidden;
            transition: transform 0.3s;
        }

        .pricing-card:hover {
            transform: scale(1.03);
        }

        .pricing-card.red {
            background: linear-gradient(135deg, var(--red), #cc0000);
        }

        .pricing-card.white {
            background: var(--white);
            color: var(--black);
        }

        .pricing-card.blue {
            background: linear-gradient(135deg, var(--blue), #0f172a);
        }

        .pricing-card.featured {
            transform: scale(1.05);
            box-shadow: 0 20px 60px rgba(0,0,0,0.5);
            z-index: 2;
        }

        .pricing-card.featured:hover {
            transform: scale(1.08);
        }

        .pricing-card.info-only {
            border: 3px dashed var(--red);
            background: linear-gradient(145deg, #1a1a1a, #0f0f0f);
        }

        .pricing-card.info-only:hover {
            transform: scale(1.02);
            border-color: var(--blue);
        }

        .pricing-header {
            font-size: 0.9rem;
            text-transform: uppercase;
            letter-spacing: 3px;
            margin-bottom: 1rem;
            opacity: 0.9;
        }

        .pricing-classes {
            font-size: 1.1rem;
            font-weight: 600;
            margin-bottom: 1.5rem;
            letter-spacing: 2px;
        }

        .pricing-price {
            font-family: 'Oswald', sans-serif;
            font-size: 3.5rem;
            font-weight: 900;
            margin-bottom: 1.5rem;
            line-height: 1;
        }

        .pricing-price span {
            font-size: 1.5rem;
            vertical-align: top;
        }

        .pricing-features {
            list-style: none;
            text-align: left;
            margin: 1.5rem 0;
        }

        .pricing-features li {
            padding: 0.5rem 0;
            border-bottom: 1px solid rgba(255,255,255,0.1);
            display: flex;
            align-items: center;
            gap: 0.5rem;
            font-size: 0.9rem;
        }

        .pricing-features li::before {
            content: '✓';
            color: var(--red);
            font-weight: bold;
        }

        .pricing-card.white .pricing-features li::before {
            color: var(--blue);
        }

        .pricing-card.white .pricing-features li {
            border-bottom-color: rgba(0,0,0,0.1);
        }

        .select-btn {
            display: inline-block;
            padding: 0.8rem 2rem;
            border-radius: 50px;
            text-decoration: none;
            font-weight: 700;
            text-transform: uppercase;
            letter-spacing: 1px;
            transition: all 0.3s;
            border: 2px solid transparent;
            cursor: pointer;
            width: 100%;
            margin-top: 1rem;
        }

        .pricing-card.red .select-btn,
        .pricing-card.blue .select-btn {
            background: var(--white);
            color: var(--black);
        }

        .pricing-card.white .select-btn {
            background: var(--black);
            color: var(--white);
        }

        .select-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 5px 20px rgba(0,0,0,0.3);
        }

        .info-badge {
            display: inline-block;
            background: var(--red);
            color: white;
            padding: 0.5rem 1.5rem;
            border-radius: 50px;
            font-weight: 700;
            font-size: 0.85rem;
            text-transform: uppercase;
            letter-spacing: 2px;
            margin-top: 1rem;
        }

        .badge-popular {
            position: absolute;
            top: 15px;
            right: -30px;
            background: var(--red);
            color: white;
            padding: 0.3rem 2.5rem;
            transform: rotate(45deg);
            font-size: 0.75rem;
            font-weight: 700;
            text-transform: uppercase;
            letter-spacing: 1px;
        }

        .badge-required {
            position: absolute;
            top: 15px;
            left: -30px;
            background: var(--blue);
            color: white;
            padding: 0.3rem 2.5rem;
            transform: rotate(-45deg);
            font-size: 0.75rem;
            font-weight: 700;
            text-transform: uppercase;
            letter-spacing: 1px;
        }

        .modal-overlay {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0,0,0,0.9);
            z-index: 2000;
            justify-content: center;
            align-items: center;
            padding: 2rem;
            backdrop-filter: blur(5px);
        }

        .modal-overlay.active {
            display: flex;
        }

        .modal-content {
            background: linear-gradient(145deg, #1a1a1a, #0f0f0f);
            border-radius: 25px;
            max-width: 700px;
            width: 100%;
            max-height: 90vh;
            overflow-y: auto;
            border: 2px solid var(--red);
            position: relative;
            animation: modalSlide 0.3s ease-out;
        }

        @keyframes modalSlide {
            from { opacity: 0; transform: translateY(-50px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .modal-header {
            background: linear-gradient(90deg, var(--red), var(--blue));
            padding: 1.5rem;
            border-radius: 23px 23px 0 0;
            text-align: center;
        }

        .modal-header h3 {
            font-family: 'Oswald', sans-serif;
            font-size: 1.8rem;
            text-transform: uppercase;
            letter-spacing: 2px;
        }

        .modal-body {
            padding: 2rem;
        }

        .modal-close {
            position: absolute;
            top: 1rem;
            right: 1rem;
            background: rgba(255,255,255,0.2);
            border: none;
            color: white;
            width: 35px;
            height: 35px;
            border-radius: 50%;
            font-size: 1.2rem;
            cursor: pointer;
            transition: background 0.3s;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        .modal-close:hover {
            background: var(--red);
        }

        .step-indicator {
            display: flex;
            justify-content: center;
            gap: 1rem;
            margin-bottom: 2rem;
        }

        .step {
            width: 40px;
            height: 40px;
            border-radius: 50%;
            background: rgba(255,255,255,0.1);
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: 700;
            border: 2px solid transparent;
            transition: all 0.3s;
        }

        .step.active {
            background: var(--red);
            border-color: var(--red);
        }

        .step.completed {
            background: var(--blue);
            border-color: var(--blue);
        }

        .step-container {
            display: none;
        }

        .step-container.active {
            display: block;
            animation: fadeIn 0.4s ease-out;
        }

        @keyframes fadeIn {
            from { opacity: 0; }
            to { opacity: 1; }
        }

        .day-selector {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(120px, 1fr));
            gap: 1rem;
            margin-bottom: 2rem;
        }

        .day-btn {
            background: rgba(255,255,255,0.05);
            border: 2px solid rgba(255,255,255,0.1);
            color: white;
            padding: 1rem;
            border-radius: 15px;
            cursor: pointer;
            font-family: 'Montserrat', sans-serif;
            font-weight: 700;
            text-transform: uppercase;
            letter-spacing: 1px;
            transition: all 0.3s;
        }

        .day-btn:hover {
            border-color: var(--red);
            background: rgba(255,45,45,0.1);
        }

        .day-btn.selected {
            background: var(--red);
            border-color: var(--red);
            transform: scale(1.05);
        }

        .time-selector {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(100px, 1fr));
            gap: 0.8rem;
        }

        .time-btn {
            background: rgba(30, 58, 138, 0.3);
            border: 2px solid var(--blue);
            color: white;
            padding: 0.8rem;
            border-radius: 10px;
            cursor: pointer;
            font-family: 'Montserrat', sans-serif;
            font-weight: 600;
            transition: all 0.3s;
        }

        .time-btn:hover {
            background: var(--blue);
            transform: scale(1.05);
        }

        .time-btn.selected {
            background: var(--blue);
            border-color: var(--white);
            box-shadow: 0 0 20px rgba(30, 58, 138, 0.5);
        }

        .period-label {
            font-size: 0.9rem;
            text-transform: uppercase;
            letter-spacing: 2px;
            color: var(--red);
            margin: 1.5rem 0 1rem;
            font-weight: 700;
        }

        .bank-details {
            background: rgba(255,255,255,0.05);
            border-radius: 15px;
            padding: 1.5rem;
            margin: 1.5rem 0;
            border: 1px solid rgba(255,255,255,0.1);
        }

        .bank-row {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 0.8rem 0;
            border-bottom: 1px solid rgba(255,255,255,0.1);
        }

        .bank-row:last-child {
            border-bottom: none;
        }

        .bank-label {
            font-weight: 600;
            color: var(--red);
            font-size: 0.85rem;
            text-transform: uppercase;
            letter-spacing: 1px;
        }

        .bank-value {
            font-family: 'Oswald', sans-serif;
            font-size: 1.1rem;
            letter-spacing: 1px;
        }

        .copy-btn {
            background: var(--blue);
            border: none;
            color: white;
            padding: 0.4rem 1rem;
            border-radius: 20px;
            cursor: pointer;
            font-size: 0.75rem;
            font-weight: 700;
            text-transform: uppercase;
            margin-left: 1rem;
            transition: all 0.3s;
        }

        .copy-btn:hover {
            background: var(--red);
            transform: scale(1.05);
        }

        .copy-btn.copied {
            background: #22c55e;
        }

        .whatsapp-section {
            background: linear-gradient(135deg, #25d366, #128c7e);
            border-radius: 15px;
            padding: 1.5rem;
            text-align: center;
            margin-top: 1.5rem;
        }

        .whatsapp-section h4 {
            font-size: 1.2rem;
            margin-bottom: 0.5rem;
            text-transform: uppercase;
            letter-spacing: 1px;
        }

        .whatsapp-section p {
            font-size: 0.9rem;
            margin-bottom: 1rem;
            opacity: 0.9;
        }

        .whatsapp-btn {
            display: inline-flex;
            align-items: center;
            gap: 0.5rem;
            background: white;
            color: #128c7e;
            padding: 0.8rem 2rem;
            border-radius: 50px;
            text-decoration: none;
            font-weight: 700;
            text-transform: uppercase;
            letter-spacing: 1px;
            transition: transform 0.3s, box-shadow 0.3s;
        }

        .whatsapp-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 5px 20px rgba(0,0,0,0.3);
        }

        .nav-buttons {
            display: flex;
            gap: 1rem;
            margin-top: 2rem;
        }

        .nav-btn {
            flex: 1;
            padding: 1rem;
            border-radius: 50px;
            border: none;
            font-family: 'Montserrat', sans-serif;
            font-weight: 700;
            text-transform: uppercase;
            letter-spacing: 1px;
            cursor: pointer;
            transition: all 0.3s;
        }

        .nav-btn.primary {
            background: linear-gradient(90deg, var(--red), var(--blue));
            color: white;
        }

        .nav-btn.secondary {
            background: rgba(255,255,255,0.1);
            color: white;
            border: 2px solid rgba(255,255,255,0.2);
        }

        .nav-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 5px 20px rgba(0,0,0,0.3);
        }

        .nav-btn:disabled {
            opacity: 0.3;
            cursor: not-allowed;
            transform: none;
        }

        .selection-summary {
            background: rgba(255,45,45,0.1);
            border: 1px solid var(--red);
            border-radius: 15px;
            padding: 1.5rem;
            margin-bottom: 1.5rem;
        }

        .selection-summary h4 {
            color: var(--red);
            margin-bottom: 0.5rem;
            text-transform: uppercase;
            letter-spacing: 1px;
        }

        .selection-summary p {
            font-size: 1.1rem;
            font-weight: 600;
        }

        .instructions {
            background: rgba(30, 58, 138, 0.2);
            border-left: 4px solid var(--blue);
            padding: 1.5rem;
            border-radius: 0 15px 15px 0;
            margin: 1.5rem 0;
        }

        .instructions h4 {
            color: var(--blue);
            margin-bottom: 0.5rem;
            text-transform: uppercase;
            letter-spacing: 1px;
        }

        .instructions ol {
            margin-left: 1.2rem;
            line-height: 1.8;
        }

        .instructions li {
            margin-bottom: 0.5rem;
        }

        .notice-box {
            background: linear-gradient(135deg, rgba(255,45,45,0.2), rgba(30,58,138,0.2));
            border: 2px solid var(--red);
            border-radius: 15px;
            padding: 1.5rem;
            margin: 1.5rem 0;
            text-align: center;
        }

        .notice-box h4 {
            color: var(--red);
            margin-bottom: 0.5rem;
            text-transform: uppercase;
            letter-spacing: 2px;
            font-size: 1.1rem;
        }

        .notice-box p {
            font-size: 0.95rem;
            line-height: 1.6;
            margin-bottom: 1rem;
        }

        .notice-btn {
            display: inline-flex;
            align-items: center;
            gap: 0.5rem;
            background: linear-gradient(90deg, var(--red), var(--blue));
            color: white;
            padding: 0.8rem 2rem;
            border-radius: 50px;
            text-decoration: none;
            font-weight: 700;
            text-transform: uppercase;
            letter-spacing: 1px;
            transition: all 0.3s;
            border: none;
            cursor: pointer;
        }

        .notice-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 5px 20px rgba(255,45,45,0.4);
        }

        .total-section {
            background: linear-gradient(135deg, var(--red), var(--blue));
            border-radius: 15px;
            padding: 1.5rem;
            margin: 1.5rem 0;
            text-align: center;
            border: 2px solid white;
        }

        .total-section h4 {
            font-size: 1rem;
            text-transform: uppercase;
            letter-spacing: 2px;
            margin-bottom: 0.5rem;
            opacity: 0.9;
        }

        .total-amount {
            font-family: 'Oswald', sans-serif;
            font-size: 2.5rem;
            font-weight: 900;
            text-shadow: 0 2px 10px rgba(0,0,0,0.3);
        }

        .total-breakdown {
            font-size: 0.9rem;
            margin-top: 0.5rem;
            opacity: 0.9;
        }

        footer {
            background: var(--dark-gray);
            border-top: 3px solid var(--red);
            padding: 3rem 5%;
            text-align: center;
        }

        .footer-logo {
            font-family: 'Oswald', sans-serif;
            font-size: 2rem;
            margin-bottom: 1rem;
        }

        .footer-logo .round { color: var(--red); }
        .footer-logo .ride { color: var(--blue); }

        .social-links {
            display: flex;
            justify-content: center;
            gap: 2rem;
            margin: 2rem 0;
        }

        .social-links a {
            color: var(--white);
            font-size: 1.5rem;
            transition: color 0.3s;
            text-decoration: none;
        }

        .social-links a:hover {
            color: var(--red);
        }

        .instagram-btn {
            display: inline-flex;
            align-items: center;
            gap: 0.5rem;
            background: linear-gradient(45deg, #f09433 0%, #e6683c 25%, #dc2743 50%, #cc2366 75%, #bc1888 100%);
            color: white;
            padding: 0.8rem 2rem;
            border-radius: 50px;
            text-decoration: none;
            font-weight: 700;
            text-transform: uppercase;
            letter-spacing: 1px;
            transition: transform 0.3s, box-shadow 0.3s;
            margin-top: 1rem;
        }

        .instagram-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 5px 20px rgba(220, 39, 67, 0.4);
        }

        .copyright {
            color: rgba(255,255,255,0.5);
            font-size: 0.9rem;
            margin-top: 2rem;
        }

        .mobile-menu-btn {
            display: none;
            background: none;
            border: none;
            color: var(--white);
            font-size: 1.5rem;
            cursor: pointer;
        }

        @media (max-width: 768px) {
            .nav-links {
                display: none;
                position: absolute;
                top: 100%;
                left: 0;
                width: 100%;
                background: rgba(10,10,10,0.98);
                flex-direction: column;
                padding: 2rem;
                gap: 1.5rem;
                border-top: 2px solid var(--red);
            }

            .nav-links.active {
                display: flex;
            }

            .mobile-menu-btn {
                display: block;
            }

            .hero {
                margin-top: 60px;
                min-height: auto;
                padding: 4rem 1rem;
            }

            .pricing-card.featured {
                transform: scale(1);
            }

            .pricing-card.featured:hover {
                transform: scale(1.03);
            }

            .modal-content {
                margin: 1rem;
                max-height: 85vh;
            }

            .day-selector {
                grid-template-columns: repeat(2, 1fr);
            }

            .bank-row {
                flex-direction: column;
                align-items: flex-start;
                gap: 0.5rem;
            }

            .copy-btn {
                margin-left: 0;
            }
        }

        .fade-in {
            opacity: 0;
            transform: translateY(30px);
            transition: opacity 0.6s, transform 0.6s;
        }

        .fade-in.visible {
            opacity: 1;
            transform: translateY(0);
        }

        ::-webkit-scrollbar {
            width: 10px;
        }

        ::-webkit-scrollbar-track {
            background: var(--black);
        }

        ::-webkit-scrollbar-thumb {
            background: linear-gradient(var(--red), var(--blue));
            border-radius: 5px;
        }

        .toast {
            position: fixed;
            bottom: 2rem;
            left: 50%;
            transform: translateX(-50%) translateY(100px);
            background: var(--blue);
            color: white;
            padding: 1rem 2rem;
            border-radius: 50px;
            font-weight: 700;
            z-index: 3000;
            opacity: 0;
            transition: all 0.3s;
            box-shadow: 0 5px 20px rgba(0,0,0,0.3);
        }

        .toast.show {
            transform: translateX(-50%) translateY(0);
            opacity: 1;
        }
    </style>
</head>
<body>

    <nav>
        <div class="nav-container">
            <div class="logo-text">
                <span class="round">ROUND</span> <span class="ride">RIDE</span>
            </div>
            <button class="mobile-menu-btn" onclick="toggleMenu()">☰</button>
            <ul class="nav-links" id="navLinks">
                <li><a href="#inicio">Inicio</a></li>
                <li><a href="#horario">Horario</a></li>
                <li><a href="#precios">Precios</a></li>
                <li><a href="https://wa.me/524421387289" target="_blank" class="contact-btn">Contacto</a></li>
            </ul>
        </div>
    </nav>

    <section class="hero" id="inicio">
        <div class="hero-content">
            <button class="hero-badge" onclick="window.open('https://www.instagram.com/functional_boxing_club?igsh=MTR5cXltOTkzNmthNg%3D%3D&utm_source=qr', '_blank')">Functional Boxing Club</button>
            <h1>
                <span class="round">ROUND</span>
                <span class="ride">RIDE</span>
            </h1>
            <p class="hero-subtitle">Indoor Cycling</p>
            <p class="hero-byline">by Functional Boxing Club</p>
            <a href="#precios" class="cta-button">Reserva Tu Clase</a>
        </div>
    </section>

    <section class="schedule" id="horario">
        <h2 class="section-title">Horario de Clases</h2>
        <p style="text-align: center; margin-bottom: 2rem; opacity: 0.8; font-size: 1.1rem;">
            Lunes a Viernes • Clases cada hora
        </p>
        
        <div class="schedule-grid">
            <div class="day-card fade-in">
                <div class="day-name">Lunes</div>
                <div class="time-block">
                    <div class="time-label">Mañana</div>
                    <div class="hours-list">
                        <span class="hour-pill">6:00 AM</span>
                        <span class="hour-pill">7:00 AM</span>
                        <span class="hour-pill">8:00 AM</span>
                        <span class="hour-pill">9:00 AM</span>
                    </div>
                </div>
                <div class="time-block">
                    <div class="time-label">Tarde</div>
                    <div class="hours-list">
                        <span class="hour-pill">6:00 PM</span>
                        <span class="hour-pill">7:00 PM</span>
                        <span class="hour-pill">8:00 PM</span>
                    </div>
                </div>
            </div>

            <div class="day-card fade-in">
                <div class="day-name">Martes</div>
                <div class="time-block">
                    <div class="time-label">Mañana</div>
                    <div class="hours-list">
                        <span class="hour-pill">6:00 AM</span>
                        <span class="hour-pill">7:00 AM</span>
                        <span class="hour-pill">8:00 AM</span>
                        <span class="hour-pill">9:00 AM</span>
                    </div>
                </div>
                <div class="time-block">
                    <div class="time-label">Tarde</div>
                    <div class="hours-list">
                        <span class="hour-pill">6:00 PM</span>
                        <span class="hour-pill">7:00 PM</span>
                        <span class="hour-pill">8:00 PM</span>
                    </div>
                </div>
            </div>

            <div class="day-card fade-in">
                <div class="day-name">Miércoles</div>
                <div class="time-block">
                    <div class="time-label">Mañana</div>
                    <div class="hours-list">
                        <span class="hour-pill">6:00 AM</span>
                        <span class="hour-pill">7:00 AM</span>
                        <span class="hour-pill">8:00 AM</span>
                        <span class="hour-pill">9:00 AM</span>
                    </div>
                </div>
                <div class="time-block">
                    <div class="time-label">Tarde</div>
                    <div class="hours-list">
                        <span class="hour-pill">6:00 PM</span>
                        <span class="hour-pill">7:00 PM</span>
                        <span class="hour-pill">8:00 PM</span>
                    </div>
                </div>
            </div>

            <div class="day-card fade-in">
                <div class="day-name">Jueves</div>
                <div class="time-block">
                    <div class="time-label">Mañana</div>
                    <div class="hours-list">
                        <span class="hour-pill">6:00 AM</span>
                        <span class="hour-pill">7:00 AM</span>
                        <span class="hour-pill">8:00 AM</span>
                        <span class="hour-pill">9:00 AM</span>
                    </div>
                </div>
                <div class="time-block">
                    <div class="time-label">Tarde</div>
                    <div class="hours-list">
                        <span class="hour-pill">6:00 PM</span>
                        <span class="hour-pill">7:00 PM</span>
                        <span class="hour-pill">8:00 PM</span>
                    </div>
                </div>
            </div>

            <div class="day-card fade-in">
                <div class="day-name">Viernes</div>
                <div class="time-block">
                    <div class="time-label">Mañana</div>
                    <div class="hours-list">
                        <span class="hour-pill">6:00 AM</span>
                        <span class="hour-pill">7:00 AM</span>
                        <span class="hour-pill">8:00 AM</span>
                        <span class="hour-pill">9:00 AM</span>
                    </div>
                </div>
                <div class="time-block">
                    <div class="time-label">Tarde</div>
                    <div class="hours-list">
                        <span class="hour-pill">6:00 PM</span>
                        <span class="hour-pill">7:00 PM</span>
                        <span class="hour-pill">8:00 PM</span>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <section class="pricing" id="precios">
        <h2 class="section-title">Costos</h2>
        
        <div class="pricing-grid">
            <div class="pricing-card info-only fade-in">
                <div class="badge-required">Obligatoria</div>
                <div class="pricing-header">Inscripción</div>
                <div class="pricing-classes">COSTO DE INSCRIPCIÓN</div>
                <div class="pricing-price"><span>$</span>600</div>
                <ul class="pricing-features">
                    <li>Pago único obligatorio</li>
                    <li>Necesaria para cualquier plan</li>
                    <li>Kit de bienvenida incluido:</li>
                    <li>• Cilindro de agua Round Ride</li>
                    <li>• Playera sin mangas Round Ride</li>
                </ul>
                <div class="info-badge">Se suma a tu plan</div>
            </div>

            <div class="pricing-card red fade-in" data-plan="Opción 1" data-price="150" data-classes="1 CLASE">
                <div class="pricing-header">Opción 1</div>
                <div class="pricing-classes">1 CLASE</div>
                <div class="pricing-price"><span>$</span>150</div>
                <ul class="pricing-features">
                    <li>Acceso a 1 clase</li>
                    <li>Valido por 30 días</li>
                    <li>Incluye equipo</li>
                </ul>
                <button class="select-btn" onclick="openBooking('Opción 1', '1 CLASE', 150)">Seleccionar</button>
            </div>

            <div class="pricing-card red fade-in" data-plan="Opción 2" data-price="400" data-classes="3 CLASES">
                <div class="pricing-header">Opción 2</div>
                <div class="pricing-classes">3 CLASES</div>
                <div class="pricing-price"><span>$</span>400</div>
                <ul class="pricing-features">
                    <li>Acceso a 3 clases</li>
                    <li>Valido por 30 días</li>
                    <li>Incluye equipo</li>
                    <li>Mejor valor por clase</li>
                </ul>
                <button class="select-btn" onclick="openBooking('Opción 2', '3 CLASES', 400)">Seleccionar</button>
            </div>

            <div class="pricing-card red fade-in" data-plan="Opción 3" data-price="700" data-classes="5 CLASES">
                <div class="pricing-header">Opción 3</div>
                <div class="pricing-classes">5 CLASES</div>
                <div class="pricing-price"><span>$</span>700</div>
                <ul class="pricing-features">
                    <li>Acceso a 5 clases</li>
                    <li>Valido por 30 días</li>
                    <li>Incluye equipo</li>
                    <li>Ideal para principiantes</li>
                </ul>
                <button class="select-btn" onclick="openBooking('Opción 3', '5 CLASES', 700)">Seleccionar</button>
            </div>

            <div class="pricing-card white featured fade-in" data-plan="Opción 4" data-price="1000" data-classes="8 CLASES">
                <div class="badge-popular">Popular</div>
                <div class="pricing-header">Opción 4</div>
                <div class="pricing-classes">8 CLASES</div>
                <div class="pricing-price"><span>$</span>1,000</div>
                <ul class="pricing-features">
                    <li>Acceso a 8 clases</li>
                    <li>Valido por 30 días</li>
                    <li>Incluye equipo</li>
                    <li>Mejor valor mensual</li>
                </ul>
                <button class="select-btn" onclick="openBooking('Opción 4', '8 CLASES', 1000)">Seleccionar</button>
            </div>

            <div class="pricing-card white fade-in" data-plan="Opción 5" data-price="1500" data-classes="13 CLASES">
                <div class="pricing-header">Opción 5</div>
                <div class="pricing-classes">13 CLASES</div>
                <div class="pricing-price"><span>$</span>1,500</div>
                <ul class="pricing-features">
                    <li>Acceso a 13 clases</li>
                    <li>Valido por 30 días</li>
                    <li>Incluye equipo</li>
                    <li>Plan semi-ilimitado</li>
                </ul>
                <button class="select-btn" onclick="openBooking('Opción 5', '13 CLASES', 1500)">Seleccionar</button>
            </div>

            <div class="pricing-card white fade-in" data-plan="Opción 6" data-price="1800" data-classes="16 CLASES">
                <div class="pricing-header">Opción 6</div>
                <div class="pricing-classes">16 CLASES</div>
                <div class="pricing-price"><span>$</span>1,800</div>
                <ul class="pricing-features">
                    <li>Acceso a 16 clases</li>
                    <li>Valido por 30 días</li>
                    <li>Incluye equipo</li>
                    <li>Casi ilimitado</li>
                </ul>
                <button class="select-btn" onclick="openBooking('Opción 6', '16 CLASES', 1800)">Seleccionar</button>
            </div>

            <div class="pricing-card blue fade-in" data-plan="Opción 7" data-price="2300" data-classes="ILIMITADO">
                <div class="pricing-header">Opción 7</div>
                <div class="pricing-classes">ILIMITADO</div>
                <div class="pricing-price"><span>$</span>2,300</div>
                <ul class="pricing-features">
                    <li>Clases ilimitadas</li>
                    <li>Valido por 30 días</li>
                    <li>Incluye equipo</li>
                    <li>Acceso total</li>
                </ul>
                <button class="select-btn" onclick="openBooking('Opción 7', 'ILIMITADO', 2300)">Seleccionar</button>
            </div>

            <div class="pricing-card blue fade-in" data-plan="Plan Especial" data-price="2800" data-classes="ILIMITADO Y BOX">
                <div class="pricing-header">Plan Especial</div>
                <div class="pricing-classes">ILIMITADO Y BOX</div>
                <div class="pricing-price"><span>$</span>2,800</div>
                <ul class="pricing-features">
                    <li>Round Ride ilimitado</li>
                    <li>Acceso a Functional Boxing</li>
                    <li>Valido por 30 días</li>
                    <li>Todo incluido</li>
                </ul>
                <button class="select-btn" onclick="openBooking('Plan Especial', 'ILIMITADO Y BOX', 2800)">Seleccionar</button>
            </div>
        </div>
    </section>

    <footer id="contacto">
        <div class="footer-logo">
            <span class="round">ROUND</span> <span class="ride">RIDE</span>
        </div>
        <p style="color: var(--red); font-weight: 600; letter-spacing: 3px; text-transform: uppercase; margin-bottom: 1rem;">
            by Functional Boxing Club
        </p>
        
        <div class="social-links">
            <a href="https://www.instagram.com/round_ride?igsh=YnNmeWVuN2V0emt1&utm_source=qr" target="_blank" class="instagram-btn">
                <span>@ROUND_RIDE</span>
            </a>
        </div>
        
        <p style="margin-top: 1rem; opacity: 0.8;">
            ¡Síguenos en Instagram para más información!
        </p>
        
        <div class="copyright">
            <p> 2026 Round Ride by Functional Boxing Club. Todos los derechos reservados.</p>
        </div>
    </footer>

    <div class="modal-overlay" id="bookingModal">
        <div class="modal-content">
            <button class="modal-close" onclick="closeBooking()">×</button>
            
            <div class="modal-header">
                <h3>Reservar Clase</h3>
            </div>
            
            <div class="modal-body">
                <div class="step-indicator">
                    <div class="step active" id="step1">1</div>
                    <div class="step" id="step2">2</div>
                    <div class="step" id="step3">3</div>
                </div>
                
                <div class="step-container active" id="container-step1">
                    <h4 style="text-align: center; margin-bottom: 1.5rem; text-transform: uppercase; letter-spacing: 2px;">
                        Selecciona un día
                    </h4>
                    <div class="day-selector">
                        <button class="day-btn" onclick="selectDay('Lunes')">Lunes</button>
                        <button class="day-btn" onclick="selectDay('Martes')">Martes</button>
                        <button class="day-btn" onclick="selectDay('Miércoles')">Miércoles</button>
                        <button class="day-btn" onclick="selectDay('Jueves')">Jueves</button>
                        <button class="day-btn" onclick="selectDay('Viernes')">Viernes</button>
                    </div>
                    <div class="nav-buttons">
                        <button class="nav-btn secondary" onclick="closeBooking()">Cancelar</button>
                        <button class="nav-btn primary" id="btn-step1" onclick="goToStep(2)" disabled>Siguiente</button>
                    </div>
                </div>
                
                <div class="step-container" id="container-step2">
                    <h4 style="text-align: center; margin-bottom: 1.5rem; text-transform: uppercase; letter-spacing: 2px;">
                        Selecciona una hora
                    </h4>
                    <div class="period-label">Mañana</div>
                    <div class="time-selector">
                        <button class="time-btn" onclick="selectTime('6:00 AM')">6:00 AM</button>
                        <button class="time-btn" onclick="selectTime('7:00 AM')">7:00 AM</button>
                        <button class="time-btn" onclick="selectTime('8:00 AM')">8:00 AM</button>
                        <button class="time-btn" onclick="selectTime('9:00 AM')">9:00 AM</button>
                    </div>
                    
                    <div class="period-label">Tarde</div>
                    <div class="time-selector">
                        <button class="time-btn" onclick="selectTime('6:00 PM')">6:00 PM</button>
                        <button class="time-btn" onclick="selectTime('7:00 PM')">7:00 PM</button>
                        <button class="time-btn" onclick="selectTime('8:00 PM')">8:00 PM</button>
                    </div>
                    
                    <div class="nav-buttons">
                        <button class="nav-btn secondary" onclick="goToStep(1)">Atrás</button>
                        <button class="nav-btn primary" id="btn-step2" onclick="goToStep(3)" disabled>Siguiente</button>
                    </div>
                </div>
                
                <div class="step-container" id="container-step3">
                    <div class="selection-summary">
                        <h4>Tu Selección</h4>
                        <p id="summary-text">Plan: Opción 4 - 8 CLASES ($1,000)<br>Día: Lunes a las 7:00 AM</p>
                    </div>
                    
                    <div class="notice-box">
                        <h4>⚠️ Importante</h4>
                        <p>Antes de realizar tu pago, por favor verifica la disponibilidad de horario.</p>
                        <a href="#" id="verify-btn" class="notice-btn" onclick="return verifyAvailability()">Verificar Disponibilidad</a>
                    </div>
                    
                    <div class="instructions">
                        <h4>Instrucciones de Pago</h4>
                        <ol>
                            <li>Realiza la transferencia usando los datos bancarios de abajo</li>
                            <li><strong>Incluye tu nombre y apellido en la referencia/descripción del pago</strong></li>
                            <li>Envía tu comprobante de pago por WhatsApp</li>
                        </ol>
                    </div>
                    
                    <div class="total-section">
                        <h4>Total a Pagar</h4>
                        <div class="total-amount" id="total-amount">$1,600</div>
                        <div class="total-breakdown" id="total-breakdown">Inscripción ($600) + Plan ($1,000)</div>
                    </div>
                    
                    <div class="bank-details">
                        <div class="bank-row">
                            <span class="bank-label">Banco</span>
                            <span class="bank-value">HSBC</span>
                        </div>
                        <div class="bank-row">
                            <span class="bank-label">Titular</span>
                            <span class="bank-value">Arturo Vargas García</span>
                        </div>
                        <div class="bank-row">
                            <span class="bank-label">CLABE</span>
                            <div style="display: flex; align-items: center;">
                                <span class="bank-value" id="clabe-text">021680065858955482</span>
                                <button class="copy-btn" onclick="copyToClipboard('021680065858955482', this)">Copiar</button>
                            </div>
                        </div>
                        <div class="bank-row">
                            <span class="bank-label">Tarjeta</span>
                            <div style="display: flex; align-items: center;">
                                <span class="bank-value" id="card-text">4213 1660 3334 0237</span>
                                <button class="copy-btn" onclick="copyToClipboard('4213 1660 3334 0237', this)">Copiar</button>
                            </div>
                        </div>
                        <div class="bank-row">
                            <span class="bank-label">Monto</span>
                            <span class="bank-value" id="payment-amount" style="color: var(--red); font-size: 1.3rem;">$1,000</span>
                        </div>
                    </div>
                    
                    <div class="whatsapp-section">
                        <h4>✓ Enviar Comprobante</h4>
                        <p>Una vez realizado el pago, envía tu comprobante por WhatsApp:</p>
                        <a href="https://wa.me/524421387289" target="_blank" class="whatsapp-btn">
                            <span>📱 Enviar por WhatsApp</span>
                        </a>
                    </div>
                    
                    <div class="nav-buttons">
                        <button class="nav-btn secondary" onclick="goToStep(2)">Atrás</button>
                        <button class="nav-btn primary" onclick="closeBooking()">Finalizar</button>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <div class="toast" id="toast">¡Copiado al portapapeles!</div>

    <script>
        const INSCRIPTION_COST = 600;

        let bookingState = {
            plan: '',
            classes: '',
            price: 0,
            day: '',
            time: ''
        };

        function toggleMenu() {
            document.getElementById('navLinks').classList.toggle('active');
        }

        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                if (this.getAttribute('href').startsWith('#')) {
                    e.preventDefault();
                    document.querySelector(this.getAttribute('href')).scrollIntoView({
                        behavior: 'smooth'
                    });
                    document.getElementById('navLinks').classList.remove('active');
                }
            });
        });

        const observerOptions = {
            threshold: 0.1,
            rootMargin: '0px 0px -50px 0px'
        };

        const observer = new IntersectionObserver((entries) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    entry.target.classList.add('visible');
                }
            });
        }, observerOptions);

        document.querySelectorAll('.fade-in').forEach(el => observer.observe(el));

        window.addEventListener('scroll', () => {
            const nav = document.querySelector('nav');
            if (window.scrollY > 50) {
                nav.style.background = 'rgba(10, 10, 10, 0.98)';
            } else {
                nav.style.background = 'rgba(10, 10, 10, 0.95)';
            }
        });

        function openBooking(plan, classes, price) {
            bookingState = { plan, classes, price, day: '', time: '' };
            
            document.querySelectorAll('.step').forEach((step, index) => {
                step.classList.remove('active', 'completed');
                if (index === 0) step.classList.add('active');
            });
            
            document.querySelectorAll('.step-container').forEach(container => {
                container.classList.remove('active');
            });
            document.getElementById('container-step1').classList.add('active');
            
            document.querySelectorAll('.day-btn').forEach(btn => btn.classList.remove('selected'));
            document.querySelectorAll('.time-btn').forEach(btn => btn.classList.remove('selected'));
            document.getElementById('btn-step1').disabled = true;
            document.getElementById('btn-step2').disabled = true;
            
            document.getElementById('bookingModal').classList.add('active');
            document.body.style.overflow = 'hidden';
        }

        function closeBooking() {
            document.getElementById('bookingModal').classList.remove('active');
            document.body.style.overflow = '';
        }

        function selectDay(day) {
            bookingState.day = day;
            document.querySelectorAll('.day-btn').forEach(btn => btn.classList.remove('selected'));
            event.target.classList.add('selected');
            document.getElementById('btn-step1').disabled = false;
        }

        function selectTime(time) {
            bookingState.time = time;
            document.querySelectorAll('.time-btn').forEach(btn => btn.classList.remove('selected'));
            event.target.classList.add('selected');
            document.getElementById('btn-step2').disabled = false;
        }

        function goToStep(step) {
            document.querySelectorAll('.step').forEach((el, index) => {
                el.classList.remove('active', 'completed');
                if (index < step - 1) {
                    el.classList.add('completed');
                } else if (index === step - 1) {
                    el.classList.add('active');
                }
            });
            
            document.querySelectorAll('.step-container').forEach(container => {
                container.classList.remove('active');
            });
            document.getElementById(`container-step${step}`).classList.add('active');
            
            if (step === 3) {
                const total = bookingState.price + INSCRIPTION_COST;
                const summaryText = `Plan: ${bookingState.plan} - ${bookingState.classes} ($${bookingState.price.toLocaleString()})<br>Día: ${bookingState.day} a las ${bookingState.time}`;
                document.getElementById('summary-text').innerHTML = summaryText;
                document.getElementById('payment-amount').textContent = `$${bookingState.price.toLocaleString()}`;
                document.getElementById('total-amount').textContent = `$${total.toLocaleString()}`;
                document.getElementById('total-breakdown').textContent = `Inscripción ($${INSCRIPTION_COST.toLocaleString()}) + Plan ($${bookingState.price.toLocaleString()})`;
            }
        }

        function verifyAvailability() {
            if (!bookingState.day || !bookingState.time) {
                showToast('Por favor selecciona día y hora primero');
                return false;
            }
            
            const message = `Hola, me gustaría verificar disponibilidad para Round Ride el ${bookingState.day} a las ${bookingState.time}. ¿Hay cupo disponible?`;
            const whatsappUrl = `https://wa.me/524421387289?text=${encodeURIComponent(message)}`;
            
            window.open(whatsappUrl, '_blank');
            return false;
        }

        function copyToClipboard(text, btn) {
            navigator.clipboard.writeText(text.replace(/\s/g, '')).then(() => {
                btn.textContent = '✓ Copiado';
                btn.classList.add('copied');
                showToast('¡Copiado al portapapeles!');
                setTimeout(() => {
                    btn.textContent = 'Copiar';
                    btn.classList.remove('copied');
                }, 2000);
            }).catch(() => {
                const textarea = document.createElement('textarea');
                textarea.value = text.replace(/\s/g, '');
                document.body.appendChild(textarea);
                textarea.select();
                document.execCommand('copy');
                document.body.removeChild(textarea);
                showToast('¡Copiado al portapapeles!');
            });
        }

        function showToast(message) {
            const toast = document.getElementById('toast');
            toast.textContent = message;
            toast.classList.add('show');
            setTimeout(() => {
                toast.classList.remove('show');
            }, 3000);
        }

        document.addEventListener('keydown', (e) => {
            if (e.key === 'Escape') {
                closeBooking();
            }
        });

        document.getElementById('bookingModal').addEventListener('click', (e) => {
            if (e.target === document.getElementById('bookingModal')) {
                closeBooking();
            }
        });
    </script>
</body>
</html>
