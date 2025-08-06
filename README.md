<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Operación Hague Date</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Inter', sans-serif;
            background-color: #f0f4f8; /* Light blue-gray background */
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            padding: 20px;
            box-sizing: border-box;
        }
        .card-container {
            max-width: 600px;
            width: 100%;
            background-color: #ffffff;
            border-radius: 20px;
            box-shadow: 0 10px 25px rgba(0, 0, 0, 0.1);
            overflow: hidden;
            border: 1px solid #e2e8f0; /* Light border */
        }
        .header-bg {
            background: linear-gradient(135deg, #f68a60 0%, #f14a1a 100%); /* Orange-red gradient for a new feel */
            padding: 30px;
            text-align: center;
            color: white;
            border-top-left-radius: 20px;
            border-top-right-radius: 20px;
        }
        .content-section {
            padding: 30px;
            color: #334155; /* Darker text for readability */
        }
        .mission-item {
            display: flex;
            align-items: flex-start;
            margin-bottom: 15px;
        }
        .mission-icon {
            font-size: 1.8rem;
            margin-right: 15px;
            color: #f14a1a; /* Orange-red icon color */
            flex-shrink: 0;
        }
        .mission-text {
            flex-grow: 1;
        }
        .mission-text p {
            margin: 0;
            line-height: 1.6;
        }
        .highlight {
            font-weight: 600;
            color: #b91c1c; /* Even darker red for highlights */
        }
        .footer-cta {
            background-color: #fee2e2; /* Lighter red for CTA background */
            padding: 25px 30px;
            text-align: center;
            border-bottom-left-radius: 20px;
            border-bottom-right-radius: 20px;
        }
        .footer-cta p {
            font-size: 1.15rem;
            font-weight: 600;
            color: #b91c1c;
            margin-bottom: 15px;
        }
        .accept-button {
            display: inline-block;
            background-color: #22c55e; /* Green button */
            color: white;
            padding: 12px 30px;
            border-radius: 10px;
            text-decoration: none;
            font-weight: 700;
            transition: background-color 0.3s ease, transform 0.2s ease;
            box-shadow: 0 4px 10px rgba(34, 197, 94, 0.3);
        }
        .accept-button:hover {
            background-color: #16a34a; /* Darker green on hover */
            transform: translateY(-2px);
        }
        .emoji {
            font-size: 1.2em; /* Adjust emoji size */
        }
    </style>
</head>
<body>
    <div class="card-container">
        <!-- Header Section -->
        <div class="header-bg">
            <h1 class="text-4xl font-extrabold mb-2">Operation Hague Date</h1>
            <!-- Removed: <p class="text-xl font-medium opacity-90">Tu invitación a una aventura inolvidable</p> -->
        </div>

        <!-- Content Section -->
        <div class="content-section">
            <div class="mission-item">
                <span class="mission-icon">🎒</span>
                <div class="mission-text">
                    <p class="text-lg font-bold">Mission Briefing: <span class="highlight">Operation Hague Date</span></p>
                </div>
            </div>

            <div class="mission-item">
                <span class="mission-icon">📍</span>
                <div class="mission-text">
                    <p class="text-lg font-bold">Meet-up Point: <span class="highlight">The Hague</span></p>
                </div>
            </div>

            <div class="mission-item">
                <span class="mission-icon">🕐</span>
                <div class="mission-text">
                    <p class="text-lg font-bold">Time: <span class="highlight">1:00 PM</span></p>
                </div>
            </div>

            <div class="mission-item">
                <span class="mission-icon">🎯</span>
                <div class="mission-text">
                    <p class="text-lg font-bold">Objective: <span class="highlight">Build, taste, stroll, laugh… and repeat</span></p>
                </div>
            </div>

            <hr class="my-6 border-t-2 border-gray-200 rounded-full">

            <!-- Mission Details -->
            <div class="mb-5">
                <h2 class="text-2xl font-bold mb-3 text-gray-700">Mission Details:</h2>
                <div class="mission-item">
                    <span class="mission-icon">🧱</span>
                    <div class="mission-text">
                        <p><span class="font-bold">Mission 1: The First Bloom</span></p>
                        <p class="text-sm text-gray-600">📍 <span class="highlight">The Boardroom Boardgames Café</span></p>
                        <p class="text-sm text-gray-600">Assemble the first part of a LEGO flower 🌸</p>
                        <p class="text-sm text-gray-600">Enjoy games, coffee, and good conversation 🎲☕</p>
                    </div>
                </div>
                <div class="mission-item">
                    <span class="mission-icon">🍣</span>
                    <div class="mission-text">
                        <p><span class="font-bold">Mission 2: Unlimited Delicacy</span></p>
                        <p class="text-sm text-gray-600">📍 <span class="highlight">Dozo Sushi</span></p>
                        <p class="text-sm text-gray-600">Objective: sushi all-you-can-eat</p>
                        <p class="text-sm text-gray-600">Reservation: 4:00 PM</p>
                    </div>
                </div>
                <div class="mission-item">
                    <span class="mission-icon">🚶‍♀️</span>
                    <div class="mission-text">
                        <p><span class="font-bold">Mission 3: Sweet Recon Stroll</span></p>
                        <p class="text-sm text-gray-600">Walk from Dozo to <span class="highlight">Qookie Ice Cream & Cookies</span> 🍦</p>
                        <p class="text-sm text-gray-600">Your favorite ice cream</p>
                    </div>
                </div>
                <div class="mission-item">
                    <span class="mission-icon">🎲</span>
                    <div class="mission-text">
                        <p><span class="font-bold">Mission 4: Final Bloom + Board Battle</span></p>
                        <p class="text-sm text-gray-600">📍 Back to <span class="highlight">The Boardroom</span></p>
                        <p class="text-sm text-gray-600">Play a final board game (co-op or face-off)</p>
                    </div>
                </div>
            </div>

            <hr class="my-6 border-t-2 border-gray-200 rounded-full">

            <!-- Recommendations Section -->
            <div class="mb-5">
                <h2 class="text-2xl font-bold mb-3 text-gray-700">What to bring:</h2>
                <ul class="list-none p-0 m-0 text-lg">
                    <li class="mb-2"><span class="emoji">🤔</span> A curious spirit</li>
                    <li class="mb-2"><span class="emoji">🍽️</span> A healthy appetite</li>
                </ul>
            </div>
        </div>

        <!-- Call to Action Footer -->
        <div class="footer-cta">
            <p>💛 Do you accept this mission?</p>
            <a href="#" class="accept-button">Yes, I accept!</a>
        </div>
    </div>
</body>
</html>
