
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>For Anjuu ❤️</title>

<style>
* { box-sizing: border-box; }

body {
  margin: 0;
  min-height: 100vh;
  background: linear-gradient(135deg,#ffb6c9,#ff69a6,#c77dff);
  font-family: Georgia, serif;
  color: white;
  display: flex;
  align-items: center;
  justify-content: center;
  overflow-x: hidden;
  text-align: center;
}

.card {
  width: 90%;
  max-width: 430px;
  padding: 35px 22px;
  background: rgba(255,255,255,.17);
  border: 1px solid rgba(255,255,255,.4);
  border-radius: 25px;
  box-shadow: 0 10px 40px #8c245955;
  backdrop-filter: blur(12px);
}

h1 { font-size: 34px; }
p { font-size: 18px; line-height: 1.7; }

.heart {
  font-size: 65px;
  animation: beat 1s infinite;
}

@keyframes beat {
  50% { transform: scale(1.2); }
}

button {
  border: none;
  border-radius: 30px;
  background: white;
  color: #e84383;
  padding: 14px 25px;
  font-size: 16px;
  margin: 8px;
  cursor: pointer;
  font-weight: bold;
}

button:hover { transform: scale(1.05); }

.page { display: none; }
.page.active { display: block; }

.small {
  font-size: 13px;
  opacity: .85;
}

</style>
</head>

<body>

<div class="card">

  <section class="page active" id="page1">
    <div class="heart">❤️</div>
    <h1>Hey Anjuu!</h1>
    <p>I made something special just for you.</p>
    <p>Are you ready for a little surprise?</p>
    <button onclick="showPage(2)">Open My Heart 💗</button>
  </section>

  <section class="page" id="page2">
    <div class="heart">🌹</div>
    <h1>Dear Anjuu</h1>
    <p>Some people make ordinary days feel beautiful.</p>
    <p>And you are one of those special people.</p>
    <button onclick="showPage(3)">Next Surprise ✨</button>
  </section>

  <section class="page" id="page3">
    <div class="heart">🥹</div>
    <h1>A Little Message</h1>
    <p>Your smile can make a difficult day feel a little brighter.</p>
    <p>Never forget how special you are.</p>
    <button onclick="showPage(4)">One More ❤️</button>
  </section>

  <section class="page" id="page4">
    <div class="heart">💌</div>
    <h1>Just For You</h1>
    <p>Anjuu, I don't need a special occasion to tell you that you matter to me.</p>
    <p>I'm glad you're a part of my story. ❤️</p>
    <button onclick="showPage(5)">Final Surprise 🎁</button>
  </section>

  <section class="page" id="page5">
    <div class="heart">💖</div>
    <h1>Thank You, Anjuu!</h1>
    <p>This little website has one simple message:</p>
    <h2>You are truly special! ❤️</h2>
    <p>With lots of love 🌷</p>
    <button onclick="showPage(1)">Read Again ↻</button>
  </section>

  <p class="small">Made with ❤️ specially for Anjuu</p>

</div>

<script>
function showPage(number) {
  document.querySelectorAll(".page").forEach(page => {
    page.classList.remove("active");
  });

  document.getElementById("page" + number)
    .classList.add("active");

  window.scrollTo(0, 0);
}
</script>

</body>
</html>
