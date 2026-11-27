
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=10.0, user-scalable=yes" />
  <title>intal-art</title>
  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    html, body {
      width: 100%;
      height: 100%;
      background-color: #000000;
      color: #ffffff;
      overflow: hidden;
      font-family: "Courier New", Courier, monospace;
      -webkit-font-smoothing: antialiased;
      user-select: none;
    }

    #stage {
      position: fixed;
      inset: 0;
      width: 100vw;
      height: 100vh;
      background: #000000;
      display: flex;
      align-items: center;
      justify-content: center;
      overflow: hidden;
      cursor: grab;
      touch-action: none;
    }

    #stage:active {
      cursor: grabbing;
    }

    #artWrapper {
      transform-origin: center center;
      will-change: transform;
      display: flex;
      align-items: center;
      justify-content: center;
    }

    #artCanvas {
      display: block;
      background: #000000;
      max-width: 100vw;
      max-height: 100vh;
      width: auto;
      height: auto;
    }

    #floatingActions {
      position: fixed;
      bottom: 18px;
      right: 18px;
      z-index: 50;
      display: flex;
      align-items: center;
      gap: 10px;
    }

    #downloadBtn {
      height: 40px;
      padding: 0 16px;
      border-radius: 9999px;
      background: rgba(255, 255, 255, 0.94);
      border: 1px solid rgba(255, 255, 255, 0.35);
      color: #09090b;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      font-size: 12.5px;
      font-weight: 700;
      letter-spacing: 0.01em;
      display: inline-flex;
      align-items: center;
      gap: 8px;
      cursor: pointer;
      box-shadow: 0 10px 30px rgba(0, 0, 0, 0.75);
      backdrop-filter: blur(10px);
      transition: transform 0.18s ease, background 0.2s ease;
    }

    #downloadBtn:hover {
      background: #ffffff;
      transform: translateY(-1px) scale(1.02);
    }

    #downloadBtn:active {
      transform: scale(0.98);
    }

    #downloadBtn.saved {
      background: #10b981;
      border-color: #34d399;
      color: #ffffff;
    }

    #gearTrigger {
      width: 40px;
      height: 40px;
      border-radius: 9999px;
      background: rgba(20, 20, 23, 0.82);
      border: 1px solid rgba(255, 255, 255, 0.18);
      color: rgba(255, 255, 255, 0.82);
      display: flex;
      align-items: center;
      justify-content: center;
      cursor: pointer;
    }

    #gearTrigger:hover,
    #gearTrigger.active {
      background: rgba(36, 36, 42, 0.96);
      color: #ffffff;
    }

    #controlDrawer {
      position: fixed;
      bottom: 68px;
      right: 18px;
      z-index: 50;
      width: 310px;
      max-width: calc(100vw - 36px);
      background: rgba(12, 12, 14, 0.94);
      border: 1px solid rgba(255, 255, 255, 0.15);
      border-radius: 16px;
      padding: 16px;
      color: #f4f4f5;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      font-size: 12px;
      display: none;
      flex-direction: column;
      gap: 12px;
    }

    #controlDrawer.open {
      display: flex;
    }

    .drawer-header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      border-bottom: 1px solid rgba(255, 255, 255, 0.1);
      padding-bottom: 8px;
      font-weight: 600;
      color: #ffffff;
    }

    .zoom-badge {
      font-family: "Courier New", monospace;
      font-size: 11px;
      color: #a1a1aa;
      background: rgba(255, 255, 255, 0.07);
      padding: 2px 7px;
      border-radius: 6px;
    }

    .field {
      display: flex;
      flex-direction: column;
      gap: 5px;
    }

    .field-row {
      display: flex;
      justify-content: space-between;
      align-items: center;
      color: #d4d4d8;
      font-size: 11.5px;
    }

    .field-val {
      font-family: "Courier New", monospace;
      color: #ffffff;
      font-weight: 700;
    }

    input[type="text"] {
      width: 100%;
      background: rgba(0, 0, 0, 0.65);
      border: 1px solid rgba(255, 255, 255, 0.18);
      border-radius: 8px;
      padding: 7px 10px;
      color: #ffffff;
      font-family: "Courier New", monospace;
      font-weight: 700;
      font-size: 13px;
      letter-spacing: 0.12em;
      text-transform: uppercase;
      outline: none;
    }

    input[type="text"]:focus {
      border-color: rgba(255, 255, 255, 0.55);
    }

    input[type="range"] {
      width: 100%;
      accent-color: #ffffff;
      cursor: pointer;
    }

    .mode-pills {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 6px;
    }

    .mode-pill {
      background: rgba(255, 255, 255, 0.06);
      border: 1px solid rgba(255, 255, 255, 0.12);
      color: #a1a1aa;
      border-radius: 8px;
      padding: 6px 4px;
      font-size: 11px;
      font-weight: 600;
      text-align: center;
      cursor: pointer;
    }

    .mode-pill:hover {
      color: #ffffff;
      background: rgba(255, 255, 255, 0.12);
    }

    .mode-pill.active {
      background: #ffffff;
      color: #09090b;
      border-color: #ffffff;
    }

    .btn-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 7px;
      margin-top: 2px;
    }

    .zoom-row {
      display: grid;
      grid-template-columns: 1fr 1fr 1.2fr;
      gap: 6px;
    }

    button.ctrl-btn,
    label.ctrl-btn {
      background: rgba(255, 255, 255, 0.09);
      border: 1px solid rgba(255, 255, 255, 0.14);
      color: #ffffff;
      border-radius: 9px;
      padding: 7px 10px;
      font-size: 11.5px;
      font-weight: 600;
      text-align: center;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 5px;
    }

    button.ctrl-btn:hover,
    label.ctrl-btn:hover {
      background: rgba(255, 255, 255, 0.18);
    }

    button.ctrl-btn.primary {
      background: #ffffff;
      color: #000000;
      border-color: #ffffff;
      grid-column: span 2;
    }

    .hint-text {
      font-size: 10.5px;
      color: #71717a;
      text-align: center;
      line-height: 1.35;
    }

    #toast {
      position: fixed;
      top: 16px;
      left: 50%;
      transform: translateX(-50%);
      z-index: 60;
      background: rgba(24, 24, 27, 0.92);
      border: 1px solid rgba(255, 255, 255, 0.18);
      color: #ffffff;
      padding: 7px 14px;
      border-radius: 9999px;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      font-size: 12px;
      opacity: 0;
      pointer-events: none;
      transition: opacity 0.25s ease;
    }

    #toast.show {
      opacity: 1;
    }

    #saveModal {
      position: fixed;
      inset: 0;
      z-index: 80;
      background: rgba(0, 0, 0, 0.85);
      backdrop-filter: blur(10px);
      display: none;
      align-items: center;
      justify-content: center;
      padding: 20px;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
    }

    #saveModal.open {
      display: flex;
    }

    .save-modal-card {
      width: 100%;
      max-width: 440px;
      max-height: 90vh;
      overflow-y: auto;
      background: #111114;
      border: 1px solid rgba(255, 255, 255, 0.16);
      border-radius: 18px;
      padding: 18px;
      color: #ffffff;
      box-shadow: 0 24px 64px rgba(0, 0, 0, 0.92);
      display: flex;
      flex-direction: column;
      gap: 14px;
    }

    .save-modal-head {
      display: flex;
      align-items: center;
      justify-content: space-between;
      border-bottom: 1px solid rgba(255, 255, 255, 0.1);
      padding-bottom: 10px;
    }

    .save-modal-title {
      font-size: 14px;
      font-weight: 700;
    }

    .save-modal-close {
      background: rgba(255, 255, 255, 0.08);
      border: 1px solid rgba(255, 255, 255, 0.14);
      color: #ffffff;
      width: 30px;
      height: 30px;
      border-radius: 9999px;
      cursor: pointer;
      font-size: 15px;
      display: inline-flex;
      align-items: center;
      justify-content: center;
    }

    .save-preview-box {
      background: #000000;
      border: 1px solid rgba(255, 255, 255, 0.12);
      border-radius: 12px;
      padding: 8px;
      display: flex;
      align-items: center;
      justify-content: center;
      max-height: 46vh;
      overflow: hidden;
    }

    #exportPreviewImg {
      max-width: 100%;
      max-height: 43vh;
      width: auto;
      height: auto;
      object-fit: contain;
      border-radius: 6px;
      display: block;
    }

    .save-modal-tip {
      font-size: 12px;
      color: #d4d4d8;
      line-height: 1.45;
      background: rgba(255, 255, 255, 0.05);
      border-radius: 10px;
      padding: 10px 12px;
    }

    .save-modal-actions {
      display: flex;
      gap: 8px;
      flex-wrap: wrap;
    }

    .modal-action-btn {
      flex: 1;
      min-width: 130px;
      padding: 9px 12px;
      border-radius: 10px;
      border: 1px solid rgba(255, 255, 255, 0.16);
      background: rgba(255, 255, 255, 0.1);
      color: #ffffff;
      font-size: 12px;
      font-weight: 600;
      cursor: pointer;
      text-align: center;
      text-decoration: none;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 6px;
    }

    .modal-action-btn.primary-light {
      background: #ffffff;
      color: #09090b;
      border-color: #ffffff;
    }
  </style>
</head>
<body>
  <main id="stage" aria-label="INTAL Typographic Portrait">
    <div id="artWrapper">
      <canvas id="artCanvas"></canvas>
    </div>
  </main>

  <div id="floatingActions">
    <button id="downloadBtn" type="button" title="Download Full-Resolution Portrait (PNG)">
      <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round">
        <path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"></path>
        <polyline points="7 10 12 15 17 10"></polyline>
        <line x1="12" y1="15" x2="12" y2="3"></line>
      </svg>
      <span id="downloadBtnText">Download Picture</span>
    </button>

    <button id="gearTrigger" type="button" title="Portrait Controls">
      Settings
    </button>
  </div>

  <aside id="controlDrawer" aria-label="Typography Controls">
    <div class="drawer-header">
      <span>INTAL Portrait Studio</span>
      <span id="zoomBadge" class="zoom-badge">100%</span>
    </div>

    <div class="field">
      <div class="field-row">
        <label for="textInput">Repeating Text</label>
        <span class="field-val" id="charPreview">INTAL</span>
      </div>
      <input id="textInput" type="text" value="INTAL" maxlength="24" spellcheck="false" />
    </div>

    <div class="field">
      <div class="field-row">
        <label for="resolutionInput">Text Density (Columns)</label>
        <span class="field-val" id="resolutionVal">240</span>
      </div>
      <input id="resolutionInput" type="range" min="140" max="360" step="10" value="240" />
    </div>

    <div class="field">
      <div class="field-row">
        <label for="contrastInput">Contrast</label>
        <span class="field-val" id="contrastVal">1.35</span>
      </div>
      <input id="contrastInput" type="range" min="0.80" max="2.20" step="0.05" value="1.35" />
    </div>

    <div class="field">
      <div class="field-row">
        <label for="brightnessInput">Brightness</label>
        <span class="field-val" id="brightnessVal">1.05</span>
      </div>
      <input id="brightnessInput" type="range" min="0.60" max="1.60" step="0.05" value="1.05" />
    </div>

    <div class="field">
      <div class="field-row"><span>Color Mode</span></div>
      <div class="mode-pills" id="colorModeGroup">
        <button type="button" class="mode-pill active" data-mode="mono">Monochrome</button>
        <button type="button" class="mode-pill" data-mode="sepia">Warm Sepia</button>
        <button type="button" class="mode-pill" data-mode="true">True Color</button>
      </div>
    </div>

    <div class="zoom-row">
      <button id="zoomInBtn" class="ctrl-btn" type="button">Zoom +</button>
      <button id="zoomOutBtn" class="ctrl-btn" type="button">Zoom −</button>
      <button id="resetZoomBtn" class="ctrl-btn" type="button">Reset (100%)</button>
    </div>

    <div class="btn-grid">
      <label class="ctrl-btn" for="photoPicker">
        Upload Photo
        <input id="photoPicker" type="file" accept="image/*" hidden />
      </label>
      <button id="downloadPngBtn" class="ctrl-btn" type="button">Download Picture (PNG)</button>
      <button id="downloadHtmlBtn" class="ctrl-btn primary" type="button">Download Standalone HTML</button>
    </div>

    <p class="hint-text">Scroll / pinch to zoom deep into letters • Drag to pan</p>
  </aside>

  <div id="saveModal" role="dialog" aria-modal="true">
    <div class="save-modal-card">
      <div class="save-modal-head">
        <span id="saveModalTitle" class="save-modal-title">Save INTAL Portrait Picture</span>
        <button id="closeSaveModalBtn" class="save-modal-close" type="button">&times;</button>
      </div>
      <div class="save-preview-box">
        <img id="exportPreviewImg" alt="Generated portrait preview" />
      </div>
      <p class="save-modal-tip">
        Long-press or right-click the picture and choose Save Image As to save it.
      </p>
      <div class="save-modal-actions">
        <button id="copyImageBtn" class="modal-action-btn primary-light" type="button">Copy Picture to Clipboard</button>
        <a id="directDataUrlLink" class="modal-action-btn" download="INTAL-portrait.png">Open / Save PNG</a>
      </div>
    </div>
  </div>

  <div id="toast" role="status" aria-live="polite"></div>

  <script>
    (function () {
      const DEFAULT_IMAGE_PATH = "";

      const stage = document.getElementById("stage");
      const artWrapper = document.getElementById("artWrapper");
      const artCanvas = document.getElementById("artCanvas");
      const ctx = artCanvas.getContext("2d", { alpha: false });

      const gearTrigger = document.getElementById("gearTrigger");
      const downloadBtn = document.getElementById("downloadBtn");
      const downloadBtnText = document.getElementById("downloadBtnText");
      const controlDrawer = document.getElementById("controlDrawer");
      const zoomBadge = document.getElementById("zoomBadge");

      const textInput = document.getElementById("textInput");
      const charPreview = document.getElementById("charPreview");
      const resolutionInput = document.getElementById("resolutionInput");
      const resolutionVal = document.getElementById("resolutionVal");
      const contrastInput = document.getElementById("contrastInput");
      const contrastVal = document.getElementById("contrastVal");
      const brightnessInput = document.getElementById("brightnessInput");
      const brightnessVal = document.getElementById("brightnessVal");
      const colorModeBtns = document.querySelectorAll(".mode-pill");

      const zoomInBtn = document.getElementById("zoomInBtn");
      const zoomOutBtn = document.getElementById("zoomOutBtn");
      const resetZoomBtn = document.getElementById("resetZoomBtn");
      const photoPicker = document.getElementById("photoPicker");
      const downloadPngBtn = document.getElementById("downloadPngBtn");
      const downloadHtmlBtn = document.getElementById("downloadHtmlBtn");
      const saveModal = document.getElementById("saveModal");
      const closeSaveModalBtn = document.getElementById("closeSaveModalBtn");
      const exportPreviewImg = document.getElementById("exportPreviewImg");
      const copyImageBtn = document.getElementById("copyImageBtn");
      const directDataUrlLink = document.getElementById("directDataUrlLink");
      const toast = document.getElementById("toast");

      let embeddedDataURI = window.__EMBEDDED_PORTRAIT_DATA__ || "";
      let latestExportBlob = null;
      let latestExportDataUrl = "";
      let isExporting = false;

      const state = {
        word: "INTAL",
        resolution: 240,
        contrast: 1.35,
        brightness: 1.05,
        colorMode: "mono",
        scale: 1,
        panX: 0,
        panY: 0,
        sourceImg: null
      };

      const sampleCanvas = document.createElement("canvas");
      const sampleCtx = sampleCanvas.getContext("2d", { willReadFrequently: true });

      let toastTimer = null;

      function showToast(msg) {
        toast.textContent = msg;
        toast.classList.add("show");
        clearTimeout(toastTimer);
        toastTimer = setTimeout(() => toast.classList.remove("show"), 2600);
      }

      function buildFallbackPortrait() {
        const fb = document.createElement("canvas");
        fb.width = 900;
        fb.height = 1200;
        const fctx = fb.getContext("2d");

        const bgGrad = fctx.createLinearGradient(0, 0, 0, 1200);
        bgGrad.addColorStop(0, "#1c1c20");
        bgGrad.addColorStop(0.5, "#3a3a40");
        bgGrad.addColorStop(1, "#121215");
        fctx.fillStyle = bgGrad;
        fctx.fillRect(0, 0, 900, 1200);

        fctx.fillStyle = "#8a8a92";
        fctx.beginPath();
        fctx.ellipse(450, 520, 140, 185, 0, 0, Math.PI * 2);
        fctx.fill();

        fctx.fillStyle = "#c8c8d0";
        fctx.beginPath();
        fctx.ellipse(450, 500, 105, 138, 0, 0, Math.PI * 2);
        fctx.fill();

        return fb;
      }

      function captureEmbeddedDataURI(img) {
        try {
          const w = img.naturalWidth || img.width;
          const h = img.naturalHeight || img.height;
          if (!w || !h) return;

          const maxDim = 1200;
          const scale = Math.min(1, maxDim / Math.max(w, h));
          const temp = document.createElement("canvas");
          temp.width = Math.max(1, Math.round(w * scale));
          temp.height = Math.max(1, Math.round(h * scale));

          const tctx = temp.getContext("2d");
          tctx.drawImage(img, 0, 0, temp.width, temp.height);
          embeddedDataURI = temp.toDataURL("image/jpeg", 0.88);
        } catch (_err) {
          // Keep existing embedded image data.
        }
      }

      function renderTypographicToCanvas(targetCanvas, targetOutW = 2400) {
        const img = state.sourceImg || buildFallbackPortrait();
        const tctx = targetCanvas.getContext("2d", { alpha: false });

        const cleanWord = (state.word || "INTAL").replace(/\s+/g, "").toUpperCase() || "INTAL";
        const wordLen = cleanWord.length;

        const srcW = img.naturalWidth || img.width || 900;
        const srcH = img.naturalHeight || img.height || 1200;

        const width = state.resolution;
        const charAspect = 0.62;
        const scaleFactor = width / srcW;
        const height = Math.max(40, Math.floor(srcH * scaleFactor * charAspect));

        sampleCanvas.width = width;
        sampleCanvas.height = height;
        sampleCtx.drawImage(img, 0, 0, width, height);
        const imgData = sampleCtx.getImageData(0, 0, width, height).data;

        const cellW = targetOutW / width;
        const fontSize = cellW / charAspect;
        const cellH = fontSize;

        const outW = Math.max(1, Math.round(width * cellW));
        const outH = Math.max(1, Math.round(height * cellH));

        targetCanvas.width = outW;
        targetCanvas.height = outH;

        tctx.fillStyle = "#000000";
        tctx.fillRect(0, 0, outW, outH);

        tctx.font = `700 ${fontSize.toFixed(2)}px "Courier New", Courier, monospace`;
        tctx.textBaseline = "top";
        tctx.textAlign = "left";

        const contrast = state.contrast;
        const brightness = state.brightness;

        for (let y = 0; y < height; y++) {
          const py = y * cellH;
          let charIdx = (y * 2) % wordLen;

          for (let x = 0; x < width; x++) {
            const idx = (y * width + x) * 4;
            const r = imgData[idx];
            const g = imgData[idx + 1];
            const b = imgData[idx + 2];

            let lum = 0.299 * r + 0.587 * g + 0.114 * b;
            lum = ((lum - 128) * contrast + 128) * brightness;

            if (lum < 18) {
              charIdx++;
              continue;
            }

            if (state.colorMode === "mono") {
              const shade = Math.max(0, Math.min(255, lum | 0));
              tctx.fillStyle = `rgb(${shade},${shade},${shade})`;
            } else if (state.colorMode === "sepia") {
              const sr = Math.max(0, Math.min(255, (lum * 1.12 + 12) | 0));
              const sg = Math.max(0, Math.min(255, (lum * 0.94 + 4) | 0));
              const sb = Math.max(0, Math.min(255, (lum * 0.72) | 0));
              tctx.fillStyle = `rgb(${sr},${sg},${sb})`;
            } else {
              const cr = Math.max(0, Math.min(255, (((r - 128) * contrast + 128) * brightness) | 0));
              const cg = Math.max(0, Math.min(255, (((g - 128) * contrast + 128) * brightness) | 0));
              const cb = Math.max(0, Math.min(255, (((b - 128) * contrast + 128) * brightness) | 0));
              tctx.fillStyle = `rgb(${cr},${cg},${cb})`;
            }

            tctx.fillText(cleanWord[charIdx % wordLen], x * cellW, py);
            charIdx++;
          }
        }
      }

      function toTextArt() {
        if (!state.sourceImg) return;
        renderTypographicToCanvas(artCanvas, 2400);
      }

      function loadSource(src) {
        const img = new Image();
        img.crossOrigin = "anonymous";

        img.onload = () => {
          state.sourceImg = img;
          captureEmbeddedDataURI(img);
          toTextArt();
        };

        img.onerror = () => {
          if (img.crossOrigin) {
            const retryImg = new Image();

            retryImg.onload = () => {
              state.sourceImg = retryImg;
              toTextArt();
            };

            retryImg.onerror = () => {
              state.sourceImg = buildFallbackPortrait();
              toTextArt();
            };

            retryImg.src = src;
          } else {
            state.sourceImg = buildFallbackPortrait();
            toTextArt();
          }
        };

        img.src = src;
      }
      
      function applyTransform() {
        artWrapper.style.transform =
          `translate3d(${state.panX}px, ${state.panY}px, 0) scale(${state.scale})`;
        zoomBadge.textContent = `${Math.round(state.scale * 100)}%`;
      }

      function zoomAt(factor, clientX, clientY) {
        const rect = stage.getBoundingClientRect();
        const cx = clientX - rect.width / 2;
        const cy = clientY - rect.height / 2;

        const prevScale = state.scale;
        const nextScale = Math.max(0.6, Math.min(12, prevScale * factor));
        const ratio = nextScale / prevScale;

        state.panX = cx - (cx - state.panX) * ratio;
        state.panY = cy - (cy - state.panY) * ratio;
        state.scale = nextScale;
        applyTransform();
      }

      function resetView() {
        state.scale = 1;
        state.panX = 0;
        state.panY = 0;
        applyTransform();
      }

      stage.addEventListener("wheel", (e) => {
        e.preventDefault();
        const factor = e.deltaY < 0 ? 1.15 : 1 / 1.15;
        zoomAt(factor, e.clientX, e.clientY);
      }, { passive: false });

      stage.addEventListener("dblclick", (e) => {
        if (state.scale > 1.2) {
          resetView();
        } else {
          zoomAt(3.8, e.clientX, e.clientY);
        }
      });

      let isDragging = false;
      let startX = 0;
      let startY = 0;

      stage.addEventListener("mousedown", (e) => {
        if (e.button !== 0) return;
        isDragging = true;
        startX = e.clientX - state.panX;
        startY = e.clientY - state.panY;
      });

      window.addEventListener("mousemove", (e) => {
        if (!isDragging) return;
        state.panX = e.clientX - startX;
        state.panY = e.clientY - startY;
        applyTransform();
      });

      window.addEventListener("mouseup", () => {
        isDragging = false;
      });

      let lastTouchDist = 0;

      stage.addEventListener("touchstart", (e) => {
        if (e.touches.length === 1) {
          isDragging = true;
          startX = e.touches[0].clientX - state.panX;
          startY = e.touches[0].clientY - state.panY;
        } else if (e.touches.length === 2) {
          isDragging = false;
          const dx = e.touches[0].clientX - e.touches[1].clientX;
          const dy = e.touches[0].clientY - e.touches[1].clientY;
          lastTouchDist = Math.hypot(dx, dy);
        }
      }, { passive: false });

      stage.addEventListener("touchmove", (e) => {
        e.preventDefault();

        if (e.touches.length === 1 && isDragging) {
          state.panX = e.touches[0].clientX - startX;
          state.panY = e.touches[0].clientY - startY;
          applyTransform();
        } else if (e.touches.length === 2 && lastTouchDist > 0) {
          const dx = e.touches[0].clientX - e.touches[1].clientX;
          const dy = e.touches[0].clientY - e.touches[1].clientY;
          const dist = Math.hypot(dx, dy);
          const midX = (e.touches[0].clientX + e.touches[1].clientX) / 2;
          const midY = (e.touches[0].clientY + e.touches[1].clientY) / 2;

          zoomAt(dist / lastTouchDist, midX, midY);
          lastTouchDist = dist;
        }
      }, { passive: false });

      stage.addEventListener("touchend", () => {
        isDragging = false;
        lastTouchDist = 0;
      });

      function toggleDrawer() {
        const open = controlDrawer.classList.toggle("open");
        gearTrigger.classList.toggle("active", open);
      }

      function closeSaveModal() {
        saveModal.classList.remove("open");
      }

      closeSaveModalBtn.addEventListener("click", closeSaveModal);

      saveModal.addEventListener("click", (e) => {
        if (e.target === saveModal) closeSaveModal();
      });

      gearTrigger.addEventListener("click", toggleDrawer);

      window.addEventListener("keydown", (e) => {
        if (e.key === "Escape" && saveModal.classList.contains("open")) {
          closeSaveModal();
          return;
        }

        if (document.activeElement === textInput) return;
        if (e.key === "h" || e.key === "H") toggleDrawer();
        if (e.key === "0") resetView();
      });

      textInput.addEventListener("input", () => {
        state.word = textInput.value || "INTAL";
        charPreview.textContent =
          (state.word.replace(/\s+/g, "").toUpperCase() || "INTAL").slice(0, 12);
        toTextArt();
      });

      resolutionInput.addEventListener("input", () => {
        state.resolution = parseInt(resolutionInput.value, 10);
        resolutionVal.textContent = state.resolution;
        toTextArt();
      });

      contrastInput.addEventListener("input", () => {
        state.contrast = parseFloat(contrastInput.value);
        contrastVal.textContent = state.contrast.toFixed(2);
        toTextArt();
      });

      brightnessInput.addEventListener("input", () => {
        state.brightness = parseFloat(brightnessInput.value);
        brightnessVal.textContent = state.brightness.toFixed(2);
        toTextArt();
      });

      colorModeBtns.forEach((btn) => {
        btn.addEventListener("click", () => {
          colorModeBtns.forEach((b) => b.classList.remove("active"));
          btn.classList.add("active");
          state.colorMode = btn.dataset.mode;
          toTextArt();
        });
      });

      zoomInBtn.addEventListener("click", () => {
        zoomAt(1.5, window.innerWidth / 2, window.innerHeight / 2);
      });

      zoomOutBtn.addEventListener("click", () => {
        zoomAt(1 / 1.5, window.innerWidth / 2, window.innerHeight / 2);
      });

      resetZoomBtn.addEventListener("click", resetView);

      photoPicker.addEventListener("change", (e) => {
        const file = e.target.files && e.target.files[0];
        if (!file) return;

        const reader = new FileReader();

        reader.onload = (ev) => {
          embeddedDataURI = ev.target.result;
          loadSource(ev.target.result);
          resetView();
          showToast("Photo updated!");
        };

        reader.readAsDataURL(file);
      });

      function setDownloadButtonState(label, mode = "idle") {
        downloadBtnText.textContent = label;
        downloadBtn.classList.remove("saved");

        if (mode === "success") {
          downloadBtn.classList.add("saved");
        }
      }

      function openFallbackSaveModal(dataUrl, blob, fileName) {
        latestExportDataUrl = dataUrl;
        latestExportBlob = blob;
        exportPreviewImg.src = dataUrl;
        directDataUrlLink.href = dataUrl;
        directDataUrlLink.download = fileName;
        saveModal.classList.add("open");
        setDownloadButtonState("Preview Ready");
        showToast("Save preview opened. Long-press the picture to save.");
      }

      copyImageBtn.addEventListener("click", async () => {
        try {
          if (navigator.clipboard && window.ClipboardItem) {
            let blobToCopy = latestExportBlob;

            if (!blobToCopy && latestExportDataUrl) {
              const res = await fetch(latestExportDataUrl);
              blobToCopy = await res.blob();
            }

            if (blobToCopy) {
              await navigator.clipboard.write([
                new ClipboardItem({
                  [blobToCopy.type || "image/png"]: blobToCopy
                })
              ]);

              showToast("Picture copied to clipboard!");
              return;
            }
          }

          showToast("Long-press the preview picture to save.");
        } catch (_err) {
          showToast("Clipboard blocked. Long-press the picture to save.");
        }
      });

      async function exportPortraitImage() {
        if (isExporting) return;

        if (!state.sourceImg) {
          state.sourceImg = buildFallbackPortrait();
          toTextArt();
        }

        isExporting = true;
        setDownloadButtonState("Generating...");

        const rawWord = (state.word || "INTAL")
          .replace(/[^a-zA-Z0-9]/g, "")
          .toUpperCase() || "INTAL";

        const fileName = `${rawWord}-portrait.png`;

        const triggerAnchorDownload = (href, shouldRevoke) => {
          const link = document.createElement("a");
          link.style.display = "none";
          link.href = href;
          link.download = fileName;
          document.body.appendChild(link);
          link.click();
          document.body.removeChild(link);

          if (shouldRevoke) {
            setTimeout(() => URL.revokeObjectURL(href), 2500);
          }
        };

        const finishSuccess = () => {
          setDownloadButtonState("Downloaded!", "success");
          showToast(`Downloaded ${fileName}`);

          setTimeout(() => {
            if (!isExporting) {
              setDownloadButtonState("Download Picture");
            }
          }, 2400);
        };

        try {
          const exportCanvas = document.createElement("canvas");
          renderTypographicToCanvas(exportCanvas, 2400);

          let dataUrl = "";

          try {
            dataUrl = exportCanvas.toDataURL("image/png");
          } catch (_dataUrlErr) {
            dataUrl = "";
          }

          const blob = await new Promise((resolve) => {
            if (!exportCanvas.toBlob) return resolve(null);

            try {
              exportCanvas.toBlob((b) => resolve(b), "image/png");
            } catch (_blobErr) {
              resolve(null);
            }
          });

          latestExportBlob = blob;
          latestExportDataUrl = dataUrl;

          if (blob) {
            const blobUrl = URL.createObjectURL(blob);
            triggerAnchorDownload(blobUrl, true);
            finishSuccess();
          } else if (dataUrl) {
            triggerAnchorDownload(dataUrl, false);
            finishSuccess();
          } else {
            openFallbackSaveModal(
              artCanvas.toDataURL("image/png"),
              null,
              fileName
            );
          }
        } catch (_err) {
          try {
            const fallbackUrl = artCanvas.toDataURL("image/png");
            openFallbackSaveModal(fallbackUrl, null, fileName);
          } catch (_modalErr) {
            setDownloadButtonState("Download Picture");
            showToast("Unable to generate image file in this browser.");
          }
        } finally {
          isExporting = false;
        }
      }

      downloadBtn.addEventListener("click", exportPortraitImage);
      downloadPngBtn.addEventListener("click", exportPortraitImage);

      downloadHtmlBtn.addEventListener("click", () => {
        try {
          const slug = (state.word || "INTAL")
            .replace(/[^a-zA-Z0-9]/g, "")
            .toLowerCase() || "intal";

          const rawHtml = "<!DOCTYPE html>\n" +
            document.documentElement.outerHTML;

          const injectedScript =
            `<script>window.__EMBEDDED_PORTRAIT_DATA__=${JSON.stringify(embeddedDataURI)};<\/script>`;

          const standaloneHtml =
            rawHtml.replace("</head>", `${injectedScript}\n</head>`);

          const blob = new Blob([standaloneHtml], {
            type: "text/html;charset=utf-8"
          });

          const url = URL.createObjectURL(blob);
          const link = document.createElement("a");

          link.href = url;
          link.download = `${slug}-art.html`;

          document.body.appendChild(link);
          link.click();
          document.body.removeChild(link);

          setTimeout(() => URL.revokeObjectURL(url), 1500);
          showToast(`Downloaded ${slug}-art.html`);
        } catch (_err) {
          showToast("Unable to export standalone HTML.");
        }
      });

      window.addEventListener("load", () => {
        if (embeddedDataURI) {
          loadSource(embeddedDataURI);
        } else if (DEFAULT_IMAGE_PATH) {
          loadSource(DEFAULT_IMAGE_PATH);
        } else {
          state.sourceImg = buildFallbackPortrait();
          toTextArt();
        }

        applyTransform();
      });
    })();
  </script>
</body>
</html>
