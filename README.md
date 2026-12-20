
<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Aku tidak perlu memenangkan apa yang bukan milikku</title>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

html, body {
  width: 100%;
  height: 100%;
  overflow: hidden;
  background: #000;
}

body {
  position: relative;
  min-height: 100vh;
  min-height: 100svh;
  font-family: Georgia, "Times New Roman", serif;
}

/* =========================
   FLOWER CONTAINER
========================= */

.flower {
  position: absolute;
  width: 0;
  height: 0;
  animation: sway 8s ease-in-out infinite alternate;
  transform-origin: center;
  z-index: 2;
}

.flower.main {
  --W: 8vmin;
  --H: 23vmin;
  --O: 0s;

  left: 50%;
  top: 39%;
}

.flower.left {
  --W: 4vmin;
  --H: 11vmin;
  --O: 1.5s;

  left: calc(50% - 27vmin);
  top: 45%;
  animation-duration: 10s;
}

.flower.right {
  --W: 4vmin;
  --H: 11vmin;
  --O: 3s;

  left: calc(50% + 27vmin);
  top: 45%;
  animation-duration: 11s;
  animation-direction: alternate-reverse;
}

/* =========================
   OUTER PETALS
========================= */

.flower i {
  position: absolute;
  display: block;

  width: var(--W);
  height: var(--H);

  left: calc(var(--W) / -2);
  top: calc(var(--H) * -1);

  border: 1px solid rgba(255,255,255,.9);

  background: rgba(255,255,255,.055);

  border-radius: 50% 50% 50% 50% /
               85% 85% 15% 15%;

  transform-origin: 50% 100%;

  transform: rotate(var(--a)) scale(0);

  opacity: 0;

  animation: bloom 12s ease-in-out infinite;

  animation-delay: var(--O);
}

/* =========================
   INNER PETALS
========================= */

.flower i.inner {
  width: calc(var(--W) * .62);
  height: calc(var(--H) * .62);

  left: calc(var(--W) * -.31);
  top: calc(var(--H) * -.62);

  background: rgba(255,255,255,.13);

  animation-delay: calc(var(--O) + .25s);
}

/* =========================
   FLOWER CENTER
========================= */

.flower b {
  position: absolute;

  width: calc(var(--W) * .34);
  height: calc(var(--W) * .34);

  left: calc(var(--W) * -.17);
  top: calc(var(--W) * -.17);

  border-radius: 50%;

  background: #fff;

  transform: scale(0);
  opacity: 0;

  animation: core 12s ease-in-out infinite;

  animation-delay: calc(var(--O) + .4s);
}

/* =========================
   BLOOM ANIMATION
========================= */

@keyframes bloom {
  0%, 8% {
    transform: rotate(var(--a)) scale(0);
    opacity: 0;
  }

  30%, 72% {
    transform: rotate(var(--a)) scale(1);
    opacity: 1;
  }

  92%, 100% {
    transform: rotate(var(--a)) scale(0);
    opacity: 0;
  }
}

@keyframes core {
  0%, 10% {
    transform: scale(0);
    opacity: 0;
  }

  30%, 72% {
    transform: scale(1);
    opacity: 1;
  }

  92%, 100% {
    transform: scale(0);
    opacity: 0;
  }
}

/* =========================
   GENTLE SWAY
========================= */

@keyframes sway {
  from {
    transform: rotate(-3deg);
  }

  to {
    transform: rotate(3deg);
  }
}

/* =========================
   FALLING PETALS
========================= */

.fall {
  position: absolute;

  top: -5vh;
  left: var(--left);

  width: clamp(5px, .8vmin, 9px);
  height: clamp(10px, 1.6vmin, 17px);

  border-radius: 50% 50% 50% 50% /
               80% 80% 20% 20%;

  background: rgba(255,255,255,.85);

  opacity: 0;

  z-index: 1;

  animation: fall var(--duration) linear infinite;

  animation-delay: var(--delay);
}

@keyframes fall {
  0% {
    transform:
      translate3d(0, -5vh, 0)
      rotate(0deg);

    opacity: 0;
  }

  10% {
    opacity: .8;
  }

  50% {
    opacity: .65;
  }

  90% {
    opacity: .3;
  }

  100% {
    transform:
      translate3d(var(--drift), 110vh, 0)
      rotate(var(--rotation));

    opacity: 0;
  }
}

/* =========================
   CLOSING MESSAGE
========================= */

.message {
  position: absolute;

  left: 50%;
  bottom: 10vh;

  width: 88%;
  max-width: 850px;

  transform: translateX(-50%);

  text-align: center;

  color: #fff;

  font-family: Georgia, "Times New Roman", serif;

  font-size: clamp(16px, 2.5vw, 27px);

  font-weight: 400;
  font-style: italic;

  line-height: 1.7;
  letter-spacing: .045em;

  opacity: 0;

  z-index: 5;

  animation: fadeIn 3.5s ease forwards;
  animation-delay: 2s;
}

@keyframes fadeIn {
  from {
    opacity: 0;
    transform: translate(-50%, 12px);
  }

  to {
    opacity: 1;
    transform: translate(-50%, 0);
  }
}

/* =========================
   RESPONSIVE
========================= */

@media (max-width: 600px) {
  .flower.main {
    --W: 12vmin;
    --H: 22vmin;
    top: 36%;
  }

  .flower.left,
  .flower.right {
    --W: 6vmin;
    --H: 11vmin;
    top: 44%;
  }

  .flower.left {
    left: calc(50% - 25vmin);
  }

  .flower.right {
    left: calc(50% + 25vmin);
  }

  .message {
    bottom: 12vh;
    width: 88%;
    font-size: clamp(16px, 4.2vw, 22px);
    letter-spacing: .02em;
  }
}

/* =========================
   REDUCED MOTION
========================= */

@media (prefers-reduced-motion: reduce) {
  .flower,
  .flower i,
  .flower b,
  .fall,
  .message {
    animation: none;
  }

  .flower i {
    transform: rotate(var(--a)) scale(1);
    opacity: 1;
  }

  .flower b {
    transform: scale(1);
    opacity: 1;
  }

  .fall {
    display: none;
  }

  .message {
    opacity: 1;
    transform: translateX(-50%);
  }
}

</style>
</head>

<body>

<!-- MAIN FLOWER -->

<div class="flower main">

  <i style="--a:0deg"></i>
  <i style="--a:45deg"></i>
  <i style="--a:90deg"></i>
  <i style="--a:135deg"></i>
  <i style="--a:180deg"></i>
  <i style="--a:225deg"></i>
  <i style="--a:270deg"></i>
  <i style="--a:315deg"></i>

  <i class="inner" style="--a:22.5deg"></i>
  <i class="inner" style="--a:67.5deg"></i>
  <i class="inner" style="--a:112.5deg"></i>
  <i class="inner" style="--a:157.5deg"></i>
  <i class="inner" style="--a:202.5deg"></i>
  <i class="inner" style="--a:247.5deg"></i>
  <i class="inner" style="--a:292.5deg"></i>
  <i class="inner" style="--a:337.5deg"></i>

  <b></b>
</div>

<!-- LEFT FLOWER -->

<div class="flower left">

  <i style="--a:0deg"></i>
  <i style="--a:45deg"></i>
  <i style="--a:90deg"></i>
  <i style="--a:135deg"></i>
  <i style="--a:180deg"></i>
  <i style="--a:225deg"></i>
  <i style="--a:270deg"></i>
  <i style="--a:315deg"></i>

  <i class="inner" style="--a:22.5deg"></i>
  <i class="inner" style="--a:67.5deg"></i>
  <i class="inner" style="--a:112.5deg"></i>
  <i class="inner" style="--a:157.5deg"></i>
  <i class="inner" style="--a:202.5deg"></i>
  <i class="inner" style="--a:247.5deg"></i>
  <i class="inner" style="--a:292.5deg"></i>
  <i class="inner" style="--a:337.5deg"></i>

  <b></b>
</div>

<!-- RIGHT FLOWER -->

<div class="flower right">

  <i style="--a:0deg"></i>
  <i style="--a:45deg"></i>
  <i style="--a:90deg"></i>
  <i style="--a:135deg"></i>
  <i style="--a:180deg"></i>
  <i style="--a:225deg"></i>
  <i style="--a:270deg"></i>
  <i style="--a:315deg"></i>

  <i class="inner" style="--a:22.5deg"></i>
  <i class="inner" style="--a:67.5deg"></i>
  <i class="inner" style="--a:112.5deg"></i>
  <i class="inner" style="--a:157.5deg"></i>
  <i class="inner" style="--a:202.5deg"></i>
  <i class="inner" style="--a:247.5deg"></i>
  <i class="inner" style="--a:292.5deg"></i>
  <i class="inner" style="--a:337.5deg"></i>

  <b></b>
</div>

<!-- FALLING PETALS -->

<div class="fall" style="--left:5%; --duration:16s; --delay:-2s; --drift:60px; --rotation:360deg"></div>

<div class="fall" style="--left:14%; --duration:13s; --delay:-9s; --drift:-50px; --rotation:-300deg"></div>

<div class="fall" style="--left:23%; --duration:18s; --delay:-5s; --drift:80px; --rotation:540deg"></div>

<div class="fall" style="--left:32%; --duration:14s; --delay:-11s; --drift:-70px; --rotation:-420deg"></div>

<div class="fall" style="--left:41%; --duration:17s; --delay:-1s; --drift:50px; --rotation:300deg"></div>

<div class="fall" style="--left:50%; --duration:15s; --delay:-7s; --drift:-40px; --rotation:-360deg"></div>

<div class="fall" style="--left:59%; --duration:19s; --delay:-13s; --drift:90px; --rotation:480deg"></div>

<div class="fall" style="--left:68%; --duration:13s; --delay:-3s; --drift:-80px; --rotation:-540deg"></div>

<div class="fall" style="--left:77%; --duration:16s; --delay:-10s; --drift:60px; --rotation:400deg"></div>

<div class="fall" style="--left:86%; --duration:15s; --delay:-6s; --drift:-60px; --rotation:-320deg"></div>

<div class="fall" style="--left:94%; --duration:18s; --delay:-15s; --drift:70px; --rotation:520deg"></div>

<!-- CLOSING MESSAGE -->

<p class="message">
  Aku tidak perlu memenangkan apa yang bukan milikku
</p>

</body>
</html>
