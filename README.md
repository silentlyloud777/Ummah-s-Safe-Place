<!DOCTYPE html><html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Ummah's Safe Place</title>
<style>
  body {
    margin: 0;
    font-family: Arial, sans-serif;
    background: url('https://i.imgur.com/6h3Fh5H.png') no-repeat center center fixed;
    background-size: cover;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    min-height: 100vh;
    color: #ffffff;
    text-align: center;
  }
  button {
    background: rgba(0, 128, 0, 0.8);
    color: #fff;
    border: none;
    padding: 15px 25px;
    margin: 10px;
    border-radius: 10px;
    font-size: 18px;
  }
  #jannahText span {
    display: inline-block;
    animation: float 3s ease-in-out infinite;
  }
  @keyframes float {
    0% { transform: translateY(0); opacity: 0; }
    50% { transform: translateY(-20px); opacity: 1; }
    100% { transform: translateY(0); opacity: 0; }
  }
  #hiddenSection {
    display: none;
    margin-top: 20px;
    background: rgba(0, 128, 0, 0.7);
    padding: 20px;
    border-radius: 10px;
  }
</style>
</head>
<body>
<h1>Welcome to Ummah's Safe Place</h1>
<button id="purrBtn">Toggle Soft Purr</button>
<button id="hiddenBtn">When You're Too Tired to Explain</button>
<button id="drowningBtn">I'm Drowning Again</button>
<button id="jannahBtn">Show Me Jannah</button>
<div id="jannahText"></div>
<div id="hiddenSection">
  <h2>Mercy Toolkit</h2>
  <p>Comforting buttons and du'a bank will appear here.</p>
  <a href="survival_coupon.pdf" download>Download Survival Coupon</a>
</div>
<audio id="purrAudio" loop>
  <source src="https://www.soundhelix.com/examples/mp3/SoundHelix-Song-1.mp3" type="audio/mpeg">
</audio>
<script>
  const purrBtn = document.getElementById('purrBtn');
  const purrAudio = document.getElementById('purrAudio');
  purrBtn.addEventListener('click', () => {
    if(purrAudio.paused){ purrAudio.play(); } else { purrAudio.pause(); }
  });const hiddenBtn = document.getElementById('hiddenBtn');

