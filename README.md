<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Can We Talk,Rica?</title>
<style>
  * { box-sizing: border-box; margin: 0; padding: 0; }
  body {
    min-height: 100vh;
    display: flex;
    align-items: center;
    justify-content: center;
    background: linear-gradient(160deg, #2b2d42, #4a4e69, #9a8c98);
    font-family: Georgia, "Times New Roman", serif;
    overflow: hidden;
  }
  .card {
    position: relative;
    z-index: 2;
    width: min(90vw, 460px);
    padding: 40px 28px;
    text-align: center;
    background: rgba(255, 255, 255, 0.92);
    border-radius: 24px;
    box-shadow: 0 20px 50px rgba(0, 0, 0, 0.35);
    animation: fade 1.2s ease both;
  }
  @keyframes fade {
    from { transform: translateY(20px); opacity: 0; }
    to   { transform: translateY(0);    opacity: 1; }
  }
  .icon { font-size: 3rem; animation: beat 1.6s ease-in-out infinite; }
  @keyframes beat {
    0%, 100% { transform: scale(1); }
    50%      { transform: scale(1.15); }
  }
  h1 { color: #4a4e69; font-size: 1.8rem; margin: 10px 0 6px; }
  .names { color: #9a8c98; font-size: 1rem; margin-bottom: 18px; }
  #message { color: #2b2d42; line-height: 1.7; min-height: 7em; margin-bottom: 22px; }
  .buttons { display: flex; gap: 12px; justify-content: center; flex-wrap: wrap; }
  button {
    border: none;
    padding: 12px 22px;
    border-radius: 999px;
    font-size: 1rem;
    cursor: pointer;
    transition: transform 0.15s, background 0.15s;
  }
  button:hover { transform: scale(1.05); }
  #next { background: #e5989b; color: #fff; }
  #talk { background: #4a4e69; color: #fff; display: none; }
  #time { background: #dad7cd; color: #2b2d42; display: none; }
  #reply { margin-top: 20px; color: #4a4e69; min-height: 3em; line-height: 1.5; }
  .float {
    position: fixed;
    bottom: -40px;
    z-index: 1;
    pointer-events: none;
    animation: rise linear forwards;
  }
  @keyframes rise {
    to { transform: translateY(-115vh) rotate(20deg); opacity: 0; }
  }
</style>
</head>
<body>

<div class="card">
  <div class="icon">💌</div>
  <h1>Can We Talk,Rica?</h1>
  <div class="names" id="names"></div>
  <p id="message"></p>
  <div class="buttons">
    <button id="next">Next →</button>
    <button id="talk">Let's talk 💬</button>
    <button id="time">No, I'm not ready ☹️</button>
  </div>
  <p id="reply"></p>
</div>

<script>
  // ====== EDIT THESE ======
  const fromName = "Me";
  const toName   = "Rica";
  const messages = [
    "I've thought about us a lot lately, and I wanted to say this honestly.",
    "I'm sorry for the ways I hurt you. I've had time to reflect and grow.",
    "I'm not asking you to forget what happened. I'm asking if you'd be open to talking.",
    "I miss your laugh, our conversations, and the way you made me better.",
    "Whatever your answer is, yes or no, I'd really like to hear it. Please just let me know."
  ];
  const talkReply = "Thank you. Message me whenever you're ready. 💙";
  const timeReply = "Thank you for being honest with me. I respect your answer, and I wish you the very best. 😘";
  // ========================

  document.getElementById("names").textContent = "From " + fromName + " to " + toName;

  const msgEl = document.getElementById("message");
  const nextBtn = document.getElementById("next");
  const talkBtn = document.getElementById("talk");
  const timeBtn = document.getElementById("time");
  const replyEl = document.getElementById("reply");
  let msgIndex = 0;
  let typer;

  function typeMessage(text) {
    clearInterval(typer);
    msgEl.textContent = "";
    let i = 0;
    typer = setInterval(() => {
      msgEl.textContent += text[i++];
      if (i >= text.length) clearInterval(typer);
    }, 35);
  }
  typeMessage(messages[0]);

  nextBtn.addEventListener("click", () => {
    msgIndex++;
    typeMessage(messages[msgIndex]);
    if (msgIndex === messages.length - 1) {
      nextBtn.style.display = "none";
      talkBtn.style.display = "inline-block";
      timeBtn.style.display = "inline-block";
    }
  });

  // Gentle floating emojis
  const emojis = ["💙", "😘", "✨", "🥰", "💌"];
  function spawn() {
    const el = document.createElement("div");
    el.className = "float";
    el.textContent = emojis[Math.floor(Math.random() * emojis.length)];
    el.style.left = Math.random() * 100 + "vw";
    el.style.fontSize = 16 + Math.random() * 20 + "px";
    el.style.animationDuration = 6 + Math.random() * 5 + "s";
    document.body.appendChild(el);
    setTimeout(() => el.remove(), 11000);
  }
  setInterval(spawn, 700);

  talkBtn.addEventListener("click", () => {
    replyEl.textContent = talkReply;
    for (let i = 0; i < 12; i++) setTimeout(spawn, i * 80);
  });
  timeBtn.addEventListener("click", () => {
    replyEl.textContent = timeReply;
  });
</script>
</body>
</html>
