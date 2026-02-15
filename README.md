<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>سنگ کاغذ قیچی</title>
    <script src="https://telegram.org/js/telegram-web-app.js"></script>
    <style>
        body { font-family: Tahoma, sans-serif; background: #1a1a1a; color: white; text-align: center; padding: 20px; }
        .screen { display: none; }
        .active { display: block; }
        .loader { border: 5px solid #f3f3f3; border-top: 5px solid #3498db; border-radius: 50%; width: 50px; height: 50px; animation: spin 2s linear infinite; margin: 20px auto; }
        @keyframes spin { 0% { transform: rotate(0deg); } 100% { transform: rotate(360deg); } }
        .btn { padding: 15px 30px; font-size: 18px; border-radius: 10px; border: none; cursor: pointer; margin: 10px; }
        .choice-btn { font-size: 40px; padding: 20px; background: #333; }
    </style>
</head>
<body>

    <div id="start-screen" class="screen active">
        <h2>آماده‌ای؟</h2>
        <button class="btn" style="background: #27ae60; color: white;" onclick="startSearch()">🔎 پیدا کردن حریف آنلاین</button>
    </div>

    <div id="loading-screen" class="screen">
        <h2>در حال جستجوی حریف...</h2>
        <div class="loader"></div>
        <p id="timer">زمان باقی‌مانده: ۱۳۰ ثانیه</p>
    </div>

    <div id="game-screen" class="screen">
        <h2>حریف پیدا شد!</h2>
        <p>یکی را انتخاب کنید:</p>
        <button class="btn choice-btn" onclick="makeChoice('سنگ')">✊</button>
        <button class="btn choice-btn" onclick="makeChoice('کاغذ')">✋</button>
        <button class="btn choice-btn" onclick="makeChoice('قیچی')">✌️</button>
    </div>

    <script>
        const tg = window.Telegram.WebApp;
        tg.expand();

        let timeLeft = 130;

        function startSearch() {
            showScreen('loading-screen');
            let countdown = setInterval(() => {
                timeLeft--;
                document.getElementById('timer').innerText = `زمان باقی‌مانده: ${timeLeft} ثانیه`;
                
                if (timeLeft <= 0) {
                    clearInterval(countdown);
                    tg.sendData("مساوی - حریف پیدا نشد");
                    tg.close();
                }

                // شبیه‌سازی پیدا شدن حریف بعد از ۳ ثانیه (در پروژه واقعی این باید به سرور وصل بشه)
                if (timeLeft == 127) {
                    clearInterval(countdown);
                    showScreen('game-screen');
                }
            }, 1000);
        }

        function makeChoice(choice) {
            tg.sendData(`انتخاب من: ${choice}`);
            tg.close();
        }

        function showScreen(id) {
            document.querySelectorAll('.screen').forEach(s => s.classList.remove('active'));
            document.getElementById(id).classList.add('active');
        }
    </script>
</body>
</html>
