#<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
<title>液态玻璃 - 可调宽高版</title>
<style>
  * { box-sizing: border-box; margin: 0; padding: 0; -webkit-tap-highlight-color: transparent; }

  html, body {
    height: 100%;
    background: #08080b;
    color: #fff;
    font-family: -apple-system, "PingFang SC", "Microsoft YaHei", sans-serif;
    overflow: hidden;
  }

  .stage-wrap {
    position: fixed;
    inset: 0;
    overflow: hidden;
    background: #08080b;
  }

  canvas {
    position: absolute;
    inset: 0;
    width: 100%;
    height: 100%;
    display: block;
    touch-action: none;
  }

  .top-btn {
    position: absolute;
    top: 14px;
    width: 46px;
    height: 46px;
    border-radius: 50%;
    border: 1px solid rgba(255,255,255,.22);
    background: rgba(20,20,26,.62);
    backdrop-filter: blur(16px);
    -webkit-backdrop-filter: blur(16px);
    color: #fff;
    display: flex;
    align-items: center;
    justify-content: center;
    z-index: 30;
    box-shadow: 0 8px 24px rgba(0,0,0,.35);
    transition: transform .12s ease, background .15s ease, border-color .15s ease;
  }

  .top-btn:active { transform: scale(.92); }

  .settings-btn { right: 14px; }
  .settings-btn.open { background: rgba(80,120,255,.35); }

  .lock-btn { right: 70px; }
  .lock-btn.locked {
    background: rgba(255,150,80,.38);
    border-color: rgba(255,180,120,.65);
    color: #ffd8b0;
  }

  .panel {
    position: absolute;
    top: 70px;
    right: 14px;
    width: min(310px, calc(100vw - 28px));
    padding: 16px 16px 12px;
    border-radius: 22px;
    background: rgba(18,18,24,.90);
    backdrop-filter: blur(22px);
    -webkit-backdrop-filter: blur(22px);
    border: 1px solid rgba(255,255,255,.16);
    box-shadow: 0 18px 46px rgba(0,0,0,.5);
    z-index: 25;
    opacity: 0;
    pointer-events: none;
    transform: translateY(-10px) scale(.97);
    transition: opacity .18s ease, transform .18s ease;
    max-height: calc(100vh - 90px);
    overflow-y: auto;
  }

  .panel.open {
    opacity: 1;
    pointer-events: auto;
    transform: translateY(0) scale(1);
  }

  .panel-title {
    font-size: 14px;
    font-weight: 700;
    color: #fff;
    margin-bottom: 12px;
  }

  .control-row { margin-bottom: 10px; }
  .control-row:last-child { margin-bottom: 2px; }

  .control-head {
    display: flex;
    justify-content: space-between;
    font-size: 12px;
    color: #dcdcdc;
    margin-bottom: 4px;
    font-weight: 600;
  }

  .control-val {
    color: #8ab4ff;
    font-variant-numeric: tabular-nums;
  }

  input[type="range"] {
    width: 100%;
    height: 7px;
    border-radius: 999px;
    outline: none;
    -webkit-appearance: none;
    appearance: none;
    background: linear-gradient(90deg, #4dabf7, #9775fa);
  }

  input[type="range"]::-webkit-slider-thumb {
    -webkit-appearance: none;
    appearance: none;
    width: 22px;
    height: 22px;
    border-radius: 50%;
    background: #fff;
    border: 2px solid #74c0fc;
    box-shadow: 0 2px 8px rgba(0,0,0,.45);
  }

  .fallback {
    position: absolute;
    inset: 0;
    display: none;
    align-items: center;
    justify-content: center;
    padding: 24px;
    text-align: center;
    color: #ffb3b3;
    font-size: 14px;
    z-index: 5;
  }
</style>
</head>
<body>

<div class="stage-wrap" id="stageWrap">
  <canvas id="glCanvas"></canvas>

  <button class="top-btn lock-btn" id="lockBtn" aria-label="锁定">
    <svg id="lockIcon" viewBox="0 0 24 24" width="22" height="22" fill="none" stroke="currentColor" stroke-width="1.9" stroke-linecap="round" stroke-linejoin="round">
      <rect x="4" y="11" width="16" height="10" rx="2"></rect>
      <path d="M8 11V7a4 4 0 0 1 7.6-1.7"></path>
    </svg>
  </button>

  <button class="top-btn settings-btn" id="settingsBtn" aria-label="设置">
    <svg viewBox="0 0 24 24" width="22" height="22" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round">
      <circle cx="12" cy="12" r="3"></circle>
      <path d="M19.4 15a1.65 1.65 0 0 0 .33 1.82l.06.06a2 2 0 1 1-2.83 2.83l-.06-.06a1.65 1.65 0 0 0-1.82-.33 1.65 1.65 0 0 0-1 1.51V21a2 2 0 1 1-4 0v-.09A1.65 1.65 0 0 0 9 19.4a1.65 1.65 0 0 0-1.82.33l-.06.06a2 2 0 1 1-2.83-2.83l.06-.06a1.65 1.65 0 0 0 .33-1.82 1.65 1.65 0 0 0-1.51-1H3a2 2 0 1 1 0-4h.09A1.65 1.65 0 0 0 4.6 9a1.65 1.65 0 0 0-.33-1.82l-.06-.06a2 2 0 1 1 2.83-2.83l.06.06a1.65 1.65 0 0 0 1.82.33H9a1.65 1.65 0 0 0 1-1.51V3a2 2 0 1 1 4 0v.09a1.65 1.65 0 0 0 1 1.51 1.65 1.65 0 0 0 1.82-.33l.06-.06a2 2 0 1 1 2.83 2.83l-.06.06a1.65 1.65 0 0 0-.33 1.82V9a1.65 1.65 0 0 0 1.51 1H21a2 2 0 1 1 0 4h-.09a1.65 1.65 0 0 0-1.51 1z"></path>
    </svg>
  </button>

  <div class="panel" id="panel">
    <div class="panel-title">液态玻璃设置</div>

    <div class="control-row">
      <div class="control-head"><span>宽度</span><span class="control-val" id="widthVal">240px</span></div>
      <input type="range" id="widthRange" min="110" max="360" value="240" step="2">
    </div>

    <div class="control-row">
      <div class="control-head"><span>高度</span><span class="control-val" id="heightVal">180px</span></div>
      <input type="range" id="heightRange" min="80" max="320" value="180" step="2">
    </div>

    <div class="control-row">
      <div class="control-head"><span>圆角</span><span class="control-val" id="radiusVal">54px</span></div>
      <input type="range" id="radiusRange" min="0" max="180" value="54" step="1">
    </div>

    <div class="control-row">
      <div class="control-head"><span>透明度</span><span class="control-val" id="alphaVal">35%</span></div>
      <input type="range" id="alphaRange" min="0" max="100" value="35" step="1">
    </div>

    <div class="control-row">
      <div class="control-head"><span>折射强度</span><span class="control-val" id="refractVal">65</span></div>
      <input type="range" id="refractRange" min="0" max="100" value="65" step="1">
    </div>

    <div class="control-row">
      <div class="control-head"><span>模糊</span><span class="control-val" id="blurVal">40</span></div>
      <input type="range" id="blurRange" min="0" max="100" value="40" step="1">
    </div>
  </div>

  <div class="fallback" id="fallback">当前浏览器不支持 WebGL</div>
</div>

<script>
(() => {
  const canvas = document.getElementById('glCanvas');
  const fallback = document.getElementById('fallback');
  const stageWrap = document.getElementById('stageWrap');
  const settingsBtn = document.getElementById('settingsBtn');
  const lockBtn = document.getElementById('lockBtn');
  const panel = document.getElementById('panel');

  const gl = canvas.getContext('webgl', { antialias: true, alpha: false })
          || canvas.getContext('experimental-webgl');

  if (!gl) {
    fallback.style.display = 'flex';
    return;
  }

  const vsSource = `
    attribute vec2 aPos;
    void main() {
      gl_Position = vec4(aPos, 0.0, 1.0);
    }
  `;

  const fsSource = `
    precision highp float;

    uniform vec2 uRes;
    uniform vec2 uCenter;
    uniform vec2 uSize;
    uniform vec2 uPull;
    uniform float uRadius;
    uniform float uAlpha;
    uniform float uRefract;
    uniform float uBlur;
    uniform float uTime;

    float sdRoundBox(vec2 p, vec2 b, float r) {
      vec2 q = abs(p) - b + vec2(r);
      return min(max(q.x, q.y), 0.0) + length(max(q, 0.0)) - r;
    }

    vec3 bgColor(vec2 p) {
      vec2 uv = p / uRes;
      float t = uTime * 0.25;

      vec3 col = vec3(0.028, 0.030, 0.045);

      col += vec3(0.95, 0.22, 0.38) * 0.42 * smoothstep(0.42, 0.0,
        length(p - vec2(uRes.x * (0.22 + 0.04 * sin(t)), uRes.y * 0.28)) / uRes.y);

      col += vec3(0.20, 0.52, 0.95) * 0.40 * smoothstep(0.42, 0.0,
        length(p - vec2(uRes.x * (0.80 + 0.03 * cos(t)), uRes.y * 0.22)) / uRes.y);

      col += vec3(0.18, 0.78, 0.42) * 0.34 * smoothstep(0.42, 0.0,
        length(p - vec2(uRes.x * 0.28, uRes.y * (0.82 + 0.03 * sin(t * 1.3)))) / uRes.y);

      col += vec3(0.95, 0.70, 0.16) * 0.36 * smoothstep(0.40, 0.0,
        length(p - vec2(uRes.x * 0.78, uRes.y * 0.80)) / uRes.y);

      float stripe = sin((p.x + p.y * 0.65) * 0.045);
      col += vec3(0.85, 0.82, 0.76) * smoothstep(0.90, 0.995, stripe) * 0.055;

      vec2 g = abs(fract(p / 44.0) - 0.5);
      float gridLine = smoothstep(0.47, 0.495, max(g.x, g.y));
      col = mix(col, vec3(0.75), gridLine * 0.065);

      float hLine = smoothstep(0.97, 0.995, sin(p.y * 0.11));
      float vLine = smoothstep(0.97, 0.995, sin(p.x * 0.11));
      col += vec3(0.75) * (hLine + vLine) * 0.025;

      float vig = smoothstep(0.25, 1.0, length(uv - 0.5));
      col *= 1.0 - vig * 0.38;

      return col;
    }

    vec3 bgBlur(vec2 p, float r) {
      if (r <= 0.001) return bgColor(p);
      vec2 d1 = vec2(r, 0.0);
      vec2 d2 = vec2(0.0, r);
      vec2 d3 = vec2(r, r) * 0.7071;
      vec2 d4 = vec2(r, -r) * 0.7071;

      vec3 c = bgColor(p);
      c += bgColor(p + d1);
      c += bgColor(p - d1);
      c += bgColor(p + d2);
      c += bgColor(p - d2);
      c += bgColor(p + d3);
      c += bgColor(p - d3);
      c += bgColor(p + d4);
      c += bgColor(p - d4);
      return c / 9.0;
    }

    void main() {
      vec2 p = vec2(gl_FragCoord.x, uRes.y - gl_FragCoord.y);

      float pullLen = length(uPull);
      float minGlass = max(min(uSize.x, uSize.y), 1.0);
      float pullAmt = pullLen / minGlass;
      bool pulling = pullLen > 0.5;

      vec2 pullDir = pulling ? uPull / pullLen : vec2(0.0);
      vec2 pullPerp = vec2(-pullDir.y, pullDir.x);

      vec2 centerNow = uCenter + uPull * 0.30;
      vec2 q = p - centerNow;
      vec2 b = uSize * 0.5;

      if (pulling) {
        float k = min(pullAmt, 1.0);
        float stretch = 1.0 + k * 0.06;
        float squeeze = 1.0 - k * 0.025;

        float along = dot(q, pullDir);
        float across = dot(q, pullPerp);

        along /= stretch;
        across /= squeeze;

        q = along * pullDir + across * pullPerp;
      }

      float dist = sdRoundBox(q, b, uRadius);
      float mask = smoothstep(1.4, -1.4, dist);

      vec3 base = bgColor(p);

      float shadow = (1.0 - smoothstep(0.0, 42.0, dist)) * 0.42;
      base *= 1.0 - shadow;

      vec3 glass = base;

      if (mask > 0.001) {
        vec2 n = q / max(b, vec2(1.0));
        float r = length(n);

        vec2 dir = r > 1e-4 ? n / r : vec2(0.0);
        float centerFade = smoothstep(0.0, 0.20, r);

        float insideDepth = clamp(-dist / max(min(b.x, b.y) * 0.55, 1.0), 0.0, 1.0);
        float rim = 1.0 - insideDepth;
        float rim2 = rim * rim;
        float rim3 = rim2 * rim;

        float pullGlow = pulling ? clamp(pullAmt * 1.6, 0.0, 1.0) : 0.0;
        float strength = (uRefract / 100.0) * (1.0 + pullGlow * 0.35);

        float bend = (0.40 * rim2 + 0.28 * rim3) * strength * min(b.x, b.y) * centerFade;
        vec2 refractVec = -dir * bend + n * bend * 0.14 * rim;

        if (pulling) {
          refractVec += pullDir * (pullLen * 0.08 * rim2);
        }

        vec2 chroma = dir * (0.010 + 0.08 * rim2) * strength * min(b.x, b.y) * centerFade;

        float blurR = uBlur * 0.18;

        vec2 spR = p + refractVec - chroma;
        vec2 spG = p + refractVec;
        vec2 spB = p + refractVec + chroma;

        glass = vec3(
          bgBlur(spR, blurR).r,
          bgBlur(spG, blurR).g,
          bgBlur(spB, blurR).b
        );

        glass = mix(glass, glass * 1.035 + 0.006, 0.30);

        float a = clamp(uAlpha / 100.0, 0.0, 1.0);
        glass = mix(glass, vec3(0.72), a * 0.12);

        float edgeBand = smoothstep(0.0, 5.0, -dist) * (1.0 - smoothstep(3.0, 18.0, -dist));
        glass += vec3(0.9, 0.92, 0.95) * edgeBand * 0.14;

        float topShine = smoothstep(0.50, 0.98, -n.y) * smoothstep(0.65, -0.25, n.x);
        glass += vec3(0.9, 0.9, 0.88) * topShine * 0.06;

        if (pulling) {
          float facing = pow(max(dot(n, pullDir), 0.0), 2.5);
          float edgeSpec = facing * smoothstep(0.10, 0.65, rim) * pullGlow;
          glass += vec3(1.0, 0.98, 0.94) * edgeSpec * 0.45;

          float side = dot(n, pullPerp);
          float flow = pow(0.5 + 0.5 * sin(side * 7.5 - uTime * 7.0), 4.0);
          glass += vec3(0.86, 0.95, 1.0) * flow * rim2 * pullGlow * 0.26;

          float sweep = smoothstep(0.65, 0.0, abs(side)) * pullGlow * 0.06;
          glass += vec3(0.78, 0.88, 1.0) * sweep * rim;
        }

        float bottomShade = smoothstep(0.55, 1.0, n.y) * 0.16;
        glass *= 1.0 - bottomShade;

        float innerRim = 1.0 - smoothstep(0.0, 2.4, abs(dist + 1.2));
        glass = mix(glass, vec3(0.92), innerRim * 0.10);
      }

      vec3 color = mix(base, glass, mask);

      float border = 1.0 - smoothstep(0.0, 1.8, abs(dist));
      color = mix(color, vec3(0.82), border * 0.30);

      color = color / (vec3(1.0) + color * 0.35);
      color = clamp(color, 0.0, 1.0);

      gl_FragColor = vec4(color, 1.0);
    }
  `;

  function compile(type, src) {
    const sh = gl.createShader(type);
    gl.shaderSource(sh, src);
    gl.compileShader(sh);
    if (!gl.getShaderParameter(sh, gl.COMPILE_STATUS)) {
      console.error(gl.getShaderInfoLog(sh));
      return null;
    }
    return sh;
  }

  const vs = compile(gl.VERTEX_SHADER, vsSource);
  const fs = compile(gl.FRAGMENT_SHADER, fsSource);
  if (!vs || !fs) return;

  const prog = gl.createProgram();
  gl.attachShader(prog, vs);
  gl.attachShader(prog, fs);
  gl.linkProgram(prog);
  if (!gl.getProgramParameter(prog, gl.LINK_STATUS)) {
    console.error(gl.getProgramInfoLog(prog));
    return;
  }
  gl.useProgram(prog);

  const buffer = gl.createBuffer();
  gl.bindBuffer(gl.ARRAY_BUFFER, buffer);
  gl.bufferData(gl.ARRAY_BUFFER, new Float32Array([
    -1, -1, 1, -1, -1, 1,
    -1, 1, 1, -1, 1, 1
  ]), gl.STATIC_DRAW);

  const aPos = gl.getAttribLocation(prog, 'aPos');
  gl.enableVertexAttribArray(aPos);
  gl.vertexAttribPointer(aPos, 2, gl.FLOAT, false, 0, 0);

  const loc = {
    res: gl.getUniformLocation(prog, 'uRes'),
    center: gl.getUniformLocation(prog, 'uCenter'),
    size: gl.getUniformLocation(prog, 'uSize'),
    pull: gl.getUniformLocation(prog, 'uPull'),
    radius: gl.getUniformLocation(prog, 'uRadius'),
    alpha: gl.getUniformLocation(prog, 'uAlpha'),
    refract: gl.getUniformLocation(prog, 'uRefract'),
    blur: gl.getUniformLocation(prog, 'uBlur'),
    time: gl.getUniformLocation(prog, 'uTime')
  };

  const widthRange = document.getElementById('widthRange');
  const heightRange = document.getElementById('heightRange');
  const radiusRange = document.getElementById('radiusRange');
  const alphaRange = document.getElementById('alphaRange');
  const refractRange = document.getElementById('refractRange');
  const blurRange = document.getElementById('blurRange');

  const widthVal = document.getElementById('widthVal');
  const heightVal = document.getElementById('heightVal');
  const radiusVal = document.getElementById('radiusVal');
  const alphaVal = document.getElementById('alphaVal');
  const refractVal = document.getElementById('refractVal');
  const blurVal = document.getElementById('blurVal');

  let cssW = 1, cssH = 1;
  let scaleX = 1, scaleY = 1;
  let center = { x: 0, y: 0 };
  let centerInited = false;
  let panelOpen = false;

  let locked = false;
  let dragging = false;
  let lockedDrag = false;
  let startX = 0, startY = 0, startCX = 0, startCY = 0;

  let pull = { x: 0, y: 0 };
  let pullVel = { x: 0, y: 0 };
  let pullTarget = { x: 0, y: 0 };
  let lastTime = 0;

  function getCssSize() {
    return {
      w: Math.max(40, Number(widthRange.value)),
      h: Math.max(40, Number(heightRange.value))
    };
  }

  function getMaxPull() {
    const { w, h } = getCssSize();
    return Math.min(Math.min(w, h) * 0.7, 150);
  }

  function softLimit(x, y, maxLen) {
    const len = Math.hypot(x, y);
    if (len < 1e-4) return { x: 0, y: 0 };
    const newLen = maxLen * Math.tanh(len / maxLen);
    return { x: (x / len) * newLen, y: (y / len) * newLen };
  }

  function resize() {
    const rect = stageWrap.getBoundingClientRect();
    cssW = Math.max(1, rect.width);
    cssH = Math.max(1, rect.height);

    const dpr = Math.min(window.devicePixelRatio || 1, 2);
    canvas.width = Math.floor(cssW * dpr);
    canvas.height = Math.floor(cssH * dpr);

    scaleX = canvas.width / cssW;
    scaleY = canvas.height / cssH;

    gl.viewport(0, 0, canvas.width, canvas.height);

    if (!centerInited) {
      center.x = cssW / 2;
      center.y = cssH / 2;
      centerInited = true;
    }
    clampCenter();
  }

  function clampCenter() {
    const { w, h } = getCssSize();
    const padX = Math.max(0, cssW - w) / 2;
    const padY = Math.max(0, cssH - h) / 2;
    center.x = Math.max(padX, Math.min(cssW - padX, center.x));
    center.y = Math.max(padY, Math.min(cssH - padY, center.y));
  }

  function syncLabels() {
    widthVal.textContent = widthRange.value + 'px';
    heightVal.textContent = heightRange.value + 'px';
    radiusVal.textContent = radiusRange.value + 'px';
    alphaVal.textContent = alphaRange.value + '%';
    refractVal.textContent = refractRange.value;
    blurVal.textContent = blurRange.value;
  }

  [widthRange, heightRange, radiusRange, alphaRange, refractRange, blurRange].forEach(el => {
    el.addEventListener('input', () => {
      syncLabels();
      clampCenter();
    });
  });

  function setPanel(open) {
    panelOpen = open;
    panel.classList.toggle('open', open);
    settingsBtn.classList.toggle('open', open);
  }

  settingsBtn.addEventListener('click', (e) => {
    e.stopPropagation();
    setPanel(!panelOpen);
  });

  lockBtn.addEventListener('click', (e) => {
    e.stopPropagation();
    locked = !locked;
    lockBtn.classList.toggle('locked', locked);

    const icon = document.getElementById('lockIcon');
    if (locked) {
      icon.innerHTML = `
        <rect x="4" y="11" width="16" height="10" rx="2"></rect>
        <path d="M8 11V7a4 4 0 0 1 8 0v4"></path>
      `;
    } else {
      icon.innerHTML = `
        <rect x="4" y="11" width="16" height="10" rx="2"></rect>
        <path d="M8 11V7a4 4 0 0 1 7.6-1.7"></path>
      `;
      pull.x = pull.y = 0;
      pullVel.x = pullVel.y = 0;
      pullTarget.x = pullTarget.y = 0;
    }
  });

  function isInsideGlass(x, y) {
    const { w, h } = getCssSize();
    return (
      x >= center.x - w / 2 &&
      x <= center.x + w / 2 &&
      y >= center.y - h / 2 &&
      y <= center.y + h / 2
    );
  }

  canvas.addEventListener('pointerdown', (e) => {
    if (panelOpen) {
      setPanel(false);
      return;
    }

    const rect = canvas.getBoundingClientRect();
    const x = e.clientX - rect.left;
    const y = e.clientY - rect.top;

    if (!isInsideGlass(x, y)) return;

    dragging = true;
    lockedDrag = locked;

    canvas.setPointerCapture(e.pointerId);
    startX = x;
    startY = y;

    if (locked) {
      pullTarget.x = 0;
      pullTarget.y = 0;
    } else {
      startCX = center.x;
      startCY = center.y;
    }
  });

  canvas.addEventListener('pointermove', (e) => {
    if (!dragging) return;

    const rect = canvas.getBoundingClientRect();
    const x = e.clientX - rect.left;
    const y = e.clientY - rect.top;

    if (lockedDrag) {
      const dx = x - startX;
      const dy = y - startY;
      const limited = softLimit(dx, dy, getMaxPull());
      pullTarget.x = limited.x;
      pullTarget.y = limited.y;
    } else {
      center.x = startCX + (x - startX);
      center.y = startCY + (y - startY);
      clampCenter();
    }
  });

  function endDrag(e) {
    if (!dragging) return;

    dragging = false;
    if (lockedDrag) {
      pullTarget.x = 0;
      pullTarget.y = 0;
    }
    lockedDrag = false;

    try { canvas.releasePointerCapture(e.pointerId); } catch (_) {}
  }

  canvas.addEventListener('pointerup', endDrag);
  canvas.addEventListener('pointercancel', endDrag);

  window.addEventListener('resize', () => resize());

  function updateSpring(dt) {
    if (!locked) {
      pull.x = pull.y = 0;
      pullVel.x = pullVel.y = 0;
      return;
    }

    const active = dragging && lockedDrag;
    const k = active ? 190 : 300;
    const c = active ? 15 : 11;

    const tx = active ? pullTarget.x : 0;
    const ty = active ? pullTarget.y : 0;

    const ax = (tx - pull.x) * k - pullVel.x * c;
    const ay = (ty - pull.y) * k - pullVel.y * c;

    pullVel.x += ax * dt;
    pullVel.y += ay * dt;
    pull.x += pullVel.x * dt;
    pull.y += pullVel.y * dt;

    const maxP = getMaxPull() * 1.3;
    const len = Math.hypot(pull.x, pull.y);
    if (len > maxP) {
      pull.x = (pull.x / len) * maxP;
      pull.y = (pull.y / len) * maxP;
    }
  }

  function render(now) {
    const t = now * 0.001;
    const dt = lastTime ? Math.min(t - lastTime, 0.033) : 0.016;
    lastTime = t;

    updateSpring(dt);

    const { w, h } = getCssSize();
    const radiusCss = Math.min(Number(radiusRange.value), Math.min(w, h) / 2);
    const scaleAvg = (scaleX + scaleY) * 0.5;

    gl.uniform2f(loc.res, canvas.width, canvas.height);
    gl.uniform2f(loc.center, center.x * scaleX, center.y * scaleY);
    gl.uniform2f(loc.size, w * scaleX, h * scaleY);
    gl.uniform2f(loc.pull, pull.x * scaleX, pull.y * scaleY);
    gl.uniform1f(loc.radius, radiusCss * scaleAvg);
    gl.uniform1f(loc.alpha, Number(alphaRange.value));
    gl.uniform1f(loc.refract, Number(refractRange.value));
    gl.uniform1f(loc.blur, Number(blurRange.value));
    gl.uniform1f(loc.time, t);

    gl.drawArrays(gl.TRIANGLES, 0, 6);
    requestAnimationFrame(render);
  }

  syncLabels();
  resize();
  requestAnimationFrame(render);
})();
</script>
</body>
</html>
