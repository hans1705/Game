<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>ONE TV DIRETAS - TIKUS BERDASI</title>
  <style>
    body {
      margin: 0;
      padding: 20px;
      background: black;
      color: #00ff00;
      font-family: 'Courier New', monospace;
    }

    .warning {
      background: red;
      color: white;
      padding: 12px;
      font-size: 1.5em;
      text-align: center;
      font-weight: bold;
      animation: flicker 0.6s infinite alternate;
    }

    @keyframes flicker {
      0% { opacity: 1; }
      100% { opacity: 0.6; }
    }

    .anonymous {
      text-align: center;
      margin-top: 20px;
      white-space: pre;
      color: #00ffcc;
      font-weight: bold;
      font-size: 1.2em;
    }

    .headline {
      color: red;
      font-size: 2em;
      text-shadow: 1px 1px #00ffff;
      margin: 30px 0 10px;
      text-align: center;
    }

    .news-content {
      background-color: rgba(255, 255, 255, 0.05);
      border: 2px solid lime;
      padding: 20px;
      margin-bottom: 20px;
      opacity: 0;
      transition: opacity 2s ease-in;
    }

    .news-content.show {
      opacity: 1;
    }

    .quote {
      margin-top: 20px;
      padding: 10px;
      border-left: 5px solid #00ffff;
      font-style: italic;
      color: #00ffff;
    }

    .footer {
      position: fixed;
      bottom: 0;
      background: yellow;
      color: black;
      width: 100%;
      padding: 8px;
      font-weight: bold;
      text-align: center;
      animation: scroll 15s linear infinite;
    }

    @keyframes scroll {
      0% { transform: translateX(100%); }
      100% { transform: translateX(-100%); }
    }

    .hack-btn {
      display: block;
      margin: 30px auto;
      padding: 15px 30px;
      background: #00ff00;
      color: black;
      border: none;
      font-size: 1.2em;
      font-weight: bold;
      cursor: pointer;
      animation: flicker 1s infinite alternate;
    }

    .glitch {
      color: red;
      text-align: center;
      font-size: 1.5em;
      letter-spacing: 2px;
      animation: glitch 0.3s infinite;
    }

    @keyframes glitch {
      0% { transform: translate(0); }
      25% { transform: translate(-2px, 2px); }
      50% { transform: translate(2px, -1px); }
      75% { transform: translate(-1px, 1px); }
      100% { transform: translate(0); }
    }
  </style>
</head>
<body>

  <div class="warning">🚨 ONE TV DIRETAS – SIARAN DARURAT</div>

  <div class="anonymous">{::}==[ ANONYMOUS BROADCAST ]=={::}</div>

  <div class="headline glitch">🧨 TIKUS BERDASI MENGGEROGOTI NEGERI</div>

  <button class="hack-btn" onclick="startHack()">💣 MULAI PERETASAN</button>

  <div id="news" class="news-content">
    <p>📡 <strong>BREAKING:</strong> Siaran utama ONE TV telah diambil alih oleh entitas tak dikenal. Layar dipenuhi glitch dan suara bising digital.</p>

    <p>🐀 “Kami tidak akan diam saat keadilan diinjak-injak. Tikus berdasi berpesta di istana, rakyat kelaparan di gang sempit. Sila kelima? Mati!”</p>

    <p>💰 “Pajak, pajak, dan pajak! Tapi di mana keadilan? Rakyat disuruh hemat, elit pesta pora di luar negeri. Hancurnya nurani, naiknya pajak, dan kembalinya penjajahan gaya baru.”</p>

    <p>🏴‍☠️ “Kami bukan sekadar peretas. Kami adalah suara generasi baru. Kami adalah para bajak laut yang haus keadilan. Kami adalah <strong>One Piece Indonesia</strong> – semangat kebebasan di negeri yang terkekang.”</p>

    <p>🎌 Di tengah kota, muncul mural bendera bajak laut. Di sosial media, video pemuda membakar topeng tikus berdasi jadi viral. Gerakan ini tumbuh... dan melawan.</p>

    <div class="quote">
      “Kami adalah Anonymous. Kami adalah harapan yang kalian bunuh. Kami tidak memaafkan. Kami tidak melupakan. Bersiaplah… revolusi dimulai dari layar ini.”
    </div>
  </div>

  <div class="footer">
    📺 ONE PIECE INDONESIA: RAKYAT BERDAULAT, TIKUS TERSINGKIRKAN | #BangkitPemuda
  </div>

  <script>
    function startHack() {
      const news = document.getElementById("news");
      news.classList.add("show");

      // Tambahkan efek glitch atau bunyi jika mau
      alert("💥 Sistem keamanan ONE TV telah dikunci.\n🔓 Tikus Berdasi... Kami datang.");
    }
  </script>

</body>
</html>
