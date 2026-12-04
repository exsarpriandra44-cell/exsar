<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Buat Kamu</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      min-height: 100vh;
      display: flex;
      justify-content: center;
      align-items: center;
      background: linear-gradient(135deg, #ffd6e8, #fff0f6);
      font-family: 'Segoe UI', sans-serif;
      padding: 20px;
      overflow: hidden;
    }
    .card {
      background: #ffffff;
      padding: 32px 24px;
      border-radius: 24px;
      max-width: 400px;
      width: 100%;
      text-align: center;
      box-shadow: 0 12px 30px rgba(255, 105, 150, 0.2);
      position: relative;
      z-index: 2;
    }
    h1 { color: #d6336c; font-size: 1.6rem; margin-bottom: 12px; }
    p { color: #555; line-height: 1.6; font-size: 1rem; }
    .btn {
      margin-top: 20px;
      padding: 12px 24px;
      border: none;
      border-radius: 999px;
      background: #ff4d88;
      color: white;
      font-size: 1rem;
      font-weight: 600;
      cursor: pointer;
      transition: transform 0.2s;
    }
    .btn:hover { transform: scale(1.05); }
    .pesan-rahasia {
      display: none;
      margin-top: 20px;
      padding-top: 16px;
      border-top: 1px dashed #ffc2d4;
      animation: fadeIn 0.6s ease;
    }
    .pengirim { margin-top: 12px; font-weight: 600; color: #d6336c; }
    .heart {
      position: fixed;
      bottom: -20px;
      font-size: 20px;
      animation: floatUp 3s linear forwards;
      z-index: 1;
    }
    @keyframes fadeIn { from { opacity: 0; transform: translateY(10px); } to { opacity: 1; transform: translateY(0); } }
    @keyframes floatUp { to { transform: translateY(-110vh); opacity: 0; } }
  </style>
</head>
<body>
  <div class="card">
    <h1>Hai, [Nama Dia] 🌸</h1>
    <p>Ada sesuatu yang mau aku sampaikan ke kamu hari ini.</p>
    <button class="btn" onclick="bukaPesan()">Buka Pesan 💌</button>

    <div class="pesan-rahasia" id="pesan">
      <p>
        Terima kasih ya sudah hadir dan selalu bikin hari-hariku terasa lebih hangat.
        Semoga kamu selalu bahagia, sehat, dan semua hal baik datang ke kamu!
      </p>
      <p class="pengirim">— Dari [Nama Kamu] ❤️</p>
    </div>
  </div>

  <script>
    function bukaPesan() {
      document.getElementById('pesan').style.display = 'block';
      for (let i = 0; i < 18; i++) {
        setTimeout(() => {
          const heart = document.createElement('div');
          heart.className = 'heart';
          heart.textContent = ['💖', '🌸', '✨', '❤️'][Math.floor(Math.random() * 4)];
          heart.style.left = Math.random() * 100 + 'vw';
          document.body.appendChild(heart);
          setTimeout(() => heart.remove(), 3000);
        }, i * 120);
      }
    }
  </script>
</body>
</html>
