
<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Monochrome Floral</title>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  background: #000;
  color: #fff;
  min-height: 100vh;
  overflow: hidden;
  display: flex;
  justify-content: center;
  align-items: center;
  font-family: Georgia, serif;
}

.container {
  width: 100%;
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  position: relative;
}

.flower {
  position: relative;
  width: 220px;
  height: 220px;
  animation: sway 5s ease-in-out infinite alternate;
}

.petal {
  position: absolute;
  width: 58px;
  height: 105px;
  left: 81px;
  top: 5px;
  transform-origin: 50% 100%;
  border: 1px solid rgba(255,255,255,.85);
  background: rgba(255,255,255,.07);
  border-radius: 50% 50% 45% 45%;
  animation: bloom 5s ease-in-out infinite;
  animation-delay: var(--delay);
}

.petal:nth-child(1) { --angle: 0deg; }
.petal:nth-child(2) { --angle: 45deg; }
.petal:nth-child(3) { --angle: 90deg; }
.petal:nth-child(4) { --angle: 135deg; }
.petal:nth-child(5) { --angle: 180deg; }
.petal:nth-child(6) { --angle: 225deg; }
.petal:nth-child(7) { --angle: 270deg; }
.petal:nth-child(8) { --angle: 315deg; }

.petal {
  transform: rotate(var(--angle)) scale(0);
}

.center {
  position: absolute;
  width: 20px;
  height: 20px;
  background: #fff;
  border-radius: 50%;
  top: 100px;
  left: 100px;
  animation: centerBloom 5s ease-in-out infinite;
}

@keyframes bloom {
  0%, 10% {
    transform: rotate(var(--angle)) scale(0);
    opacity: 0;
  }
  45%, 75% {
    transform: rotate(var(--angle)) scale(1);
    opacity: 1;
  }
  100% {
    transform: rotate(var(--angle)) scale(0);
    opacity: 0;
  }
}

@keyframes centerBloom {
  0%, 15% {
    transform: scale(0);
    opacity: 0;
  }
  45%, 75% {
    transform: scale(1);
    opacity: 1;
  }
  100% {
    transform: scale(0);
    opacity: 0;
  }
}

@keyframes sway {
  from { transform: rotate(-4deg); }
  to { transform: rotate(4deg); }
}

/* Falling petals */

.falling {
  position: absolute;
  top: -20px;
  width: 8px;
  height: 15px;
  background: white;
  border-radius: 50%;
  opacity: 0;
  animation: falling 10s linear infinite;
  left: var(--x);
  animation-delay: var(--delay);
}

@keyframes falling {
  0% {
    transform: translate(0, -10vh) rotate(0);
    opacity: 0;
  }
  15% { opacity: .7; }
  85% { opacity: .5; }
  100% {
    transform: translate(var(--drift), 110vh) rotate(360deg);
    opacity: 0;
  }
}

/* Closing text */

.message {
  margin-top: 65px;
  text-align: center;
  padding: 0 20px;
  animation: appear 3s ease forwards;
  opacity: 0;
}

.message p {
  font-size: clamp(16px, 2.5vw, 25px);
  font-style: italic;
  line-height: 1.8;
  letter-spacing: .04em;
}

.message small {
  display: block;
  margin-top: 22px;
  font-size: 12px;
  letter-spacing: .2em;
  color: #999;
  font-family: Arial, sans-serif;
}

@keyframes appear {
  from {
    opacity: 0;
    transform: translateY(15px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

@media (max-width: 600px) {
  .flower {
    transform: scale(.8);
  }

  .message p {
    font-size: 17px;
  }
}

@media (prefers-reduced-motion: reduce) {
  .petal, .center, .falling, .flower, .message {
    animation: none;
  }

  .petal {
    transform: rotate(var(--angle)) scale(1);
    opacity: 1;
  }

  .center {
    opacity: 1;
  }

  .message {
    opacity: 1;
  }

  .falling {
    display: none;
  }
}
</style>
</head>

<body>

<div class="container">

  <!-- FLOWER -->
  <div class="flower">
    <div class="petal" style="--delay:0s"></div>
    <div class="petal" style="--delay:.1s"></div>
    <div class="petal" style="--delay:.2s"></div>
    <div class="petal" style="--delay:.3s"></div>
    <div class="petal" style="--delay:.4s"></div>
    <div class="petal" style="--delay:.5s"></div>
    <div class="petal" style="--delay:.6s"></div>
    <div class="petal" style="--delay:.7s"></div>
    <div class="center"></div>
  </div>

  <!-- FALLING PETALS -->
  <div class="falling" style="--x:8%;--delay:0s;--drift:60px"></div>
  <div class="falling" style="--x:20%;--delay:-3s;--drift:-40px"></div>
  <div class="falling" style="--x:35%;--delay:-6s;--drift:50px"></div>
  <div class="falling" style="--x:55%;--delay:-2s;--drift:-60px"></div>
  <div class="falling" style="--x:70%;--delay:-5s;--drift:45px"></div>
  <div class="falling" style="--x:88%;--delay:-8s;--drift:-50px"></div>

  <!-- CLOSING MESSAGE -->
  <div class="message">
    <p>Aku tidak perlu memenangkan apa yang bukan milikku</p>
    <small>LET'S CONNECT AND WORK TOGETHER</small>
  </div>

</div>

</body>
</html>

