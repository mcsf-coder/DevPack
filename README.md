<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>3D Backpack UV Preview (1024x1024)</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      background: #141210;
      color: #f0ebe3;
      font-family: system-ui, -apple-system, Segoe UI, Roboto, sans-serif;
      display: flex;
      height: 100vh;
      overflow: hidden;
    }
    #sidebar {
      width: 320px;
      background: #1e1b18;
      border-right: 1px solid #36302a;
      padding: 16px;
      display: flex;
      flex-direction: column;
      gap: 12px;
      overflow-y: auto;
    }
    h1 {
      font-size: 1.05rem;
      font-weight: 700;
      color: #ffde17;
    }
    p.sub {
      font-size: 0.8rem;
      color: #b5aca2;
      line-height: 1.35;
    }
    #uvPreview {
      width: 100%;
      aspect-ratio: 1 / 1;
      border-radius: 6px;
      border: 1px solid #4a4138;
      background: #12100e;
    }
    .row {
      display: flex;
      gap: 8px;
    }
    button {
      flex: 1;
      background: #2d2823;
      color: #f0ebe3;
      border: 1px solid #4d443b;
      padding: 8px 10px;
      border-radius: 6px;
      font-size: 0.78rem;
      font-weight: 600;
      cursor: pointer;
    }
    button:hover {
      background: #3b342d;
      border-color: #ffde17;
    }
    button.primary {
      background: #ffde17;
      color: #191512;
      border-color: #ffde17;
    }
    button.primary:hover {
      background: #ffe854;
    }
    .legend {
      display: flex;
      flex-direction: column;
      gap: 6px;
      font-size: 0.76rem;
    }
    .legend-item {
      display: flex;
      align-items: center;
      gap: 8px;
      background: #27231f;
      padding: 6px 8px;
      border-radius: 6px;
      border: 1px solid #36302a;
    }
    .swatch {
      width: 14px;
      height: 14px;
      border-radius: 3px;
      flex-shrink: 0;
    }
    #viewport {
      flex: 1;
      position: relative;
      cursor: grab;
    }
    #viewport:active {
      cursor: grabbing;
    }
    #hud {
      position: absolute;
      bottom: 14px;
      left: 14px;
      background: rgba(24, 21, 18, 0.88);
      border: 1px solid #3a332c;
      padding: 8px 12px;
      border-radius: 6px;
      font-size: 0.76rem;
      color: #ccc3b8;
      pointer-events: none;
    }
  </style>
</head>
<body>
  <div id="sidebar">
    <div>
      <h1>Tactical Backpack — 3D UV Preview</h1>
      <p class="sub">Self-contained 3D preview mapped to your 6-zone 1024×1024 UV template. Drag to rotate, scroll to zoom.</p>
    </div>

    <canvas id="uvPreview" width="1024" height="1024"></canvas>

    <div class="row">
      <button id="toggleMode">View: Textured</button>
      <button id="downloadTex" class="primary">Download 1024×1024</button>
    </div>

    <div class="row">
      <button id="snapBack">Back</button>
      <button id="snapFront">Straps</button>
      <button id="snapSide">Side</button>
      <button id="toggleSpin">Spin: Off</button>
    </div>

    <div class="legend">
      <div class="legend-item"><span class="swatch" style="background:#3e2f24;border:2px solid #f5b335;"></span><span><b>Top-Left:</b> Main Pack Body &amp; Frame</span></div>
      <div class="legend-item"><span class="swatch" style="background:#5a493c;border:2px solid #b8a696;"></span><span><b>Top-Right:</b> Top Lid &amp; Upper Flap</span></div>
      <div class="legend-item"><span class="swatch" style="background:#f5e614;border:2px solid #ffffff;"></span><span><b>Mid-Right:</b> Hazard Stripes, Latches &amp; Hooks</span></div>
      <div class="legend-item"><span class="swatch" style="background:#14b8f5;border:2px solid #8ce2ff;"></span><span><b>Mid-Left:</b> Glowing Energy Core</span></div>
      <div class="legend-item"><span class="swatch" style="background:#665548;border:2px solid #c9b9aa;"></span><span><b>Low-Right:</b> Lower &amp; Side Pouches</span></div>
      <div class="legend-item"><span class="swatch" style="background:#2e2219;border:2px solid #1e62d0;"></span><span><b>Bottom Strip:</b> Straps, Harness &amp; Base</span></div>
    </div>
  </div>

  <div id="viewport">
    <canvas id="glCanvas"></canvas>
    <div id="hud">Drag: Rotate • Scroll: Zoom • Zero external dependencies (works offline)</div>
  </div>

  <script>
    const ZONES = {
      mainBody:   { x: 32,  y: 32,  w: 444, h: 444, fill: '#3d2e23', border: '#f4b233' },
      topLid:     { x: 512, y: 32,  w: 480, h: 212, fill: '#57463a', border: '#b6a596' },
      yellowTrim: { x: 512, y: 274, w: 480, h: 202, fill: '#f2e60f', border: '#ffffff' },
      cyanCore:   { x: 32,  y: 510, w: 444, h: 216, fill: '#14b4f0', border: '#87e0ff' },
      lowPouch:   { x: 512, y: 510, w: 480, h: 216, fill: '#635246', border: '#c7b8aa' },
      strapsBase: { x: 32,  y: 762, w: 960, h: 230, fill: '#2c2018', border: '#1c5ec9' }
    };

    const texCanvas = document.getElementById('uvPreview');
    const ctx = texCanvas.getContext('2d');
    let templateOnly = false;

    function addNoise(x, y, w, h, alpha = 0.07) {
      ctx.save();
      ctx.beginPath();
      ctx.rect(x, y, w, h);
      ctx.clip();
      for (let py = y; py < y + h; py += 4) {
        for (let px = x; px < x + w; px += 4) {
          const v = ((px * 13 + py * 29) % 17) / 17;
          ctx.fillStyle = v > 0.5 ? `rgba(255,255,255,${alpha})` : `rgba(0,0,0,${alpha * 1.4})`;
          ctx.fillRect(px, py, 2, 2);
        }
      }
      ctx.restore();
    }

    function drawAtlas() {
      ctx.fillStyle = '#221710';
      ctx.fillRect(0, 0, 1024, 1024);

      if (templateOnly) {
        Object.values(ZONES).forEach(z => {
          ctx.fillStyle = z.fill;
          ctx.fillRect(z.x, z.y, z.w, z.h);
          ctx.lineWidth = 8;
          ctx.strokeStyle = z.border;
          ctx.strokeRect(z.x + 4, z.y + 4, z.w - 8, z.h - 8);
        });
        return;
      }

      // 1. Main Body
      {
        const z = ZONES.mainBody;
        const g = ctx.createLinearGradient(z.x, z.y, z.x, z.y + z.h);
        g.addColorStop(0, '#4a382b');
        g.addColorStop(1, '#291e16');
        ctx.fillStyle = g;
        ctx.fillRect(z.x, z.y, z.w, z.h);
        addNoise(z.x, z.y, z.w, z.h, 0.06);

        ctx.strokeStyle = '#68503e';
        ctx.lineWidth = 6;
        ctx.strokeRect(z.x + 14, z.y + 14, z.w - 28, z.h - 28);

        ctx.save();
        ctx.setLineDash([10, 8]);
        ctx.strokeStyle = '#d99b38';
        ctx.lineWidth = 3;
        ctx.strokeRect(z.x + 24, z.y + 24, z.w - 48, z.h - 48);
        ctx.restore();

        for (let r = 0; r < 4; r++) {
          const wy = z.y + 70 + r * 78;
          ctx.fillStyle = '#241a13';
          ctx.fillRect(z.x + 44, wy, z.w - 88, 28);
          for (let c = 0; c < 5; c++) {
            const wx = z.x + 56 + c * 68;
            ctx.fillStyle = '#4e3b2d';
            ctx.fillRect(wx, wy + 3, 56, 22);
            ctx.strokeStyle = '#1b130d';
            ctx.lineWidth = 2;
            ctx.strokeRect(wx, wy + 3, 56, 22);
          }
        }
      }

      // 2. Top Lid
      {
        const z = ZONES.topLid;
        const g = ctx.createLinearGradient(z.x, z.y, z.x, z.y + z.h);
        g.addColorStop(0, '#6a5647');
        g.addColorStop(1, '#493a2f');
        ctx.fillStyle = g;
        ctx.fillRect(z.x, z.y, z.w, z.h);
        addNoise(z.x, z.y, z.w, z.h, 0.07);

        ctx.fillStyle = '#2d231c';
        ctx.fillRect(z.x + 20, z.y + z.h - 36, z.w - 40, 14);
        ctx.save();
        ctx.setLineDash([6, 6]);
        ctx.strokeStyle = '#b6a596';
        ctx.lineWidth = 3;
        ctx.strokeRect(z.x + 14, z.y + 14, z.w - 28, z.h - 28);
        ctx.restore();
      }

      // 3. Yellow Trim & Hazard Stripes
      {
        const z = ZONES.yellowTrim;
        ctx.fillStyle = '#f2e018';
        ctx.fillRect(z.x, z.y, z.w, z.h);

        ctx.save();
        ctx.beginPath();
        ctx.rect(z.x + 14, z.y + 14, z.w - 28, z.h - 28);
        ctx.clip();
        ctx.fillStyle = '#24201b';
        for (let sx = -100; sx < z.w + 100; sx += 46) {
          ctx.beginPath();
          ctx.moveTo(z.x + sx, z.y + z.h);
          ctx.lineTo(z.x + sx + 22, z.y + z.h);
          ctx.lineTo(z.x + sx + 90, z.y);
          ctx.lineTo(z.x + sx + 68, z.y);
          ctx.closePath();
          ctx.fill();
        }
        ctx.restore();

        ctx.fillStyle = '#f5e61d';
        ctx.fillRect(z.x + z.w * 0.52, z.y + 16, z.w * 0.44, z.h - 32);
        ctx.strokeStyle = '#ffffff';
        ctx.lineWidth = 4;
        ctx.strokeRect(z.x + 10, z.y + 10, z.w - 20, z.h - 20);
      }

      // 4. Cyan Glowing Core
      {
        const z = ZONES.cyanCore;
        const g = ctx.createRadialGradient(
          z.x + z.w / 2, z.y + z.h / 2, 20,
          z.x + z.w / 2, z.y + z.h / 2, z.w * 0.6
        );
        g.addColorStop(0, '#9ef0ff');
        g.addColorStop(0.5, '#17b9f5');
        g.addColorStop(1, '#096d9e');
        ctx.fillStyle = g;
        ctx.fillRect(z.x, z.y, z.w, z.h);

        ctx.strokeStyle = 'rgba(255,255,255,0.45)';
        ctx.lineWidth = 3;
        for (let gx = z.x + 36; gx < z.x + z.w - 20; gx += 44) {
          ctx.beginPath();
          ctx.moveTo(gx, z.y + 20);
          ctx.lineTo(gx, z.y + z.h - 20);
          ctx.stroke();
        }
        ctx.strokeStyle = '#b8f3ff';
        ctx.lineWidth = 6;
        ctx.strokeRect(z.x + 12, z.y + 12, z.w - 24, z.h - 24);
      }

      // 5. Lower & Side Pouches
      {
        const z = ZONES.lowPouch;
        const g = ctx.createLinearGradient(z.x, z.y, z.x, z.y + z.h);
        g.addColorStop(0, '#705d4f');
        g.addColorStop(1, '#4f4035');
        ctx.fillStyle = g;
        ctx.fillRect(z.x, z.y, z.w, z.h);
        addNoise(z.x, z.y, z.w, z.h, 0.07);

        ctx.fillStyle = '#3b2f26';
        ctx.fillRect(z.x + 16, z.y + 62, z.w - 32, 12);
        ctx.strokeStyle = '#c7b8aa';
        ctx.lineWidth = 3;
        ctx.strokeRect(z.x + 14, z.y + 14, z.w - 28, z.h - 28);
      }

      // 6. Straps & Base
      {
        const z = ZONES.strapsBase;
        ctx.fillStyle = '#2d2118';
        ctx.fillRect(z.x, z.y, z.w, z.h);
        addNoise(z.x, z.y, z.w, z.h, 0.08);

        ctx.fillStyle = '#1e150f';
        for (let rx = z.x + 20; rx < z.x + z.w - 20; rx += 24) {
          ctx.fillRect(rx, z.y + 20, 10, z.h - 40);
        }
        ctx.strokeStyle = '#3b7be0';
        ctx.lineWidth = 5;
        ctx.strokeRect(z.x + 10, z.y + 10, z.w - 20, z.h - 20);
      }
    }

    drawAtlas();

    // Pure WebGL1 Renderer (Zero External Dependencies)
    const view = document.getElementById('viewport');
    const glCanvas = document.getElementById('glCanvas');
    const gl = glCanvas.getContext('webgl', { antialias: true });

    const vsSource = `
      attribute vec3 aPos;
      attribute vec3 aNorm;
      attribute vec2 aUV;
      uniform mat4 uMVP;
      uniform mat4 uModel;
      varying vec3 vNorm;
      varying vec2 vUV;
      void main() {
        gl_Position = uMVP * vec4(aPos, 1.0);
        vNorm = mat3(uModel) * aNorm;
        vUV = aUV;
      }
    `;

    const fsSource = `
      precision mediump float;
      varying vec3 vNorm;
      varying vec2 vUV;
      uniform sampler2D uTex;
      uniform float uGlow;
      void main() {
        vec4 texCol = texture2D(uTex, vUV);
        vec3 n = normalize(vNorm);
        vec3 lightDir = normalize(vec3(0.55, 0.75, 0.65));
        float diff = max(dot(n, lightDir), 0.0);
        float rim = max(dot(n, normalize(vec3(-0.6, 0.3, -0.7))), 0.0) * 0.25;
        float shade = 0.42 + diff * 0.68 + rim;
        vec3 col = texCol.rgb * shade + texCol.rgb * uGlow;
        gl_FragColor = vec4(col, 1.0);
      }
    `;

    function compileShader(type, src) {
      const s = gl.createShader(type);
      gl.shaderSource(s, src);
      gl.compileShader(s);
      return s;
    }

    const prog = gl.createProgram();
    gl.attachShader(prog, compileShader(gl.VERTEX_SHADER, vsSource));
    gl.attachShader(prog, compileShader(gl.FRAGMENT_SHADER, fsSource));
    gl.linkProgram(prog);
    gl.useProgram(prog);

    const aPos = gl.getAttribLocation(prog, 'aPos');
    const aNorm = gl.getAttribLocation(prog, 'aNorm');
    const aUV = gl.getAttribLocation(prog, 'aUV');
    const uMVP = gl.getUniformLocation(prog, 'uMVP');
    const uModel = gl.getUniformLocation(prog, 'uModel');
    const uGlow = gl.getUniformLocation(prog, 'uGlow');

    const glTex = gl.createTexture();
    function uploadTexture() {
      gl.bindTexture(gl.TEXTURE_2D, glTex);
      gl.texImage2D(gl.TEXTURE_2D, 0, gl.RGBA, gl.RGBA, gl.UNSIGNED_BYTE, texCanvas);
      gl.generateMipmap(gl.TEXTURE_2D);
      gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_MIN_FILTER, gl.LINEAR_MIPMAP_LINEAR);
      gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_MAG_FILTER, gl.LINEAR);
    }
    uploadTexture();

    // Matrix helpers
    function mat4Identity() {
      return new Float32Array([1,0,0,0, 0,1,0,0, 0,0,1,0, 0,0,0,1]);
    }
    function mat4Mul(a, b) {
      const out = new Float32Array(16);
      for (let c = 0; c < 4; c++) {
        for (let r = 0; r < 4; r++) {
          out[c*4+r] = a[0*4+r]*b[c*4+0] + a[1*4+r]*b[c*4+1] + a[2*4+r]*b[c*4+2] + a[3*4+r]*b[c*4+3];
        }
      }
      return out;
    }
    function mat4Perspective(fov, aspect, near, far) {
      const f = 1 / Math.tan(fov / 2);
      const nf = 1 / (near - far);
      return new Float32Array([
        f/aspect, 0, 0, 0,
        0, f, 0, 0,
        0, 0, (far+near)*nf, -1,
        0, 0, 2*far*near*nf, 0
      ]);
    }
    function mat4Translate(tx, ty, tz) {
      return new Float32Array([1,0,0,0, 0,1,0,0, 0,0,1,0, tx,ty,tz,1]);
    }
    function mat4RotateX(rad) {
      const c = Math.cos(rad), s = Math.sin(rad);
      return new Float32Array([1,0,0,0, 0,c,s,0, 0,-s,c,0, 0,0,0,1]);
    }
    function mat4RotateY(rad) {
      const c = Math.cos(rad), s = Math.sin(rad);
      return new Float32Array([c,0,-s,0, 0,1,0,0, s,0,c,0, 0,0,0,1]);
    }

    function createBoxMesh(w, h, d, zone, pos, rotX = 0, glow = 0.0, pad = 18) {
      const hw = w / 2, hh = h / 2, hd = d / 2;
      const u0 = (zone.x + pad) / 1024;
      const u1 = (zone.x + zone.w - pad) / 1024;
      const v0 = (zone.y + pad) / 1024;
      const v1 = (zone.y + zone.h - pad) / 1024;

      const faces = [
        // +Z front
        { n: [0,0,1],  v: [[-hw,-hh, hd],[ hw,-hh, hd],[ hw, hh, hd],[-hw, hh, hd]] },
        // -Z back
        { n: [0,0,-1], v: [[ hw,-hh,-hd],[-hw,-hh,-hd],[-hw, hh,-hd],[ hw, hh,-hd]] },
        // +X right
        { n: [1,0,0],  v: [[ hw,-hh, hd],[ hw,-hh,-hd],[ hw, hh,-hd],[ hw, hh, hd]] },
        // -X left
        { n: [-1,0,0], v: [[-hw,-hh,-hd],[-hw,-hh, hd],[-hw, hh, hd],[-hw, hh,-hd]] },
        // +Y top
        { n: [0,1,0],  v: [[-hw, hh, hd],[ hw, hh, hd],[ hw, hh,-hd],[-hw, hh,-hd]] },
        // -Y bottom
        { n: [0,-1,0], v: [[-hw,-hh,-hd],[ hw,-hh,-hd],[ hw,-hh, hd],[-hw,-hh, hd]] }
      ];

      const verts = [];
      const indices = [];
      const uvs = [[u0,v1],[u1,v1],[u1,v0],[u0,v0]];

      faces.forEach((f, fi) => {
        const base = fi * 4;
        f.v.forEach((p, vi) => {
          verts.push(p[0], p[1], p[2], f.n[0], f.n[1], f.n[2], uvs[vi][0], uvs[vi][1]);
        });
        indices.push(base, base+1, base+2, base, base+2, base+3);
      });

      const vbo = gl.createBuffer();
      gl.bindBuffer(gl.ARRAY_BUFFER, vbo);
      gl.bufferData(gl.ARRAY_BUFFER, new Float32Array(verts), gl.STATIC_DRAW);

      const ibo = gl.createBuffer();
      gl.bindBuffer(gl.ELEMENT_ARRAY_BUFFER, ibo);
      gl.bufferData(gl.ELEMENT_ARRAY_BUFFER, new Uint16Array(indices), gl.STATIC_DRAW);

      const localMat = mat4Mul(mat4Translate(pos[0], pos[1], pos[2]), mat4RotateX(rotX));
      return { vbo, ibo, count: indices.length, localMat, glow };
    }

    const parts = [
      // Main body & armored spine
      createBoxMesh(1.35, 1.65, 0.62, ZONES.mainBody, [0, 0.05, 0]),
      createBoxMesh(1.15, 1.55, 0.12, ZONES.mainBody, [0, 0.05, -0.33]),
      // Top lid & handle
      createBoxMesh(1.40, 0.34, 0.68, ZONES.topLid, [0, 0.96, 0.02]),
      createBoxMesh(0.46, 0.08, 0.12, ZONES.strapsBase, [0, 1.15, -0.05]),
      // Cyan glowing core & brackets
      createBoxMesh(0.56, 0.56, 0.14, ZONES.cyanCore, [0, 0.34, 0.34], 0, 0.35),
      createBoxMesh(0.64, 0.08, 0.18, ZONES.strapsBase, [0, 0.64, 0.35]),
      createBoxMesh(0.64, 0.08, 0.18, ZONES.strapsBase, [0, 0.04, 0.35]),
      // Lower & side pouches
      createBoxMesh(1.16, 0.66, 0.26, ZONES.lowPouch, [0, -0.38, 0.38]),
      createBoxMesh(0.22, 0.88, 0.44, ZONES.lowPouch, [-0.76, -0.14, 0.02]),
      createBoxMesh(0.22, 0.88, 0.44, ZONES.lowPouch, [0.76, -0.14, 0.02]),
      // Yellow latches, hazard trim & straight-angle hanger hooks
      createBoxMesh(0.14, 0.24, 0.08, ZONES.yellowTrim, [-0.36, 0.78, 0.36]),
      createBoxMesh(0.14, 0.24, 0.08, ZONES.yellowTrim, [0.36, 0.78, 0.36]),
      createBoxMesh(0.06, 0.52, 0.18, ZONES.yellowTrim, [-0.88, 0.12, 0.02]),
      createBoxMesh(0.06, 0.52, 0.18, ZONES.yellowTrim, [0.88, 0.12, 0.02]),
      createBoxMesh(0.08, 0.22, 0.08, ZONES.yellowTrim, [-0.82, -0.66, 0.02]),
      createBoxMesh(0.08, 0.22, 0.08, ZONES.yellowTrim, [0.82, -0.66, 0.02]),
      // Base reinforcement & straps
      createBoxMesh(1.38, 0.16, 0.66, ZONES.strapsBase, [0, -0.82, 0.01]),
      createBoxMesh(0.22, 0.10, 0.44, ZONES.strapsBase, [-0.42, 0.76, -0.52], 0.22),
      createBoxMesh(0.22, 1.18, 0.09, ZONES.strapsBase, [-0.42, 0.18, -0.72]),
      createBoxMesh(0.14, 0.10, 0.42, ZONES.strapsBase, [-0.42, -0.46, -0.52], -0.25),
      createBoxMesh(0.22, 0.10, 0.44, ZONES.strapsBase, [0.42, 0.76, -0.52], 0.22),
      createBoxMesh(0.22, 1.18, 0.09, ZONES.strapsBase, [0.42, 0.18, -0.72]),
      createBoxMesh(0.14, 0.10, 0.42, ZONES.strapsBase, [0.42, -0.46, -0.52], -0.25),
      createBoxMesh(0.76, 0.09, 0.07, ZONES.strapsBase, [0, 0.26, -0.75]),
      createBoxMesh(0.14, 0.12, 0.09, ZONES.yellowTrim, [0, 0.26, -0.76])
    ];

    // Orbit state
    let rotY = 0.58;
    let rotX = 0.28;
    let dist = 3.7;
    let dragging = false;
    let lastX = 0, lastY = 0;
    let autoSpin = false;

    view.addEventListener('mousedown', e => {
      dragging = true;
      lastX = e.clientX;
      lastY = e.clientY;
    });
    window.addEventListener('mouseup', () => { dragging = false; });
    window.addEventListener('mousemove', e => {
      if (!dragging) return;
      rotY += (e.clientX - lastX) * 0.01;
      rotX = Math.max(-1.3, Math.min(1.3, rotX + (e.clientY - lastY) * 0.01));
      lastX = e.clientX;
      lastY = e.clientY;
    });
    view.addEventListener('wheel', e => {
      e.preventDefault();
      dist = Math.max(2.0, Math.min(7.0, dist + e.deltaY * 0.002));
    }, { passive: false });

    document.getElementById('toggleMode').onclick = e => {
      templateOnly = !templateOnly;
      e.target.textContent = templateOnly ? 'View: Template' : 'View: Textured';
      drawAtlas();
      uploadTexture();
    };
    document.getElementById('downloadTex').onclick = () => {
      const a = document.createElement('a');
      a.download = 'backpack_uv_1024x1024.png';
      a.href = texCanvas.toDataURL('image/png');
      a.click();
    };
    document.getElementById('snapBack').onclick = () => { rotY = 0; rotX = 0.15; };
    document.getElementById('snapFront').onclick = () => { rotY = Math.PI; rotX = 0.15; };
    document.getElementById('snapSide').onclick = () => { rotY = Math.PI / 2; rotX = 0.15; };
    document.getElementById('toggleSpin').onclick = e => {
      autoSpin = !autoSpin;
      e.target.textContent = autoSpin ? 'Spin: On' : 'Spin: Off';
    };

    function resize() {
      const w = view.clientWidth;
      const h = view.clientHeight;
      const dpr = Math.min(window.devicePixelRatio || 1, 2);
      glCanvas.width = w * dpr;
      glCanvas.height = h * dpr;
      glCanvas.style.width = w + 'px';
      glCanvas.style.height = h + 'px';
      gl.viewport(0, 0, glCanvas.width, glCanvas.height);
    }
    window.addEventListener('resize', resize);
    resize();

    gl.enable(gl.DEPTH_TEST);
    gl.clearColor(0.078, 0.071, 0.063, 1.0);

    function render() {
      if (autoSpin && !dragging) rotY += 0.008;
      gl.clear(gl.COLOR_BUFFER_BIT | gl.DEPTH_BUFFER_BIT);

      const aspect = glCanvas.width / glCanvas.height;
      const proj = mat4Perspective(42 * Math.PI / 180, aspect, 0.1, 50);
      const viewMat = mat4Mul(mat4Translate(0, -0.1, -dist), mat4Mul(mat4RotateX(rotX), mat4RotateY(rotY)));

      parts.forEach(p => {
        const mvp = mat4Mul(proj, mat4Mul(viewMat, p.localMat));
        gl.uniformMatrix4fv(uMVP, false, mvp);
        gl.uniformMatrix4fv(uModel, false, p.localMat);
        gl.uniform1f(uGlow, p.glow);

        gl.bindBuffer(gl.ARRAY_BUFFER, p.vbo);
        gl.vertexAttribPointer(aPos, 3, gl.FLOAT, false, 32, 0);
        gl.enableVertexAttribArray(aPos);
        gl.vertexAttribPointer(aNorm, 3, gl.FLOAT, false, 32, 12);
        gl.enableVertexAttribArray(aNorm);
        gl.vertexAttribPointer(aUV, 2, gl.FLOAT, false, 32, 24);
        gl.enableVertexAttribArray(aUV);

        gl.bindBuffer(gl.ELEMENT_ARRAY_BUFFER, p.ibo);
        gl.drawElements(gl.TRIANGLES, p.count, gl.UNSIGNED_SHORT, 0);
      });

      requestAnimationFrame(render);
    }
    render();
  </script>
</body>
</html>
