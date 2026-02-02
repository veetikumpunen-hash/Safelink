Open link
[safe.html](https://github.com/user-attachments/files/25018619/safe.html)
<!DOCTYPE html>
<html lang="fi">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>safe.link</title>
  <style>
    body {
      font-family: system-ui, -apple-system, Segoe UI, Roboto, sans-serif;
      background:#0f0f14;
      color:#fff;
      display:flex;
      align-items:center;
      justify-content:center;
      min-height:100vh;
    }
    .card {
      background:#171722;
      padding:20px;
      border-radius:16px;
      box-shadow:0 10px 30px rgba(0,0,0,.4);
      max-width:420px;
      width:100%;
      text-align:center;
      position: relative;
    }
    img {
      max-width:100%;
      border-radius:12px;
    }
    .buttons {
      position: relative;
      height: 80px;
      margin-top: 16px;
    }
    button {
      padding:10px 18px;
      border-radius:999px;
      border:none;
      font-size:16px;
      cursor:pointer;
      position: absolute;
      transition: transform 0.2s ease, opacity 0.2s ease;
    }
    #yes {
      background:#4caf50;
      color:#0b2;
      left: 50%;
      transform: translateX(-50%);
    }
    #no {
      background:#e53935;
      color:#fff;
      left: 50%;
      top: 40px;
      transform: translateX(-50%);
    }
  </style>
</head>
<body>
  <div class="card">
    <img src="valentine.jpeg" alt="Valentine image">
    <div class="buttons">
      <button id="yes">joo</button>
      <button id="no">ei</button>
    </div>
  </div>

  <script>
    const yes = document.getElementById("yes");
    const no = document.getElementById("no");

    // "ei" katoaa kun yritetään painaa
    no.addEventListener("mouseenter", () => {
      no.style.opacity = "0";
      setTimeout(() => no.style.display = "none", 150);
    });

    // "joo" pomppaa
    yes.addEventListener("mouseenter", () => {
      const x = Math.random() * 120 - 60;
      const y = Math.random() * 40 - 20;
      yes.style.transform = `translate(${x}px, ${y}px)`;
    });

    yes.addEventListener("click", () => {
      alert("🥰 JOO!!");
    });
  </script>
</body>
</html>
