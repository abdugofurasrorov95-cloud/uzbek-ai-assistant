<!DOCTYPE html>
<html lang="uz">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>O'zbek AI Yordamchi</title>
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; }
        body {
            font-family: Arial, sans-serif;
            background: linear-gradient(135deg, #667eea, #764ba2);
            min-height: 100vh;
            display: flex;
            flex-direction: column;
            color: white;
        }
        .header { padding: 20px; text-align: center; background: rgba(0,0,0,0.3); }
        .time { font-size: 48px; font-weight: bold; margin: 20px; text-align: center; }
        .date { font-size: 18px; text-align: center; opacity: 0.9; }
        .main { flex: 1; display: flex; flex-direction: column; align-items: center; justify-content: center; padding: 20px; }
        .mic-btn {
            width: 150px; height: 150px; border-radius: 50%;
            background: rgba(255,255,255,0.3); border: 4px solid white;
            font-size: 60px; cursor: pointer;
            display: flex; align-items: center; justify-content: center;
            transition: 0.3s;
        }
        .mic-btn:active { transform: scale(0.9); }
        .mic-btn.listening { background: rgba(255,100,100,0.5); animation: pulse 1s infinite; }
        @keyframes pulse { 0%, 100% { transform: scale(1); } 50% { transform: scale(1.1); } }
        .status { margin-top: 30px; font-size: 18px; text-align: center; }
        .response { background: rgba(0,0,0,0.3); margin: 20px; padding: 20px; border-radius: 15px; display: none; }
        .buttons { display: grid; grid-template-columns: repeat(2, 1fr); gap: 10px; padding: 20px; }
        .btn { background: rgba(255,255,255,0.2); border: 2px solid white; color: white; padding: 15px; border-radius: 10px; cursor: pointer; }
    </style>
</head>
<body>
    <div class="header"><h1>🎤 O'zbek AI Yordamchi</h1></div>
    <div class="time" id="time">00:00</div>
    <div class="date" id="date">Yuklanmoqda...</div>
    <div class="main">
        <div class="mic-btn" id="mic">🎙️</div>
        <div class="status" id="status">Bosing va gapiring</div>
    </div>
    <div class="response" id="response"></div>
    <div class="buttons">
        <button class="btn" onclick="ask('Soat necha?')">⏰ Vaqt</button>
        <button class="btn" onclick="ask('Bugun qanday kun?')">📅 Sana</button>
        <button class="btn" onclick="ask('Hazil ayt')">😄 Hazil</button>
        <button class="btn" onclick="ask('Maslahat ber')">💡 Fikr</button>
    </div>
    <script>
        const time = document.getElementById('time');
        const date = document.getElementById('date');
        const mic = document.getElementById('mic');
        const status = document.getElementById('status');
        const response = document.getElementById('response');
        
        function updateTime() {
            const now = new Date();
            time.textContent = now.toTimeString().slice(0,5);
            const days = ['Yakshanba', 'Dushanba', 'Seshanba', 'Chorshanba', 'Payshanba', 'Juma', 'Shanba'];
            const months = ['Yanvar', 'Fevral', 'Mart', 'Aprel', 'May', 'Iyun', 'Iyul', 'Avgust', 'Sentabr', 'Oktabr', 'Noyabr', 'Dekabr'];
            date.textContent = days[now.getDay()] + ', ' + now.getDate() + ' ' + months[now.getMonth()];
        }
        updateTime();
        setInterval(updateTime, 1000);
        
        let recognition;
        if ('webkitSpeechRecognition' in window) {
            recognition = new webkitSpeechRecognition();
            recognition.lang = 'ru-RU';
            recognition.onstart = () => {
                mic.classList.add('listening');
                status.textContent = '🎤 Tinglamoqdaman...';
            };
            recognition.onresult = (e) => {
                const text = e.results[0][0].transcript;
                processCommand(text);
            };
            recognition.onend = () => {
                mic.classList.remove('listening');
            };
        }
        
        mic.onclick = () => {
            if (recognition) recognition.start();
            else alert('Ovoz tanish ishlamayapti');
        };
        
        function ask(cmd) {
            status.textContent = 'Siz: ' + cmd;
            processCommand(cmd);
        }
        
        async function processCommand(cmd) {
            const lower = cmd.toLowerCase();
            let resp = '';
            
            if (lower.includes('salom') || lower.includes('привет')) {
                resp = 'Assalomu alaykum! Sizga qanday yordam bera olaman?';
            } else if (lower.includes('soat') || lower.includes('время')) {
                const now = new Date();
                resp = 'Hozir soat ' + now.getHours() + ':' + String(now.getMinutes()).padStart(2,'0');
            } else if (lower.includes('sana') || lower.includes('дата')) {
                const now = new Date();
                const days = ['Yakshanba', 'Dushanba', 'Seshanba', 'Chorshanba', 'Payshanba', 'Juma', 'Shanba'];
                resp = 'Bugun ' + days[now.getDay()] + ', ' + now.getDate() + '-chi kun';
            } else {
                status.textContent = 'Javob tayyorlanmoqda...';
                try {
                    const res = await fetch('https://api.anthropic.com/v1/messages', {
                        method: 'POST',
                        headers: {'Content-Type': 'application/json'},
                        body: JSON.stringify({
                            model: 'claude-sonnet-4-20250514',
                            max_tokens: 500,
                            system: "Sen o'zbek tilida ishlaydigan yordamchisan. Qisqa va aniq javob ber. 2-3 jumlada javob ber.",
                            messages: [{role: 'user', content: cmd}]
                        })
                    });
                    const data = await res.json();
                    resp = data.content[0].text;
                } catch {
                    resp = 'Xatolik yuz berdi. Qaytadan urinib ko\'ring.';
                }
            }
            
            response.style.display = 'block';
            response.textContent = resp;
            status.textContent = 'Bosing va gapiring';
            
            if ('speechSynthesis' in window) {
                const u = new SpeechSynthesisUtterance(resp);
                u.lang = 'ru-RU';
                speechSynthesis.speak(u);
            }
        }
    </script>
</body>
</html>
