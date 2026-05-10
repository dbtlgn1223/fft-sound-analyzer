<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover">
<meta name="theme-color" content="#050a12">
<meta name="mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
<meta name="apple-mobile-web-app-title" content="FFT 분석기">
<title>FFT 소리 분석기</title>
<link rel="manifest" href="manifest.json">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Share+Tech+Mono&family=Orbitron:wght@400;700&display=swap" rel="stylesheet">
<style>
  :root {
    --bg: #050a12;
    --surface: #0b1624;
    --border: #112233;
    --cyan: #00f0ff;
    --green: #00ff9d;
    --yellow: #ffe500;
    --orange: #ff7700;
    --red: #ff2255;
    --text: #7ab8cc;
    --dim: #1e3a4a;
    --safe-top: env(safe-area-inset-top, 0px);
    --safe-bottom: env(safe-area-inset-bottom, 0px);
  }

  * { margin: 0; padding: 0; box-sizing: border-box; -webkit-tap-highlight-color: transparent; }

  html, body {
    height: 100%; width: 100%;
    background: var(--bg);
    color: var(--text);
    font-family: 'Share Tech Mono', monospace;
    overflow: hidden;
    touch-action: manipulation;
  }

  /* Noise texture */
  body::after {
    content: '';
    position: fixed; inset: 0;
    background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 256 256' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)' opacity='0.04'/%3E%3C/svg%3E");
    pointer-events: none;
    z-index: 998;
    opacity: 0.4;
  }

  /* ── LAYOUT ── */
  #app {
    display: flex;
    flex-direction: column;
    height: 100%;
    padding-top: var(--safe-top);
    padding-bottom: var(--safe-bottom);
  }

  /* ── HEADER ── */
  header {
    flex-shrink: 0;
    padding: 12px 16px 10px;
    background: var(--surface);
    border-bottom: 1px solid var(--border);
    display: flex;
    align-items: center;
    justify-content: space-between;
  }
  .logo {
    font-family: 'Orbitron', sans-serif;
    font-size: 0.85rem;
    font-weight: 700;
    color: var(--cyan);
    letter-spacing: 2px;
    text-shadow: 0 0 12px rgba(0,240,255,0.5);
  }
  .logo span { color: var(--green); }
  .live-badge {
    display: flex; align-items: center; gap: 5px;
    font-size: 0.6rem;
    letter-spacing: 2px;
    color: var(--dim);
  }
  .live-dot {
    width: 7px; height: 7px; border-radius: 50%;
    background: var(--dim);
    transition: all 0.3s;
  }
  .live-dot.on { background: var(--green); box-shadow: 0 0 8px var(--green); animation: blink 1.4s infinite; }
  @keyframes blink { 0%,100%{opacity:1} 50%{opacity:0.3} }

  /* ── STATS ROW ── */
  .stats-row {
    flex-shrink: 0;
    display: flex;
    justify-content: space-around;
    padding: 8px 12px;
    background: #070f1a;
    border-bottom: 1px solid var(--border);
  }
  .stat-item { text-align: center; }
  .stat-val {
    font-family: 'Orbitron', sans-serif;
    font-size: 0.8rem;
    color: var(--cyan);
    letter-spacing: 1px;
  }
  .stat-lbl { font-size: 0.5rem; color: var(--dim); letter-spacing: 1.5px; margin-top: 2px; }

  /* ── CANVASES ── */
  .canvas-section {
    position: relative;
    overflow: hidden;
  }
  .section-tag {
    position: absolute;
    top: 6px; left: 10px;
    font-size: 0.52rem;
    letter-spacing: 2px;
    color: var(--dim);
    text-transform: uppercase;
    z-index: 2;
  }
  .section-tag em { color: var(--cyan); font-style: normal; }

  #waveSection { flex: 0 0 22%; border-bottom: 1px solid var(--border); }
  #fftSection  { flex: 1 1 0; border-bottom: 1px solid var(--border); }
  #specSection { flex: 0 0 20%; }

  canvas { display: block; width: 100%; height: 100%; }

  /* ── CONTROLS ── */
  .controls {
    flex-shrink: 0;
    background: var(--surface);
    border-top: 1px solid var(--border);
    padding: 10px 14px 12px;
    display: flex;
    flex-direction: column;
    gap: 10px;
  }

  .ctrl-row {
    display: flex;
    align-items: center;
    gap: 10px;
  }

  /* Big start button */
  #startBtn {
    width: 100%;
    padding: 14px;
    background: transparent;
    border: 1px solid var(--cyan);
    color: var(--cyan);
    font-family: 'Orbitron', sans-serif;
    font-size: 0.8rem;
    font-weight: 700;
    letter-spacing: 3px;
    cursor: pointer;
    text-transform: uppercase;
    transition: all 0.2s;
    position: relative;
    overflow: hidden;
  }
  #startBtn::before {
    content: '';
    position: absolute; inset: 0;
    background: var(--cyan);
    opacity: 0;
    transition: opacity 0.2s;
  }
  #startBtn:active::before { opacity: 0.12; }
  #startBtn.running {
    border-color: var(--red);
    color: var(--red);
    box-shadow: 0 0 16px rgba(255,34,85,0.2);
  }

  /* Scale toggle */
  .toggle-group { display: flex; gap: 0; flex: 0 0 auto; }
  .tog-btn {
    padding: 7px 12px;
    background: transparent;
    border: 1px solid var(--dim);
    color: var(--dim);
    font-family: 'Share Tech Mono', monospace;
    font-size: 0.6rem;
    letter-spacing: 1px;
    cursor: pointer;
    transition: all 0.2s;
  }
  .tog-btn:first-child { border-radius: 2px 0 0 2px; }
  .tog-btn:last-child  { border-radius: 0 2px 2px 0; margin-left: -1px; }
  .tog-btn.active { border-color: var(--cyan); color: var(--cyan); background: rgba(0,240,255,0.08); }

  /* Sliders */
  .slider-wrap { flex: 1; display: flex; flex-direction: column; gap: 3px; }
  .slider-top { display: flex; justify-content: space-between; font-size: 0.55rem; color: var(--dim); }
  .slider-top span { color: var(--cyan); }
  input[type=range] {
    -webkit-appearance: none;
    width: 100%; height: 3px;
    background: var(--border);
    outline: none; cursor: pointer;
    border-radius: 2px;
  }
  input[type=range]::-webkit-slider-thumb {
    -webkit-appearance: none;
    width: 18px; height: 18px;
    border-radius: 50%;
    background: var(--cyan);
    box-shadow: 0 0 8px var(--cyan);
  }

  /* Level bar */
  .level-row { display: flex; align-items: center; gap: 8px; }
  .level-label { font-size: 0.55rem; color: var(--dim); letter-spacing: 1px; white-space: nowrap; }
  .level-track {
    flex: 1; height: 6px;
    background: var(--border);
    border-radius: 3px;
    overflow: hidden;
  }
  .level-fill {
    height: 100%; width: 0%;
    background: linear-gradient(90deg, var(--green) 0%, var(--cyan) 40%, var(--yellow) 70%, var(--red) 100%);
    border-radius: 3px;
    transition: width 0.04s;
  }
  .level-db { font-family: 'Orbitron', sans-serif; font-size: 0.65rem; color: var(--cyan); min-width: 42px; text-align: right; }

  /* Peak freq */
  .peak-row { display: flex; justify-content: space-between; align-items: center; }
  .peak-label { font-size: 0.55rem; color: var(--dim); letter-spacing: 1px; }
  .peak-val { font-family: 'Orbitron', sans-serif; font-size: 0.85rem; color: var(--orange); letter-spacing: 1px; }

  /* ── OVERLAY ── */
  #overlay {
    position: fixed; inset: 0;
    background: rgba(5,10,18,0.97);
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    gap: 22px;
    z-index: 500;
    padding: 30px;
    backdrop-filter: blur(8px);
  }
  .ov-icon { font-size: 3rem; }
  .ov-title {
    font-family: 'Orbitron', sans-serif;
    font-size: 1.1rem;
    font-weight: 700;
    color: var(--cyan);
    letter-spacing: 3px;
    text-align: center;
    text-shadow: 0 0 20px rgba(0,240,255,0.4);
  }
  .ov-desc {
    font-size: 0.75rem;
    color: var(--text);
    line-height: 1.9;
    text-align: center;
    letter-spacing: 0.5px;
  }
  .ov-btn {
    width: 100%;
    max-width: 280px;
    padding: 16px;
    background: transparent;
    border: 1px solid var(--cyan);
    color: var(--cyan);
    font-family: 'Orbitron', sans-serif;
    font-size: 0.85rem;
    font-weight: 700;
    letter-spacing: 3px;
    cursor: pointer;
    box-shadow: 0 0 30px rgba(0,240,255,0.2);
    transition: all 0.2s;
  }
  .ov-btn:active { background: rgba(0,240,255,0.1); }
  .ov-hint {
    font-size: 0.6rem;
    color: var(--dim);
    text-align: center;
    line-height: 1.8;
    letter-spacing: 0.5px;
  }
  .err-msg { color: var(--red); font-size: 0.7rem; text-align: center; display: none; }

  /* install hint */
  .install-hint {
    position: fixed;
    bottom: calc(var(--safe-bottom) + 12px);
    left: 50%; transform: translateX(-50%);
    background: rgba(11,22,36,0.95);
    border: 1px solid var(--border);
    border-radius: 8px;
    padding: 10px 16px;
    font-size: 0.6rem;
    color: var(--text);
    letter-spacing: 0.5px;
    z-index: 600;
    text-align: center;
    line-height: 1.7;
    max-width: 280px;
    display: none;
  }
  .install-hint strong { color: var(--cyan); }
  .install-close {
    position: absolute; top: 4px; right: 8px;
    background: none; border: none;
    color: var(--dim); cursor: pointer;
    font-size: 0.9rem;
  }
</style>
</head>
<body>

<!-- Overlay -->
<div id="overlay">
  <div class="ov-icon">🎙</div>
  <div class="ov-title">FFT 소리 분석기</div>
  <div class="ov-desc">
    마이크로 소리를 입력하면<br>
    <strong style="color:var(--cyan)">푸리에 변환(FFT)</strong>으로<br>
    주파수 스펙트럼을 실시간 시각화합니다
  </div>
  <button class="ov-btn" onclick="startAudio()">▶ 마이크 시작</button>
  <div class="ov-hint">
    Chrome 브라우저에서 최적으로 동작합니다<br>
    마이크 권한 허용이 필요합니다
  </div>
  <div class="err-msg" id="errMsg">마이크 접근이 거부되었습니다.<br>브라우저 설정 → 사이트 설정 → 마이크에서 허용해 주세요.</div>
</div>

<!-- Install hint -->
<div class="install-hint" id="installHint">
  <button class="install-close" onclick="this.parentElement.style.display='none'">✕</button>
  홈 화면에 앱으로 추가하려면:<br>
  <strong>Chrome 메뉴(⋮) → 홈 화면에 추가</strong>
</div>

<div id="app">
  <!-- Header -->
  <header>
    <div class="logo">FFT<span>·</span>ANALYZER</div>
    <div class="live-badge">
      <div class="live-dot" id="liveDot"></div>
      <span id="liveText">STANDBY</span>
    </div>
  </header>

  <!-- Stats -->
  <div class="stats-row">
    <div class="stat-item">
      <div class="stat-val" id="statSR">—</div>
      <div class="stat-lbl">SAMPLE RATE</div>
    </div>
    <div class="stat-item">
      <div class="stat-val" id="statFFT">—</div>
      <div class="stat-lbl">FFT SIZE</div>
    </div>
    <div class="stat-item">
      <div class="stat-val" id="statBin">—</div>
      <div class="stat-lbl">BIN RES (Hz)</div>
    </div>
    <div class="stat-item">
      <div class="stat-val" id="statBins">—</div>
      <div class="stat-lbl">BINS</div>
    </div>
  </div>

  <!-- Waveform -->
  <div class="canvas-section" id="waveSection">
    <div class="section-tag"><em>①</em> 파형 · TIME DOMAIN</div>
    <canvas id="waveCanvas"></canvas>
  </div>

  <!-- FFT Spectrum -->
  <div class="canvas-section" id="fftSection">
    <div class="section-tag"><em>②</em> 주파수 스펙트럼 · FREQUENCY DOMAIN (FFT)</div>
    <canvas id="fftCanvas"></canvas>
  </div>

  <!-- Spectrogram -->
  <div class="canvas-section" id="specSection">
    <div class="section-tag"><em>③</em> 스펙트로그램 · SPECTROGRAM (시간×주파수)</div>
    <canvas id="specCanvas"></canvas>
  </div>

  <!-- Controls -->
  <div class="controls">
    <!-- Level + Peak -->
    <div class="level-row">
      <div class="level-label">LEVEL</div>
      <div class="level-track"><div class="level-fill" id="levelFill"></div></div>
      <div class="level-db" id="levelDb">— dB</div>
    </div>
    <div class="peak-row">
      <div class="peak-label">PEAK FREQUENCY</div>
      <div class="peak-val" id="peakFreq">— Hz</div>
    </div>

    <!-- Scale + Smoothing -->
    <div class="ctrl-row">
      <div class="toggle-group">
        <button class="tog-btn active" id="btnLin" onclick="setScale('linear')">LIN</button>
        <button class="tog-btn" id="btnLog" onclick="setScale('log')">LOG</button>
      </div>
      <div class="slider-wrap">
        <div class="slider-top">
          <span>SMOOTH</span><span id="smoothVal">75%</span>
        </div>
        <input type="range" id="smoothSlider" min="0" max="95" value="75" oninput="updateSmooth(this.value)">
      </div>
    </div>

    <!-- FFT Size -->
    <div class="ctrl-row">
      <div class="slider-wrap">
        <div class="slider-top">
          <span>FFT SIZE</span><span id="fftSizeVal">2048</span>
        </div>
        <input type="range" id="fftSlider" min="0" max="4" value="2" oninput="updateFFTSize(this.value)">
      </div>
      <button id="startBtn" onclick="toggleAudio()" style="width:auto;padding:7px 14px;font-size:0.6rem;letter-spacing:2px;">
        ▶ START
      </button>
    </div>
  </div>
</div>

<script>
// ── State ──
let audioCtx, analyser, micStream, animId;
let isRunning = false;
let scale = 'linear';
const FFT_SIZES = [512, 1024, 2048, 4096, 8192];
let fftIdx = 2;
let dataArray, peakHold = [], peakDecay = [];
let spectroOffset = 0;

// ── Canvas refs ──
const waveC = document.getElementById('waveCanvas');
const fftC  = document.getElementById('fftCanvas');
const specC = document.getElementById('specCanvas');
const wCtx  = waveC.getContext('2d');
const fCtx  = fftC.getContext('2d');
const sCtx  = specC.getContext('2d');

// ── Resize ──
function resize() {
  [waveC, fftC, specC].forEach(c => {
    c.width  = c.offsetWidth  * window.devicePixelRatio;
    c.height = c.offsetHeight * window.devicePixelRatio;
  });
  // Reset spectrogram
  sCtx.fillStyle = '#050a12';
  sCtx.fillRect(0, 0, specC.width, specC.height);
  spectroOffset = 0;
}
window.addEventListener('resize', resize);
setTimeout(resize, 100);

// ── Audio start/stop ──
async function startAudio() {
  try {
    micStream = await navigator.mediaDevices.getUserMedia({ audio: { echoCancellation: false, noiseSuppression: false, autoGainControl: false }, video: false });
    audioCtx = new (window.AudioContext || window.webkitAudioContext)();
    analyser = audioCtx.createAnalyser();
    analyser.fftSize = FFT_SIZES[fftIdx];
    analyser.smoothingTimeConstant = 0.75;

    const src = audioCtx.createMediaStreamSource(micStream);
    src.connect(analyser);

    dataArray = new Uint8Array(analyser.frequencyBinCount);
    peakHold  = new Array(analyser.frequencyBinCount).fill(0);
    peakDecay = new Array(analyser.frequencyBinCount).fill(0);

    updateStats();
    document.getElementById('overlay').style.display = 'none';
    setRunning(true);
    draw();
    showInstallHint();
  } catch(e) {
    document.getElementById('errMsg').style.display = 'block';
    console.error(e);
  }
}

function stopAudio() {
  cancelAnimationFrame(animId);
  if (micStream) micStream.getTracks().forEach(t => t.stop());
  if (audioCtx) audioCtx.close();
  setRunning(false);
}

function toggleAudio() {
  if (isRunning) stopAudio();
  else startAudio();
}

function setRunning(v) {
  isRunning = v;
  const btn = document.getElementById('startBtn');
  const dot = document.getElementById('liveDot');
  const txt = document.getElementById('liveText');
  btn.textContent = v ? '■ STOP' : '▶ START';
  btn.classList.toggle('running', v);
  dot.classList.toggle('on', v);
  txt.textContent = v ? 'LIVE' : 'STANDBY';
}

function updateStats() {
  if (!audioCtx || !analyser) return;
  document.getElementById('statSR').textContent  = (audioCtx.sampleRate/1000).toFixed(1)+'k';
  document.getElementById('statFFT').textContent = analyser.fftSize.toLocaleString();
  document.getElementById('statBin').textContent = (audioCtx.sampleRate/analyser.fftSize).toFixed(1);
  document.getElementById('statBins').textContent= analyser.frequencyBinCount;
  document.getElementById('fftSizeVal').textContent = analyser.fftSize.toLocaleString();
}

// ── Controls ──
function setScale(s) {
  scale = s;
  document.getElementById('btnLin').classList.toggle('active', s==='linear');
  document.getElementById('btnLog').classList.toggle('active', s==='log');
}
function updateSmooth(v) {
  document.getElementById('smoothVal').textContent = v+'%';
  if (analyser) analyser.smoothingTimeConstant = v/100;
}
function updateFFTSize(idx) {
  fftIdx = +idx;
  if (!analyser) return;
  analyser.fftSize = FFT_SIZES[fftIdx];
  dataArray = new Uint8Array(analyser.frequencyBinCount);
  peakHold  = new Array(analyser.frequencyBinCount).fill(0);
  peakDecay = new Array(analyser.frequencyBinCount).fill(0);
  updateStats();
}

// ── Color helpers ──
function lerp(a,b,t){ return a+(b-a)*t; }
function lerpHex(c1,c2,t){
  const a=parseInt(c1.slice(1),16), b=parseInt(c2.slice(1),16);
  const r=Math.round(lerp((a>>16)&255,(b>>16)&255,t)).toString(16).padStart(2,'0');
  const g=Math.round(lerp((a>>8)&255,(b>>8)&255,t)).toString(16).padStart(2,'0');
  const bl=Math.round(lerp(a&255,b&255,t)).toString(16).padStart(2,'0');
  return `#${r}${g}${bl}`;
}
function barColor(n){
  if(n<0.5) return lerpHex('#00ff9d','#00f0ff',n*2);
  if(n<0.8) return lerpHex('#00f0ff','#ff7700',(n-0.5)/0.3);
  return lerpHex('#ff7700','#ff2255',(n-0.8)/0.2);
}
function spectroColor(n){
  if(n<0.25) return `rgba(0,${Math.round(n*4*80)},${Math.round(n*4*120)},1)`;
  if(n<0.5){ const t=(n-0.25)/0.25; return `rgba(0,${Math.round(80+t*175)},${Math.round(120-t*80)},1)`; }
  if(n<0.75){ const t=(n-0.5)/0.25; return `rgba(${Math.round(t*255)},${Math.round(255-t*128)},${Math.round(40-t*40)},1)`; }
  const t=(n-0.75)/0.25; return `rgba(255,${Math.round(127-t*127)},0,1)`;
}

// ── Draw ──
function draw(){
  animId = requestAnimationFrame(draw);
  if(!analyser) return;

  const PR = window.devicePixelRatio || 1;

  // ── Waveform ──
  const WW=waveC.width, WH=waveC.height;
  const td = new Uint8Array(analyser.fftSize);
  analyser.getByteTimeDomainData(td);
  wCtx.clearRect(0,0,WW,WH);

  // grid
  wCtx.strokeStyle='rgba(17,34,51,0.8)'; wCtx.lineWidth=1;
  [0.25,0.5,0.75].forEach(y=>{ wCtx.beginPath(); wCtx.moveTo(0,WH*y); wCtx.lineTo(WW,WH*y); wCtx.stroke(); });

  // wave fill
  wCtx.beginPath();
  const sw=WW/td.length;
  td.forEach((v,i)=>{ const y=(v/128)*WH/2; i===0?wCtx.moveTo(0,y):wCtx.lineTo(i*sw,y); });
  wCtx.lineTo(WW,WH/2); wCtx.closePath();
  wCtx.fillStyle='rgba(0,240,255,0.06)'; wCtx.fill();

  // wave line
  wCtx.shadowBlur=6*PR; wCtx.shadowColor='#00f0ff';
  wCtx.strokeStyle='#00f0ff'; wCtx.lineWidth=1.5;
  wCtx.beginPath();
  td.forEach((v,i)=>{ const y=(v/128)*WH/2; i===0?wCtx.moveTo(0,y):wCtx.lineTo(i*sw,y); });
  wCtx.stroke(); wCtx.shadowBlur=0;

  // ── FFT ──
  analyser.getByteFrequencyData(dataArray);
  const FW=fftC.width, FH=fftC.height;
  fCtx.clearRect(0,0,FW,FH);

  // grid
  fCtx.strokeStyle='rgba(17,34,51,0.5)'; fCtx.lineWidth=1;
  [0.25,0.5,0.75].forEach(r=>{ const y=FH*(1-r); fCtx.beginPath(); fCtx.moveTo(0,y); fCtx.lineTo(FW,y); fCtx.stroke(); });

  const bLen=dataArray.length;
  const bCount=Math.min(bLen, Math.floor(FW/2));

  // level
  let sum=0; for(let i=0;i<bLen;i++) sum+=dataArray[i];
  const avg=sum/bLen;
  document.getElementById('levelFill').style.width=(avg/255*100)+'%';
  const db=Math.round(20*Math.log10(avg/255+0.0001));
  document.getElementById('levelDb').textContent=db+' dB';

  // peak freq
  let pIdx=0,pVal=0;
  for(let i=0;i<bLen;i++) if(dataArray[i]>pVal){pVal=dataArray[i];pIdx=i;}
  if(pVal>10 && audioCtx){
    const f=pIdx*audioCtx.sampleRate/analyser.fftSize;
    document.getElementById('peakFreq').textContent=f<1000?Math.round(f)+' Hz':(f/1000).toFixed(2)+' kHz';
  }

  // bars
  const bw=(FW/bCount)-1;
  for(let i=0;i<bCount;i++){
    let n;
    if(scale==='log'){
      const li=Math.pow(i/bCount,1.8)*bLen;
      n=dataArray[Math.min(Math.floor(li),bLen-1)]/255;
    } else {
      n=dataArray[Math.floor(i*bLen/bCount)]/255;
    }
    const bh=n*FH;
    const x=i*(bw+1);
    const col=barColor(n);

    // peak hold
    if(n>peakHold[i]){ peakHold[i]=n; peakDecay[i]=45; }
    else { if(peakDecay[i]>0) peakDecay[i]--; else peakHold[i]=Math.max(0,peakHold[i]-0.006); }

    fCtx.shadowBlur=n>0.5?8:3; fCtx.shadowColor=col;
    fCtx.fillStyle=col; fCtx.globalAlpha=0.9;
    fCtx.fillRect(x,FH-bh,bw,bh);

    // peak line
    fCtx.globalAlpha=1; fCtx.shadowBlur=4; fCtx.shadowColor='#fff';
    fCtx.fillStyle='rgba(255,255,255,0.8)';
    fCtx.fillRect(x,FH-peakHold[i]*FH-1,bw,1.5);
  }
  fCtx.shadowBlur=0; fCtx.globalAlpha=1;

  // freq labels
  if(audioCtx){
    const nyq=audioCtx.sampleRate/2;
    fCtx.fillStyle='rgba(30,58,74,0.9)';
    fCtx.font=`${9*PR}px Share Tech Mono, monospace`;
    fCtx.textAlign='left';
    [100,500,1000,5000,10000].filter(f=>f<nyq).forEach(f=>{
      let x;
      if(scale==='log') x=(Math.pow(f/nyq,1/1.8))*FW;
      else x=(f/nyq)*FW;
      fCtx.fillText(f>=1000?(f/1000)+'k':f, x+2, FH-4);
    });
  }

  // ── Spectrogram ──
  const SW=specC.width, SH=specC.height;
  // shift left by 1px column
  const imgData = sCtx.getImageData(1,0,SW-1,SH);
  sCtx.putImageData(imgData,0,0);
  // draw new column on right
  const colW=Math.ceil(1);
  const step=bLen/SH;
  for(let y=0;y<SH;y++){
    const idx=Math.floor((SH-1-y)*step);
    const n=dataArray[Math.min(idx,bLen-1)]/255;
    sCtx.fillStyle=spectroColor(n);
    sCtx.fillRect(SW-colW,y,colW,1);
  }
}

// ── Install hint ──
function showInstallHint(){
  const ua=navigator.userAgent;
  if(/Android/i.test(ua) && /Chrome/i.test(ua)){
    setTimeout(()=>{ document.getElementById('installHint').style.display='block'; },3000);
  }
}

// ── Service Worker ──
if('serviceWorker' in navigator){
  navigator.serviceWorker.register('sw.js').catch(()=>{});
}
</script>
</body>
</html>
