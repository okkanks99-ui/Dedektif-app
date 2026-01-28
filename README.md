<!DOCTYPE html>
<html lang="tr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Yoshiba Kanıt Arşivi</title>
    <style>
        body { background: #000; color: #ccc; font-family: 'Courier New', monospace; margin: 0; display: flex; justify-content: center; align-items: center; height: 100vh; overflow: hidden; }
        #phone { width: 340px; height: 620px; background: #111; border: 8px solid #222; border-radius: 35px; position: relative; overflow: hidden; box-shadow: 0 0 40px rgba(255,0,0,0.4); }
        #lock { padding: 40px 20px; text-align: center; height: 100%; display: flex; flex-direction: column; justify-content: center; box-sizing: border-box; background: linear-gradient(180deg, #1a1a1a 0%, #000 100%); }
        .pin-display { font-size: 32px; letter-spacing: 10px; margin: 25px 0; color: #ff0000; height: 40px; text-shadow: 0 0 10px #f00; }
        .keypad { display: grid; grid-template-columns: repeat(3, 1fr); gap: 15px; padding: 10px; }
        .key { background: #222; border: 1px solid #444; color: #fff; padding: 18px; border-radius: 50%; font-size: 22px; cursor: pointer; }
        .key:active { background: #ff0000; color: #000; }
        #gallery { display: none; padding: 15px; height: 100%; overflow-y: auto; background: #0a0a0a; box-sizing: border-box; }
        .header { color: #ff0000; border-bottom: 2px solid #ff0000; padding: 10px 0; margin-bottom: 20px; text-align: center; font-weight: bold; letter-spacing: 2px; }
        .photo-card { background: #1a1a1a; border: 1px solid #333; border-radius: 8px; margin-bottom: 15px; overflow: hidden; }
        .photo-card img { width: 100%; height: auto; display: block; border-bottom: 2px solid #ff0000; }
        .photo-info { padding: 10px; font-size: 11px; color: #aaa; }
    </style>
</head>
<body>
<div id="phone">
    <div id="lock">
        <div style="font-size: 12px; color: #ff0000; margin-bottom: 5px;">RESTRICTED ACCESS</div>
        <div style="font-size: 20px; font-weight: bold; color: #fff;">KIRA YOSHIBA</div>
        <div class="pin-display" id="dots"></div>
        <div class="keypad">
            <script>for(let i=1;i<=9;i++) document.write(`<button class="key" onclick="press(${i})">${i}</button>`);</script>
            <button class="key" onclick="clearP()">C</button>
            <button class="key" onclick="press(0)">0</button>
            <button class="key">#</button>
        </div>
    </div>
    <div id="gallery">
        <div class="header">KANITLAR</div>
        <div class="photo-card">
            <img src="https://images.unsplash.com/photo-1507842217343-583bb7270b66?w=400">
            <div class="photo-info"><b>#01 - Kütüphane:</b> Kira kilitli odada bulundu.</div>
        </div>
        <div class="photo-card">
            <img src="https://images.unsplash.com/photo-1599420186946-7b6fb4e297f0?w=400">
            <div class="photo-info"><b>#02 - Maske:</b> Olay yerindeki gizemli maske.</div>
        </div>
    </div>
</div>
<script>
    let code = "";
    function press(n) {
        if(code.length < 4) {
            code += n;
            document.getElementById('dots').innerText = "*".repeat(code.length);
            if(code === "1988") {
                document.getElementById('lock').style.display = 'none';
                document.getElementById('gallery').style.display = 'block';
            } else if(code.length === 4) {
                setTimeout(clearP, 500);
            }
        }
    }
    function clearP() { code = ""; document.getElementById('dots').innerText = ""; }
</script>
</body>
</html>
