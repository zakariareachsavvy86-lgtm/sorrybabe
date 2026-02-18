<!DOCTYPE html>
<html lang="bn">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>লক্ষ্মীটি মাফ করে দাও ❤️</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Hind+Siliguri:wght@400;600;700&display=swap');
        
        body {
            font-family: 'Hind Siliguri', sans-serif;
            background-color: #fff5f5;
            background-image: radial-gradient(#fecdd3 0.5px, transparent 0.5px);
            background-size: 20px 20px;
        }

        .glass-card {
            background: rgba(255, 255, 255, 0.9);
            backdrop-filter: blur(10px);
            border: 1px solid rgba(255, 192, 203, 0.3);
        }

        .floating-heart {
            position: fixed;
            pointer-events: none;
            z-index: 0;
            animation: floatUp 4s ease-in infinite;
            opacity: 0.6;
        }

        @keyframes floatUp {
            0% { transform: translateY(100vh) rotate(0deg); opacity: 1; }
            100% { transform: translateY(-10vh) rotate(360deg); opacity: 0; }
        }

        .pulse {
            animation: pulse 2s infinite;
        }

        @keyframes pulse {
            0%, 100% { transform: scale(1); }
            50% { transform: scale(1.05); }
        }
    </style>
</head>
<body class="min-h-screen flex items-center justify-center p-6">
    <div id="hearts-container"></div>

    <div class="glass-card max-w-md w-full p-8 rounded-3xl shadow-2xl text-center relative z-10 border-t-4 border-rose-400">
        
        <!-- Emoji & Header -->
        <div id="header-section">
            <div id="emoji" class="text-7xl mb-4 transition-all duration-300">🙇‍♂️</div>
            <h1 class="text-3xl font-bold text-rose-600 mb-2">লক্ষ্মীটি, রাগ করে থেকো না!</h1>
            <p id="sub-text" class="text-gray-600 text-lg mb-8">আমি জানি আমি ভুল করেছি, প্লিজ আমাকে একটা সুযোগ দাও।</p>
        </div>

        <!-- Interaction Buttons -->
        <div id="action-section" class="space-y-4">
            <button id="yes-btn" onclick="accept()" class="bg-rose-500 hover:bg-rose-600 text-white w-full py-4 rounded-2xl font-bold text-xl shadow-lg transform transition-all active:scale-95 flex items-center justify-center gap-2">
                <span>হ্যাঁ, মাফ করে দিলাম ❤️</span>
            </button>
            
            <button id="no-btn" onclick="tryNo()" class="bg-white border-2 border-rose-200 text-rose-400 w-full py-3 rounded-2xl font-semibold text-lg hover:bg-rose-50 transition-all">
                না, করব না 😤
            </button>
        </div>

        <!-- Success Message -->
        <div id="success-section" class="hidden animate-fade-in">
            <div class="text-8xl mb-4">🥰</div>
            <h2 class="text-3xl font-bold text-rose-600 mb-4">আমি জানতাম!</h2>
            <div class="bg-rose-50 p-6 rounded-2xl text-gray-700 leading-relaxed text-lg border border-rose-100">
                <p>তুমি পৃথিবীর সবচাইতে মিষ্টি মানুষ। তোমার এই হাসিটাই আমি সবসময় দেখতে চাই।</p>
                <div class="mt-4 font-bold text-rose-500 italic">"তোমাকে অনেক ভালোবাসি!"</div>
            </div>
            <!-- কাল ঘুরতে যাওয়ার লাইনটি সরিয়ে দেওয়া হয়েছে -->
        </div>
    </div>

    <script>
        let noCount = 0;
        const subText = document.getElementById('sub-text');
        const yesBtn = document.getElementById('yes-btn');
        const noBtn = document.getElementById('no-btn');
        const emoji = document.getElementById('emoji');

        const emotionalMessages = [
            "প্লিজ এমন করো না...",
            "একবার শুধু আমার দিকে তাকাও 🥺",
            "আমি কান ধরছি, আর হবে না!",
            "বড্ড কষ্ট হচ্ছে আমার...",
            "তুমি কি সত্যিই আমাকে কাঁদাবে? 😭"
        ];

        function tryNo() {
            noCount++;
            
            // Change text and emoji
            if (noCount <= emotionalMessages.length) {
                subText.innerText = emotionalMessages[noCount - 1];
                emoji.innerText = '😿';
            } else {
                subText.innerText = "আর কতবার 'না' বলবে? মাফ করেই দাও না!";
                emoji.innerText = '😭';
            }

            // Make Yes button bigger and more enticing
            const currentScale = 1 + (noCount * 0.15);
            yesBtn.style.transform = `scale(${currentScale})`;
            yesBtn.style.backgroundColor = `rgb(${244 - noCount*10}, 63, 94)`; // Darker rose
            
            // Slowly fade the No button
            const currentOpacity = 1 - (noCount * 0.15);
            if (currentOpacity > 0.1) {
                noBtn.style.opacity = currentOpacity;
            } else {
                noBtn.style.display = 'none'; // Hide if ignored too many times
            }
        }

        function accept() {
            document.getElementById('header-section').classList.add('hidden');
            document.getElementById('action-section').classList.add('hidden');
            document.getElementById('success-section').classList.remove('hidden');
            
            // Celebration effect
            for(let i = 0; i < 40; i++) {
                setTimeout(spawnHeart, i * 100);
            }
        }

        function spawnHeart() {
            const container = document.getElementById('hearts-container');
            const heart = document.createElement('div');
            heart.classList.add('floating-heart');
            heart.innerHTML = ['❤️', '💖', '🌸', '✨', '🌹'][Math.floor(Math.random() * 5)];
            heart.style.left = Math.random() * 100 + 'vw';
            heart.style.fontSize = (Math.random() * 20 + 20) + 'px';
            heart.style.animationDuration = (Math.random() * 2 + 3) + 's';
            
            container.appendChild(heart);
            setTimeout(() => heart.remove(), 4000);
        }

        // Periodic subtle hearts
        setInterval(spawnHeart, 800);
    </script>
</body>
</html>

# sorrybabe
