<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Aku tidak perlu memenangkan apa yang bukan milikku</title>
<style>
  html, body { margin: 0; height: 100%; background: #000; overflow: hidden; }

  /* ---------- flowers ---------- */
  .flower {
    position: absolute; width: 0; height: 0;
    animation: sway 9s ease-in-out infinite alternate;
  }
  .flower i {
    position: absolute; bottom: 0;
    box-sizing: border-box;
    border: 1px solid rgba(255,255,255,.9);
    background: rgba(255,255,255,.07);
    border-radius: 50% 50% 50% 50% / 85% 85% 15% 15%;
    transform-origin: 50% 100%;
    transform: rotate(var(--a)) scale(0);
    opacity: 0;
    animation: bloom 14s ease-in-out infinite both;
    animation-delay: calc(var(--o) + var(--k) * .15s);
  }
  .flower i.out { width: var(--W); height: var(--H); left: calc(var(--W) * -.5); }
  .flower i.in  {
    width: calc(var(--W) * .62); height: calc(var(--H) * .62);
    left: calc(var(--W) * -.31);
    background: rgba(255,255,255,.14);
    animation-delay: calc(var(--o) + .9s + var(--k) * .15s);
  }
  .flower b {
    position: absolute;
    width: calc(var(--W) * .42); height: calc(var(--W) * .42);
    left: calc(var(--W) * -.21); top: calc(var(--W) * -.21);
    border-radius: 50%; background: #fff;
    transform: scale(0); opacity: 0;
    animation: core 14s ease-in-out infinite both;
    animation-delay: calc(var(--o) + 1.6s);
  }

  .main  { --W: 8.5vmin; --H: 24vmin; --o: 0s;   left: 50%; top: 40%; }
  .left  { --W: 3.8vmin; --H: 10vmin; --o: 2.5s; left: calc(50% - 31vmin); top: 52%; }
  .right { --W: 3.8vmin; --H: 10vmin; --o: 4.5s; left: calc(50% + 31vmin); top: 52%; }
  .left  { animation-duration: 11s; }
  .right { animation-duration: 12s; animation-direction: alternate-reverse; }

  @keyframes bloom {
    0%   { transform: rotate(var(--a)) scale(0); opacity: 0; }
    25%  { transform: rotate(var(--a)) scale(1); opacity: 1; }
    72%  { transform: rotate(var(--a)) scale(1); opacity: 1; }
    100% { transform: rotate(var(--a)) scale(0); opacity: 0; }
  }
  @keyframes core {
    0%   { transform: scale(0); opacity: 0; }
    25%  { transform: scale(1); opacity: 1; }
    72%  { transform: scale(1); opacity: 1; }
    100% { transform: scale(0); opacity: 0; }
  }
  @keyframes sway {
    from { transform: rotate(-4deg); }
    to   { transform: rotate(4deg); }
  }

  /* ---------- falling petals ---------- */
  .fall {
    position: absolute; top: 0; left: var(--l);
    width: clamp(5px, 1vmin, 9px); height: clamp(9px, 1.9vmin, 17px);
    border-radius: 50% 50% 50% 50% / 80% 80% 20% 20%;
    background: #fff; opacity: 0;
    animation: fall var(--t) linear infinite;
    animation-delay: var(--d);
  }
  @keyframes fall {
    0%   { transform: translate(0, -4vh) rotate(0deg); opacity: 0; }
    10%  { opacity: .85; }
    90%  { opacity: .45; }
    100% { transform: translate(var(--x), 104vh) rotate(var(--r)); opacity: 0; }
  }

  /* ---------- closing sentence ---------- */
  p {
    position: absolute; left: 50%; bottom: 9vh; margin: 0;
    width: 86vw; max-width: 900px; text-align: center;
    transform: translateX(-50%);
    font-family: Georgia, "Times New Roman", serif;
    font-style: italic; font-weight: 400;
    font-size: clamp(16px, 2.6vw, 28px);
    letter-spacing: .06em; line-height: 1.6;
    color: #fff;
    opacity: 0;
    animation: words 4s ease-out 2.5s forwards;
  }
  @keyframes words { from { opacity: 0; } to { opacity: 1; } }

  @media (prefers-reduced-motion: reduce) {
    .flower, .flower i, .flower b, .fall { animation: none; }
    .flower i { transform: rotate(var(--a)) scale(1); opacity: 1; }
    .flower b { transform: scale(1); opacity: 1; }
    .fall { display: none; }
    p { animation: none; opacity: 1; }
  }
</style>
</head>
<body>

  <!-- main flower -->
  <div class="flower main">
    <i class="out" style="--a:0deg;--k:0"></i>
    <i class="out" style="--a:45deg;--k:1"></i>
    <i class="out" style="--a:90deg;--k:2"></i>
    <i class="out" style="--a:135deg;--k:3"></i>
    <i class="out" style="--a:180deg;--k:4"></i>
    <i class="out" style="--a:225deg;--k:5"></i>
    <i class="out" style="--a:270deg;--k:6"></i>
    <i class="out" style="--a:315deg;--k:7"></i>
    <i class="in" style="--a:22.5deg;--k:0"></i>
    <i class="in" style="--a:67.5deg;--k:1"></i>
    <i class="in" style="--a:112.5deg;--k:2"></i>
    <i class="in" style="--a:157.5deg;--k:3"></i>
    <i class="in" style="--a:202.5deg;--k:4"></i>
    <i class="in" style="--a:247.5deg;--k:5"></i>
    <i class="in" style="--a:292.5deg;--k:6"></i>
    <i class="in" style="--a:337.5deg;--k:7"></i>
    <b></b>
  </div>

  <!-- small flower, left -->
  <div class="flower left">
    <i class="out" style="--a:0deg;--k:0"></i>
    <i class="out" style="--a:45deg;--k:1"></i>
    <i class="out" style="--a:90deg;--k:2"></i>
    <i class="out" style="--a:135deg;--k:3"></i>
    <i class="out" style="--a:180deg;--k:4"></i>
    <i class="out" style="--a:225deg;--k:5"></i>
    <i class="out" style="--a:270deg;--k:6"></i>
    <i class="out" style="--a:315deg;--k:7"></i>
    <i class="in" style="--a:22.5deg;--k:0"></i>
    <i class="in" style="--a:67.5deg;--k:1"></i>
    <i class="in" style="--a:112.5deg;--k:2"></i>
    <i class="in" style="--a:157.5deg;--k:3"></i>
    <i class="in" style="--a:202.5deg;--k:4"></i>
    <i class="in" style="--a:247.5deg;--k:5"></i>
    <i class="in" style="--a:292.5deg;--k:6"></i>
    <i class="in" style="--a:337.5deg;--k:7"></i>
    <b></b>
  </div>

  <!-- small flower, right -->
  <div class="flower right">
    <i class="out" style="--a:0deg;--k:0"></i>
    <i class="out" style="--a:45deg;--k:1"></i>
    <i class="out" style="--a:90deg;--k:2"></i>
    <i class="out" style="--a:135deg;--k:3"></i>
    <i class="out" style="--a:180deg;--k:4"></i>
    <i class="out" style="--a:225deg;--k:5"></i>
    <i class="out" style="--a:270deg;--k:6"></i>
    <i class="out" style="--a:315deg;--k:7"></i>
    <i class="in" style="--a:22.5deg;--k:0"></i>
    <i class="in" style="--a:67.5deg;--k:1"></i>
    <i class="in" style="--a:112.5deg;--k:2"></i>
    <i class="in" style="--a:157.5deg;--k:3"></i>
    <i class="in" style="--a:202.5deg;--k:4"></i>
    <i class="in" style="--a:247.5deg;--k:5"></i>
    <i class="in" style="--a:292.5deg;--k:6"></i>
    <i class="in" style="--a:337.5deg;--k:7"></i>
    <b></b>
  </div>

  <!-- falling petals -->
  <div class="fall" style="--l:6%;  --t:16s; --d:-2s;  --x:60px;  --r:360deg"></div>
  <div class="fall" style="--l:14%; --t:13s; --d:-9s;  --x:-50px; --r:-300deg"></div>
  <div class="fall" style="--l:23%; --t:18s; --d:-5s;  --x:80px;  --r:540deg"></div>
  <div class="fall" style="--l:31%; --t:12s; --d:-11s; --x:-70px; --r:-420deg"></div>
  <div class="fall" style="--l:38%; --t:17s; --d:-1s;  --x:50px;  --r:300deg"></div>
  <div class="fall" style="--l:47%; --t:14s; --d:-7s;  --x:-40px; --r:-360deg"></div>
  <div class="fall" style="--l:55%; --t:19s; --d:-13s; --x:90px;  --r:480deg"></div>
  <div class="fall" style="--l:62%; --t:12s; --d:-3s;  --x:-80px; --r:-540deg"></div>
  <div class="fall" style="--l:70%; --t:16s; --d:-10s; --x:60px;  --r:400deg"></div>
  <div class="fall" style="--l:78%; --t:15s; --d:-6s;  --x:-60px; --r:-320deg"></div>
  <div class="fall" style="--l:86%; --t:18s; --d:-15s; --x:70px;  --r:520deg"></div>
  <div class="fall" style="--l:93%; --t:13s; --d:-4s;  --x:-50px; --r:-380deg"></div>
  <div class="fall" style="--l:42%; --t:20s; --d:-17s; --x:40px;  --r:440deg"></div>
  <div class="fall" style="--l:66%; --t:21s; --d:-8s;  --x:-90px; --r:-480deg"></div>

  <p>Aku tidak perlu memenangkan apa yang bukan milikku</p>

</body>
</html>
