# sorry-cloei
Sorry Letter
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>I'm Sorry, Cloei</title>
  <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;500;700&display=swap" rel="stylesheet">
  <style>
    :root{
      --bg1:#fff0f6; --bg2:#fef3c7;
      --accent1:#ff77a9; --accent2:#7c3aed;
      --card:#ffffff;
    }
    *{box-sizing:border-box;margin:0;padding:0}
    html,body{height:100%;width:100%}
    body{
      font-family:'Poppins',sans-serif;
      background: radial-gradient(circle at 10% 20%, var(--bg1), transparent 25%),
                  radial-gradient(circle at 90% 80%, var(--bg2), transparent 25%),
                  linear-gradient(135deg, #fffaf0 0%, #fff0f6 50%, #f8f0ff 100%);
      display:flex;align-items:center;justify-content:center;padding:16px;
    }
    .card{
      width:100%;max-width:920px;background:var(--card);border-radius:20px;
      box-shadow:0 10px 30px rgba(16,24,40,0.08);
      padding:24px;position:relative;z-index:1;
    }
    h1{font-size:2rem;line-height:1.2;color:var(--accent2)}
    p.lead{font-size:1.1rem;margin:12px 0 20px;color:#4b5563}
    .message{
      font-size:1rem;color:#111827;padding:16px;border-radius:12px;
      background:linear-gradient(180deg,rgba(124,58,237,0.06), rgba(99,102,241,0.03));
      box-shadow:inset 0 1px 0 rgba(255,255,255,0.6);
    }
    .actions{margin-top:20px;display:flex;flex-wrap:wrap;gap:12px;align-items:center}
    .btn{
      flex:1;min-width:130px;
      padding:16px;border-radius:14px;border:0;font-weight:600;
      cursor:pointer;font-size:1rem;text-align:center;
      background:linear-gradient(90deg,var(--accent1),var(--accent2));color:white;
      box-shadow:0 6px 18px rgba(124,58,237,0.18);
      position:relative;z-index:2;touch-action:manipulation;
    }
    .btn.ghost{background:transparent;color:var(--accent2);border:1px solid rgba(124,58,237,0.3)}
    .hearts{position:absolute;inset:0;pointer-events:none;z-index:0;overflow:hidden}
    .heart{position:absolute;width:24px;height:24px;animation: rise 6s linear infinite}
    .heart svg{width:100%;height:100%}
    @keyframes rise{
      0%{transform:translateY(0) scale(0.9);opacity:0}
      10%{opacity:1}
      100%{transform:translateY(-600px) scale(1.05);opacity:0}
    }
    .letter{margin-top:18px;max-height:0;overflow:hidden;transition:max-height .6s ease,padding .6s ease}
    .letter.open{max-height:800px;padding-top:12px}
    @media (max-width:640px){
      h1{font-size:1.6rem}
      .btn{font-size:1rem;padding:14px}
    }
  </style>
</head>
<body>
  <div class="card">
    <h1>I'm Sorry, Cloei ❤️</h1>
    <p class="lead">I love you so much. I will give my best for the two of us.</p>

    <div class="message">
      <strong>To Cloei —</strong><br><br>
      Sorry sa nangyari nung isang gabi kung na off ka man pag patay ko ng cellphone tuwing nasa side moko pero I assure na wala akong tinatago sayo love love kita ng sobra never ko gagawin sayo mag cheat o gumawa ng kabalastugan.
    </div>

    <div class="actions">
      <button type="button" class="btn" id="reveal">Read My Promise ✨</button>
      <button type="button" class="btn ghost" id="changeText">Change Mood</button>
    </div>

    <div class="letter" id="letter">
      <p>Cloei,<br>
      Sorry na. I promise na wala akong tinatago sayo — you can check all of my social media. Bat ko gagawin yon eh mahal na mahal kita.</p>
      <p><em>— Always yours</em></p>
    </div>

    <div class="hearts"></div>
  </div>

  <script defer>
    // floating hearts
    const heartsContainer = document.querySelector('.hearts');
    const heartSVG = `
      <svg viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
        <path fill="url(#g)" d="M12 21s-7-4.35-9-6.82C-1 7.8 6 3 12 8c6-5 13 0 9.02 6.18C19 16.65 12 21 12 21z"/>
        <defs>
          <linearGradient id="g" x1="0" x2="1" y1="0" y2="1">
            <stop offset="0" stop-color="#ff77a9"/>
            <stop offset="1" stop-color="#7c3aed"/>
          </linearGradient>
        </defs>
      </svg>`;
    function spawnHeart(){
      const el=document.createElement('div');
      el.className='heart';
      const size=16+Math.random()*28;
      el.style.width=size+'px';el.style.height=size+'px';
      el.style.left=Math.random()*100+'%';el.style.bottom='-20px';
      el.style.animationDuration=(5+Math.random()*5)+'s';
      el.innerHTML=heartSVG;
      heartsContainer.appendChild(el);
      setTimeout(()=>el.remove(),11000);
    }
    setInterval(spawnHeart,1000);

    // toggle promise
    const btn=document.getElementById('reveal');
    const letter=document.getElementById('letter');
    btn.addEventListener('click',()=>{
      letter.classList.toggle('open');
      btn.textContent=letter.classList.contains('open')?'Hide Promise':'Read My Promise ✨';
    });

    // change mood
    const change=document.getElementById('changeText');
    const lead=document.querySelector('.lead');
    let state=0;
    change.addEventListener('click',()=>{
      state=(state+1)%3;
      if(state===0) lead.textContent='I love you so much. I will give my best for the two of us.';
      if(state===1) lead.textContent='Gagawin ko po lahat para saatin.';
      if(state===2) lead.textContent='Sorry na pa feel ko sayo na may tinatago ako sayo';
    });
  </script>
</body>
</html>
