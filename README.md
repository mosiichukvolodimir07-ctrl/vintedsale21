# vintedsale21[index-3.html](https://github.com/user-attachments/files/31141403/index-3.html)
<!DOCTYPE html>
<html lang="no">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Solgt-generator</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Anton&family=JetBrains+Mono:wght@400;600&family=Work+Sans:wght@400;500;600;700&display=swap" rel="stylesheet">
<style>
  :root{
    --bg-dark:#1B2420;
    --bg-dark-2:#222F29;
    --paper:#E8DCC4;
    --paper-2:#DED0AE;
    --ink:#241C13;
    --ink-soft:#4B4233;
    --stamp-red:#B33D26;
    --mustard:#D9A441;
    --cream:#F3EFE4;
    --line: rgba(36,28,19,0.22);
    --radius: 14px;
  }
  *{box-sizing:border-box;}
  html,body{margin:0;padding:0;}
  body{
    background: radial-gradient(ellipse at top, var(--bg-dark-2) 0%, var(--bg-dark) 55%);
    color:var(--cream);
    font-family:'Work Sans', sans-serif;
    min-height:100vh;
    padding:48px 20px 80px;
    display:flex;
    flex-direction:column;
    align-items:center;
  }
  .wrap{ width:100%; max-width:620px; }

  .tag-header{ position:relative; margin:0 auto 40px; width:fit-content; max-width:100%; }
  .tag-string{ width:2px; height:26px; background:var(--mustard); margin:0 auto; opacity:.8; }
  .tag{
    position:relative; background:var(--paper); color:var(--ink);
    padding:18px 30px 16px 44px; border-radius:4px 14px 14px 4px;
    box-shadow:0 10px 24px rgba(0,0,0,.35);
    display:flex; flex-direction:column; align-items:flex-start;
    transform:rotate(-1.2deg);
  }
  .tag::before{
    content:""; position:absolute; left:16px; top:50%;
    width:10px; height:10px; background:var(--bg-dark); border-radius:50%;
    transform:translateY(-50%); box-shadow: inset 0 0 0 1.5px rgba(0,0,0,.4);
  }
  .tag .eyebrow{
    font-family:'JetBrains Mono', monospace; font-size:11px; letter-spacing:.14em;
    text-transform:uppercase; color:var(--stamp-red); margin-bottom:2px;
  }
  .tag h1{
    font-family:'Anton', sans-serif; font-weight:400; font-size:clamp(28px, 6vw, 40px);
    letter-spacing:.01em; margin:0; line-height:1;
  }

  .panel{
    background:var(--paper); color:var(--ink); border-radius:var(--radius);
    padding:22px; margin-bottom:20px; box-shadow:0 8px 20px rgba(0,0,0,.28);
  }
  .panel h2{
    font-family:'JetBrains Mono', monospace; font-size:12px; letter-spacing:.12em;
    text-transform:uppercase; color:var(--ink-soft); margin:0 0 12px;
  }
  .panel p.hint{ font-size:12.5px; color:var(--ink-soft); margin:6px 0 0; }

  .row{ display:flex; gap:10px; flex-wrap:wrap; margin-bottom:12px; }
  .row:last-child{ margin-bottom:0; }
  .field{ flex:1 1 220px; display:flex; flex-direction:column; gap:4px; }
  .field label{ font-size:11px; font-family:'JetBrains Mono', monospace; color:var(--ink-soft); }
  input[type=text], input[type=url]{
    font-family:'JetBrains Mono', monospace; font-size:13px; padding:12px 14px;
    border-radius:8px; border:1.5px solid var(--line); background:var(--cream);
    color:var(--ink); outline:none; width:100%;
  }
  input[type=text]:focus, input[type=url]:focus{ border-color:var(--stamp-red); }
  button{
    font-family:'Work Sans', sans-serif; font-weight:600; font-size:14px; border:none;
    border-radius:8px; padding:12px 18px; cursor:pointer; background:var(--ink);
    color:var(--cream); transition:transform .12s ease, background .12s ease;
  }
  button:hover{ background:var(--stamp-red); }
  button:active{ transform:scale(.97); }
  button:focus-visible, input:focus-visible, .swatch:focus-visible{
    outline:2px solid var(--stamp-red); outline-offset:2px;
  }
  button.ghost{ background:transparent; color:var(--ink); border:1.5px solid var(--line); }
  button.ghost:hover{ background:var(--paper-2); }

  .status{ font-family:'JetBrains Mono', monospace; font-size:12.5px; margin-top:10px; min-height:16px; }
  .status.error{ color:var(--stamp-red); }
  .status.success{ color:#3C6E3A; }
  .status.working{ color:var(--ink-soft); }

  .fallback{ margin-top:16px; padding-top:16px; border-top:1px dashed var(--line); display:none; }
  .fallback.show{ display:block; }
  .fallback p{ font-size:12.5px; color:var(--ink-soft); margin:0 0 10px; }

  .swatches{ display:flex; gap:12px; flex-wrap:wrap; align-items:center; }
  .swatch{
    width:36px; height:36px; border-radius:50%; border:2px solid rgba(36,28,19,.15);
    cursor:pointer; padding:0;
  }
  .swatch.active{ border-color:var(--ink); box-shadow:0 0 0 2px var(--paper), 0 0 0 4px var(--ink); }

  .toggle-row{ display:flex; align-items:center; gap:8px; font-size:13px; margin-top:16px; }
  .bg-status{ font-family:'JetBrains Mono', monospace; font-size:12px; color:var(--ink-soft); margin-top:8px; min-height:16px; }

  .canvas-shell{ display:flex; justify-content:center; margin-bottom:18px; }
  canvas{ width:100%; max-width:400px; height:auto; border-radius:10px; box-shadow:0 14px 34px rgba(0,0,0,.4); }

  .actions{ display:flex; gap:10px; justify-content:center; flex-wrap:wrap; }

  footer{
    margin-top:36px; font-family:'JetBrains Mono', monospace; font-size:11.5px;
    color:rgba(243,239,228,.5); text-align:center; max-width:520px;
  }
</style>
</head>
<body>

<div class="wrap">

  <div class="tag-header">
    <div class="tag">
      <div class="eyebrow">Vintedsalg → bilde</div>
      <h1>Solgt-generator</h1>
    </div>
    <div class="tag-string"></div>
  </div>

  <div class="panel">
    <h2>1. Bildet</h2>
    <p class="hint" style="margin-bottom:12px;">Vinted blokkerer automatiske forespørsler, så dette lykkes ikke alltid. Det sikre alternativet er å laste opp bildet selv rett under.</p>
    <div class="row">
      <input type="file" id="fileInput" accept="image/*">
    </div>
    <div class="row">
      <input type="url" id="vintedUrl" placeholder="…eller prøv å lime inn Vinted-lenken (kan feile)" style="flex:1 1 220px;">
      <button id="fetchBtn">Prøv automatisk</button>
    </div>
    <div id="fetchStatus" class="status"></div>

    <div id="fallback" class="fallback">
      <p>Fikk ikke hentet automatisk. Lim inn en direkte bilde-URL under, eller bruk opplastingen over.</p>
      <div class="row">
        <input type="url" id="manualImageUrl" placeholder="Direkte bilde-URL (valgfritt)">
        <button class="ghost" id="useUrlBtn">Bruk lenke</button>
      </div>
    </div>
  </div>

  <div class="panel">
    <h2>2. Annonseinfo — kopier fra Vinted-siden</h2>
    <p class="hint" style="margin-bottom:12px;">Merk teksten på Vinted-annonsen, kopier (Ctrl+C / Cmd+C) og lim inn her (Ctrl+V / Cmd+V). Tar ca. 10 sekunder og fungerer alltid.</p>
    <div class="row">
      <div class="field">
        <label for="itemTitle">Tittel</label>
        <input type="text" id="itemTitle" placeholder="F.eks. Ralph Lauren Polo Bear-genser">
      </div>
    </div>
    <div class="row">
      <div class="field">
        <label for="itemDetails">Detaljer</label>
        <input type="text" id="itemDetails" placeholder="F.eks. L · Ny med lapper · Ralph Lauren">
      </div>
    </div>
    <div class="row">
      <div class="field">
        <label for="itemPrice">Pris</label>
        <input type="text" id="itemPrice" placeholder="F.eks. 175 kr">
      </div>
      <div class="field">
        <label for="itemPriceTotal">Totalpris inkl. gebyr (valgfritt)</label>
        <input type="text" id="itemPriceTotal" placeholder="F.eks. 185,50 kr">
      </div>
    </div>
  </div>

  <div class="panel">
    <h2>3. Bakgrunn</h2>
    <div class="swatches" id="swatches">
      <button class="swatch active" data-color="#D64545" style="background:#D64545" aria-label="Rød"></button>
      <button class="swatch" data-color="#3E6FA6" style="background:#3E6FA6" aria-label="Blå"></button>
      <button class="swatch" data-color="#3C8C5D" style="background:#3C8C5D" aria-label="Grønn"></button>
      <button class="swatch" data-color="#D6779A" style="background:#D6779A" aria-label="Rosa"></button>
      <button class="swatch" data-color="#8B5FBF" style="background:#8B5FBF" aria-label="Lilla"></button>
    </div>
    <div class="toggle-row">
      <input type="checkbox" id="removeBgToggle" checked style="width:auto;">
      <label for="removeBgToggle">Fjern bakgrunnen fra bildet automatisk (AI, kjører i nettleseren)</label>
    </div>
    <p class="hint">Første gang kan dette ta litt tid — nettleseren laster ned en liten AI-modell. Etterpå går det raskere.</p>
    <div id="bgStatus" class="bg-status"></div>
  </div>

  <div class="panel">
    <h2>4. Bildet</h2>
    <div class="canvas-shell">
      <canvas id="previewCanvas" width="800" height="1000"></canvas>
    </div>
    <div class="actions">
      <button id="downloadBtn">Last ned bilde</button>
    </div>
  </div>

  <footer>
    Vinted blokkerer automatiske forespørsler fra andre nettsider, så bilde- og infohenting kan ikke garanteres å virke. Opplasting + manuell utfylling er den pålitelige veien og fungerer alltid.
  </footer>

</div>

<script type="module">
import removeBackground from 'https://esm.run/@imgly/background-removal';

const canvas = document.getElementById('previewCanvas');
const ctx = canvas.getContext('2d');
let currentImage = null;
let lastImageBlob = null;
let bgColor = '#D64545';

function proxied(url){
  return 'https://api.allorigins.win/raw?url=' + encodeURIComponent(url);
}

function setStatus(msg, kind){
  const el = document.getElementById('fetchStatus');
  el.textContent = msg;
  el.className = 'status' + (kind ? ' ' + kind : '');
}
function setBgStatus(msg, kind){
  const el = document.getElementById('bgStatus');
  el.textContent = msg;
  el.className = 'bg-status' + (kind ? ' ' + kind : '');
}
function showFallback(){
  document.getElementById('fallback').classList.add('show');
}

function setCurrentImage(src){
  return new Promise((resolve, reject)=>{
    const img = new Image();
    img.onload = ()=>{ currentImage = img; drawCanvas(); resolve(); };
    img.onerror = reject;
    img.src = src;
  });
}

async function maybeRemoveBackground(){
  if(!document.getElementById('removeBgToggle').checked || !lastImageBlob){
    setBgStatus('');
    return;
  }
  try{
    setBgStatus('Fjerner bakgrunn — kan ta litt tid første gang …', 'working');
    const resultBlob = await removeBackground(lastImageBlob, {
      progress: (key, current, total) => {
        if(total) setBgStatus(`Laster ned AI-modell: ${Math.round((current/total)*100)}%`, 'working');
      }
    });
    const url = URL.createObjectURL(resultBlob);
    await setCurrentImage(url);
    setBgStatus('Bakgrunn fjernet.', 'success');
  }catch(e){
    setBgStatus('Fikk ikke fjernet bakgrunnen automatisk — viser originalbildet.', 'error');
  }
}

async function loadImageViaProxy(imgUrl){
  const res = await fetch(proxied(imgUrl));
  if(!res.ok) throw new Error('image-fetch-failed');
  const blob = await res.blob();
  lastImageBlob = blob;
  const objUrl = URL.createObjectURL(blob);
  await setCurrentImage(objUrl);
  await maybeRemoveBackground();
}

function cleanTitle(t){
  return (t || '').split('|')[0].split(' - Vinted')[0].trim().slice(0, 70);
}

async function fetchFromVinted(url){
  setStatus('Henter annonseinfo …', 'working');
  try{
    const res = await fetch(proxied(url));
    if(!res.ok) throw new Error('page-fetch-failed');
    const html = await res.text();
    const doc = new DOMParser().parseFromString(html, 'text/html');

    let title = '', image = '', price = '', brand = '';

    doc.querySelectorAll('script[type="application/ld+json"]').forEach(s=>{
      try{
        const data = JSON.parse(s.textContent);
        const items = Array.isArray(data) ? data : [data];
        items.forEach(item=>{
          const candidates = item['@graph'] ? item['@graph'] : [item];
          candidates.forEach(prod=>{
            if(prod && prod['@type'] === 'Product'){
              title = title || prod.name || '';
              image = image || (Array.isArray(prod.image) ? prod.image[0] : prod.image) || '';
              brand = brand || (prod.brand && prod.brand.name) || '';
              const offer = Array.isArray(prod.offers) ? prod.offers[0] : prod.offers;
              if(offer && offer.price) price = price || String(offer.price);
            }
          });
        });
      }catch(e){}
    });

    if(!image) image = doc.querySelector('meta[property="og:image"]')?.content || '';
    if(!title) title = doc.querySelector('meta[property="og:title"]')?.content || doc.title || '';
    if(!price){
      const m = html.match(/"price"\s*:\s*"?(\d+(?:[.,]\d{1,2})?)"?/i);
      if(m) price = m[1];
    }

    if(!image) throw new Error('no-image');

    await loadImageViaProxy(image);

    document.getElementById('itemTitle').value = cleanTitle(title);
    if(price) document.getElementById('itemPrice').value = price + ' kr';
    if(brand) document.getElementById('itemDetails').value = brand;
    drawCanvas();

    setStatus('Hentet. Sjekk at info stemmer — alt kan redigeres over.', 'success');
  }catch(e){
    setStatus('Fikk ikke hentet annonsen automatisk.', 'error');
    showFallback();
  }
}

function wrapText(context, text, x, y, maxWidth, lineHeight){
  const words = text.split(' ');
  let line = '';
  const lines = [];
  for(let n = 0; n < words.length; n++){
    const testLine = line + words[n] + ' ';
    if(context.measureText(testLine).width > maxWidth && n > 0){
      lines.push(line.trim());
      line = words[n] + ' ';
    } else {
      line = testLine;
    }
  }
  lines.push(line.trim());
  const shown = lines.slice(0, 2);
  shown.forEach((l, i) => context.fillText(l, x, y + i * lineHeight));
  return shown.length;
}

function drawCanvas(){
  const w = canvas.width, h = canvas.height;
  const topH = 650;
  ctx.clearRect(0, 0, w, h);

  ctx.fillStyle = '#121815';
  ctx.fillRect(0, 0, w, h);

  ctx.fillStyle = bgColor;
  ctx.fillRect(0, 0, w, topH);

  if(currentImage){
    const maxW = w - 100, maxH = topH - 100;
    const ratio = Math.min(maxW / currentImage.width, maxH / currentImage.height);
    const iw = currentImage.width * ratio, ih = currentImage.height * ratio;
    const ix = (w - iw) / 2, iy = (topH - ih) / 2;
    ctx.save();
    ctx.shadowColor = 'rgba(0,0,0,0.25)';
    ctx.shadowBlur = 24;
    ctx.shadowOffsetY = 10;
    ctx.drawImage(currentImage, ix, iy, iw, ih);
    ctx.restore();
  } else {
    ctx.fillStyle = 'rgba(255,255,255,0.7)';
    ctx.font = "500 20px 'Work Sans', sans-serif";
    ctx.textAlign = 'center';
    ctx.textBaseline = 'middle';
    ctx.fillText('Bildet vises her', w / 2, topH / 2);
  }

  const ribbonY = topH, ribbonH = 64;
  ctx.fillStyle = '#2F8F5B';
  ctx.fillRect(0, ribbonY, w, ribbonH);
  ctx.fillStyle = '#F3EFE4';
  ctx.font = "600 26px 'Work Sans', sans-serif";
  ctx.textAlign = 'left';
  ctx.textBaseline = 'middle';
  ctx.fillText('SOLGT', 32, ribbonY + ribbonH / 2 + 2);

  let y = ribbonY + ribbonH + 54;
  const title = document.getElementById('itemTitle').value.trim();
  const details = document.getElementById('itemDetails').value.trim();
  const price = document.getElementById('itemPrice').value.trim();
  const priceTotal = document.getElementById('itemPriceTotal').value.trim();

  ctx.textBaseline = 'alphabetic';
  ctx.fillStyle = '#F3EFE4';
  ctx.font = "700 32px 'Work Sans', sans-serif";
  const lineCount = wrapText(ctx, title || 'Tittel på annonsen', 32, y, w - 64, 38);
  y += lineCount * 38 + 16;

  if(details){
    ctx.font = "500 20px 'Work Sans', sans-serif";
    ctx.fillStyle = 'rgba(243,239,228,0.65)';
    ctx.fillText(details, 32, y);
    y += 40;
  }

  if(price){
    ctx.font = "500 22px 'Work Sans', sans-serif";
    ctx.fillStyle = 'rgba(243,239,228,0.55)';
    ctx.fillText(price, 32, y + 14);
    y += 38;
  }
  if(priceTotal){
    ctx.font = "700 26px 'Work Sans', sans-serif";
    ctx.fillStyle = '#6FB8A8';
    const totalText = priceTotal + '  Inkl. kjøperbeskyttelse';
    ctx.fillText(totalText, 60, y + 14);
    drawShield(58, y + 3);
  }
}

function drawShield(x, y){
  ctx.save();
  ctx.translate(x, y);
  ctx.fillStyle = '#6FB8A8';
  ctx.beginPath();
  ctx.moveTo(0, 0);
  ctx.lineTo(9, 3);
  ctx.lineTo(9, 10);
  ctx.bezierCurveTo(9, 16, 5, 19, 0, 21);
  ctx.bezierCurveTo(-5, 19, -9, 16, -9, 10);
  ctx.lineTo(-9, 3);
  ctx.closePath();
  ctx.fill();
  ctx.strokeStyle = '#121815';
  ctx.lineWidth = 1.6;
  ctx.beginPath();
  ctx.moveTo(-4, 10);
  ctx.lineTo(-1, 13);
  ctx.lineTo(5, 6);
  ctx.stroke();
  ctx.restore();
}

document.getElementById('fetchBtn').addEventListener('click', ()=>{
  const url = document.getElementById('vintedUrl').value.trim();
  if(!url){ setStatus('Lim inn en lenke først.', 'error'); return; }
  fetchFromVinted(url);
});

document.getElementById('useUrlBtn').addEventListener('click', async ()=>{
  const url = document.getElementById('manualImageUrl').value.trim();
  if(!url) return;
  setStatus('Henter bilde …', 'working');
  try{
    const res = await fetch(url);
    const blob = await res.blob();
    lastImageBlob = blob;
    await setCurrentImage(URL.createObjectURL(blob));
    await maybeRemoveBackground();
    setStatus('Bildet ble hentet.', 'success');
  }catch(e){
    try{
      await loadImageViaProxy(url);
      setStatus('Bildet ble hentet.', 'success');
    }catch(e2){
      setStatus('Fikk ikke lastet bildet fra den lenken.', 'error');
    }
  }
});

document.getElementById('fileInput').addEventListener('change', (e)=>{
  const file = e.target.files[0];
  if(!file) return;
  lastImageBlob = file;
  const reader = new FileReader();
  reader.onload = async ()=>{
    await setCurrentImage(reader.result);
    await maybeRemoveBackground();
    setStatus('Bilde lastet opp.', 'success');
  };
  reader.readAsDataURL(file);
});

['itemTitle','itemDetails','itemPrice','itemPriceTotal'].forEach(id=>{
  document.getElementById(id).addEventListener('input', drawCanvas);
});

document.getElementById('removeBgToggle').addEventListener('change', ()=>{
  if(document.getElementById('removeBgToggle').checked){
    maybeRemoveBackground();
  } else if(lastImageBlob){
    setCurrentImage(URL.createObjectURL(lastImageBlob));
    setBgStatus('');
  }
});

document.querySelectorAll('.swatch').forEach(btn=>{
  btn.addEventListener('click', ()=>{
    document.querySelectorAll('.swatch').forEach(b=>b.classList.remove('active'));
    btn.classList.add('active');
    bgColor = btn.dataset.color;
    drawCanvas();
  });
});

document.getElementById('downloadBtn').addEventListener('click', ()=>{
  const link = document.createElement('a');
  link.download = 'solgt.png';
  link.href = canvas.toDataURL('image/png');
  link.click();
});

drawCanvas();
</script>
</body>
</html>
