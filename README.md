<!DOCTYPE html>
<html lang="uz">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="theme-color" content="#667eea">
    <title>O'zbek Ovozli Yordamchi</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        body {
            font-family: Arial, sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            display: flex;
            flex-direction: column;
            color: white;
        }
        .header {
            padding: 20px;
            text-align: center;
            background: rgba(0,0,0,0.3);
        }
        .time {
            font-size: 48px;
            font-weight: bold;
            margin: 20px;
            text-align: center;
        }
        .date {
            font-size: 18px;
            text-align: center;
            opacity: 0.9;
        }
        .main {
            flex: 1;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            padding: 20px;
        }
        .mic-btn {
            width: 150px;
            height: 150px;
            border-radius: 50%;
            background: rgba(255,255,255,0.3);
            border: 4px solid white;
            font-size: 60px;
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
            transition: all 0.3s;
        }
        .mic-btn:active {
            transform: scale(0.9);
        }
        .mic-btn.listening {
            background: rgba(255,100,100,0.5);
            animation: pulse 1s infinite;
        }
        @keyframes pulse {
            0%, 100% { transform: scale(1); }
            50% { transform: scale(1.1); }
        }
        .status {
            margin-top: 30px;
            font-size: 18px;
            text-align: center;
            min-height: 30px;
        }
        .response {
            background: rgba(0,0,0,0.3);
            margin: 20px;
            padding: 20px;
            border-radius: 15px;
            display: none;
        }
        .buttons {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 10px;
            padding: 20px;
            background: rgba(0,0,0,0.2);
        }
        .btn {
            background: rgba(255,255,255,0.2);
            border: none;
            color: white;
            padding: 15px;
            border-radius: 10px;
            font-size: 14px;
            cursor: pointer;
        }
        .btn:active {
            background: rgba(255,255,255,0.4);
        }
    </style>
</head>
<body>
    <div class="header">
        <h1>🎤 O'zbek Ovozli Yordamchi</h1>
    </div>
    
    <div class="time" id="time">00:00</div>
    <div class="date" id="date">Loading...</div>
    
    <div class="main">
        <div class="mic-btn" id="micBtn">🎙️</div>
        <div class="status" id="status">Tugmani bosing va gapiring</div>
    </div>
    
    <div class="response" id="response"></div>
    
    <div class="buttons">
        <button class="btn" onclick="ask('Soat necha?')">⏰ Vaqt</button>
        <button class="btn" onclick="ask('Bugun qanday kun?')">📅 Sana</button>
        <button class="btn" onclick="ask('Hazil ayt')">😄 Hazil</button>
        <button class="btn" onclick="ask('Maslahat ber')">💡 Maslahat</button>
    </div>

    <script>
