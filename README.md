<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <meta http-equiv="Cache-Control" content="no-store, no-cache, must-revalidate" />
  <title>مختبر الفيديو - Mofoo</title>
  <style>
    :root {
      --bg: #0d1017;
      --card: #161b26;
      --line: #283144;
      --text: #f3f6fb;
      --muted: #9aa6bd;
      --accent: #3b82f6;
      --ok: #22c55e;
      --err: #ef4444;
    }
    * { box-sizing: border-box; }
    body {
      margin: 0;
      font-family: system-ui, -apple-system, "Segoe UI", Tahoma, sans-serif;
      background: var(--bg);
      color: var(--text);
      padding: 16px;
    }
    .wrap { max-width: 820px; margin: 0 auto; }
    .card {
      background: var(--card);
      border: 1px solid var(--line);
      border-radius: 14px;
      padding: 16px;
      margin-bottom: 14px;
    }
    h1, h2 { margin: 0 0 10px; font-size: 20px; }
    p { margin: 0 0 10px; color: var(--muted); font-size: 14px; line-height: 1.6; }
    label { display: block; font-size: 13px; color: var(--muted); margin-bottom: 5px; }
    input, select, button {
      border-radius: 10px;
      border: 1px solid var(--line);
      font-size: 14px;
      padding: 10px 12px;
    }
    input, select {
      width: 100%;
      background: var(--bg);
      color: var(--text);
      margin-bottom: 10px;
    }
    button {
      background: var(--accent);
      color: #fff;
      border: 0;
      font-weight: 600;
      cursor: pointer;
    }
    button.sec { background: #273043; }
    button.ok { background: #15803d; }
    .row { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; }
    .bar { display: flex; justify-content: space-between; align-items: center; gap: 8px; flex-wrap: wrap; }
    .stage {
      position: relative;
      background: #000;
      border-radius: 12px;
      overflow: hidden;
      border: 1px solid var(--line);
      aspect-ratio: 16 / 9;
      display: flex;
      align-items: center;
      justify-content: center;
    }
    video, canvas {
      width: 100%;
      height: 100%;
      object-fit: contain;
    }
    .msg { font-size: 13px; min-height: 20px; margin-top: 6px; }
    .ok-txt { color: var(--ok); }
    .err-txt { color: var(--err); }
    .hidden { display: none; }
    .grid-codes { display: grid; grid-template-columns: 1fr 1fr auto; gap: 8px; align-items: center; margin-bottom: 8px; }
    .grid-codes input { margin-bottom: 0; }
    a.dl-btn {
      display: inline-block;
      background: #1d4ed8;
      color: #fff;
      text-decoration: none;
      padding: 10px 14px;
      border-radius: 10px;
      font-weight: 600;
      font-size: 14px;
    }
    @media (max-width: 620px) { .row { grid-template-columns: 1fr; } }
  </style>
</head>
<body>
  <div class="wrap">
    <!-- بوابة الدخول -->
    <section id="loginView" class="card">
      <h1>دخول مختبر الفيديو</h1>
      <p>يتم قفل الجلسة تلقائياً عند الخروج من الموقع أو تبديل الصفحة. أدخل الاسم ثم الرمز.</p>
      <label for="uName">الاسم</label>
      <input id="uName" type="text" placeholder="AN / SD / HK / King" autocomplete="off" />
      <label for="uCode">الرمز</label>
      <input id="uCode" type="password" inputmode="numeric" placeholder="الرمز" autocomplete="off" />
      <button id="loginBtn" type="button">دخول</button>
      <div id="loginMsg" class="msg"></div>
    </section>

    <!-- التطبيق -->
    <section id="appView" class="hidden">
      <div class="card bar">
        <div>المستخدم: <strong id="who"></strong></div>
        <div style="display:flex; gap:8px;">
          <button id="toggleKingBtn" class="sec hidden" type="button">تحكم King</button>
          <button id="logoutBtn" class="sec" type="button">خروج</button>
        </div>
      </div>

      <!-- لوحة King -->
      <div id="kingBox" class="card hidden">
        <h2>إدارة رموز الدخول</h2>
        <div id="codesRows"></div>
        <div id="kingMsg" class="msg"></div>
      </div>

      <!-- محرر الفيديو -->
      <div class="card">
        <h2>تعديل وحفظ المقطع</h2>
        <p>اختيار «بدون تعديل (أصلي)» يحفظ الملف الأصلي مباشرة بدون تشويش أو تقطيع. الفلاتر تستخدم تصدير متوازن لتقليل إسقاط الإطارات.</p>

        <label for="fileInput">اختر مقطع فيديو</label>
        <input id="fileInput" type="file" accept="video/*" />

        <div class="row">
          <div>
            <label for="ccSelect">نمط CC / الفلتر</label>
            <select id="ccSelect">
              <option value="none">بدون تعديل (أصلي - بدون تشويش)</option>
              <option value="cc_clean">CC ناعم (وضوح + تباين)</option>
              <option value="dexter_1">Dexter 1 (سينمائي دافئ)</option>
              <option value="cc_vivid">CC حيوي (تشبع + حدة)</option>
              <option value="noir">أبيض وأسود سينمائي</option>
            </select>
          </div>
          <div>
            <label for="resSelect">دقة التصدير (عند وجود فلتر)</label>
            <select id="resSelect">
              <option value="720" selected>720p (الأكثر ثباتاً)</option>
              <option value="1080">1080p (متوازن)</option>
              <option value="source">نفس دقة المقطع</option>
            </select>
          </div>
        </div>

        <div class="stage">
          <video id="srcVideo" playsinline controls preload="metadata" class="hidden"></video>
          <canvas id="outCanvas"></canvas>
        </div>

        <div class="bar" style="margin-top:12px;">
          <div style="display:flex; gap:8px; flex-wrap:wrap;">
            <button id="previewBtn" type="button">معاينة مباشرة</button>
            <button id="exportBtn" class="ok" type="button">حفظ / تصدير المقطع</button>
            <button id="stopBtn" class="sec" type="button">إيقاف</button>
          </div>
          <div id="statusTxt" class="msg">جاهز</div>
        </div>

        <div id="dlBox" class="hidden" style="margin-top:12px;">
          <a id="dlLink" class="dl-btn" download="edited-video.mp4">تحميل المقطع</a>
        </div>
      </div>
    </section>
  </div>

  <script>
    const KEY = "mofoo_auth_v2";
    const DEFAULTS = { AN: "5765", SD: "7895", HK: "6890", King: "13178" };

    const getAuth = () => {
      try { return JSON.parse(localStorage.getItem(KEY)) || { ...DEFAULTS }; }
      catch { return { ...DEFAULTS }; }
    };
    const setAuth = (obj) => localStorage.setItem(KEY, JSON.stringify(obj));

    const loginView = document.getElementById("loginView");
    const appView = document.getElementById("appView");
    const uNameInp = document.getElementById("uName");
    const uCodeInp = document.getElementById("uCode");
    const loginMsg = document.getElementById("loginMsg");
    const who = document.getElementById("who");
    const toggleKingBtn = document.getElementById("toggleKingBtn");
    const kingBox = document.getElementById("kingBox");
    const codesRows = document.getElementById("codesRows");
    const kingMsg = document.getElementById("kingMsg");

    let currentUser = null;
    let leftSite = false;
    let selectedFile = null;
    let sourceObjectUrl = null;
    let downloadObjectUrl = null;

    function revokeUrls() {
      if (sourceObjectUrl) {
        URL.revokeObjectURL(sourceObjectUrl);
        sourceObjectUrl = null;
      }
      if (downloadObjectUrl) {
        URL.revokeObjectURL(downloadObjectUrl);
        downloadObjectUrl = null;
      }
    }

    function lockSession(reasonText = "تم قفل الجلسة لأنك خرجت من الموقع. أدخل الاسم والرمز مجدداً.") {
      stopLoop(true);
      selectedFile = null;
      fileInput.value = "";
      dlBox.classList.add("hidden");
      revokeUrls();
      currentUser = null;
      who.textContent = "";
      uNameInp.value = "";
      uCodeInp.value = "";
      kingBox.classList.add("hidden");
      toggleKingBtn.classList.add("hidden");
      appView.classList.add("hidden");
      loginView.classList.remove("hidden");
      loginMsg.textContent = reasonText;
      loginMsg.className = "msg err-txt";
    }

    function renderKing() {
      const auth = getAuth();
      codesRows.innerHTML = "";
      Object.keys(auth).forEach((name) => {
        const wrap = document.createElement("div");
        wrap.className = "grid-codes";
        const n = document.createElement("input");
        n.value = name;
        n.disabled = true;
        const c = document.createElement("input");
        c.value = auth[name];
        c.inputMode = "numeric";
        const btn = document.createElement("button");
        btn.type = "button";
        btn.textContent = "حفظ";
        btn.onclick = () => {
          const next = getAuth();
          if (!c.value.trim()) return;
          next[name] = c.value.trim();
          setAuth(next);
          kingMsg.textContent = `تم تحديث رمز ${name}`;
          kingMsg.className = "msg ok-txt";
        };
        wrap.append(n, c, btn);
        codesRows.appendChild(wrap);
      });
    }

    document.getElementById("loginBtn").onclick = () => {
      const nameInp = uNameInp.value.trim();
      const codeInp = uCodeInp.value.trim();
      const auth = getAuth();
      const key = Object.keys(auth).find((k) => k.toLowerCase() === nameInp.toLowerCase());
      if (!key || auth[key] !== codeInp) {
        loginMsg.textContent = "الاسم أو الرمز غير صحيح";
        loginMsg.className = "msg err-txt";
        return;
      }
      currentUser = key;
      leftSite = false;
      who.textContent = key;
      loginMsg.textContent = "";
      loginView.classList.add("hidden");
      appView.classList.remove("hidden");
      const isKing = key.toLowerCase() === "king";
      toggleKingBtn.classList.toggle("hidden", !isKing);
      if (!isKing) kingBox.classList.add("hidden");
    };

    toggleKingBtn.onclick = () => {
      kingBox.classList.toggle("hidden");
      if (!kingBox.classList.contains("hidden")) renderKing();
    };

    document.getElementById("logoutBtn").onclick = () => {
      lockSession("تم تسجيل الخروج. أدخل الاسم والرمز للدخول.");
    };

    document.addEventListener("visibilitychange", () => {
      if (document.hidden && currentUser) {
        leftSite = true;
        lockSession();
      } else if (!document.hidden && leftSite) {
        window.location.reload();
      }
    });

    window.addEventListener("pagehide", () => {
      if (currentUser) {
        leftSite = true;
        lockSession();
      }
    });

    window.addEventListener("pageshow", (e) => {
      if (e.persisted || leftSite) {
        lockSession();
      }
    });

    const fileInput = document.getElementById("fileInput");
    const srcVideo = document.getElementById("srcVideo");
    const outCanvas = document.getElementById("outCanvas");
    const ctx = outCanvas.getContext("2d", { alpha: false });
    const ccSelect = document.getElementById("ccSelect");
    const resSelect = document.getElementById("resSelect");
    const statusTxt = document.getElementById("statusTxt");
    const dlBox = document.getElementById("dlBox");
    const dlLink = document.getElementById("dlLink");

    let rafId = null;
    let vfcId = null;
    let recorder = null;
    let chunks = [];
    let isExporting = false;

    function getFilterCss() {
      switch (ccSelect.value) {
        case "cc_clean": return "contrast(1.12) saturate(1.18) brightness(1.03)";
        case "dexter_1": return "contrast(1.18) saturate(1.25) sepia(0.18)";
        case "cc_vivid": return "contrast(1.22) saturate(1.42)";
        case "noir": return "grayscale(1) contrast(1.25)";
        default: return "none";
      }
    }

    function fitCanvas() {
      if (!srcVideo.videoWidth || !srcVideo.videoHeight) return;
      const ratio = srcVideo.videoWidth / srcVideo.videoHeight;
      let targetW = srcVideo.videoWidth;
      let targetH = srcVideo.videoHeight;
      const mode = resSelect.value;
      if (mode === "720" && srcVideo.videoHeight > 720) {
        targetH = 720;
        targetW = Math.round(targetH * ratio);
      } else if (mode === "1080" && srcVideo.videoHeight > 1080) {
        targetH = 1080;
        targetW = Math.round(targetH * ratio);
      }
      outCanvas.width = targetW % 2 === 0 ? targetW : targetW - 1;
      outCanvas.height = targetH % 2 === 0 ? targetH : targetH - 1;
    }

    function paintOnce() {
      if (!srcVideo.videoWidth || !srcVideo.videoHeight) return;
      ctx.save();
      ctx.filter = getFilterCss();
      ctx.drawImage(srcVideo, 0, 0, outCanvas.width, outCanvas.height);
      ctx.restore();
    }

    function scheduleFrameDraw() {
      if (srcVideo.paused || srcVideo.ended) return;
      if (typeof srcVideo.requestVideoFrameCallback === "function") {
        vfcId = srcVideo.requestVideoFrameCallback(() => {
          paintOnce();
          scheduleFrameDraw();
        });
      } else {
        const tick = () => {
          if (srcVideo.paused || srcVideo.ended) return;
          paintOnce();
          rafId = requestAnimationFrame(tick);
        };
        rafId = requestAnimationFrame(tick);
      }
    }

    function stopLoop(discardChunks = false) {
      if (rafId) cancelAnimationFrame(rafId);
      rafId = null;
      if (vfcId && typeof srcVideo.cancelVideoFrameCallback === "function") {
        srcVideo.cancelVideoFrameCallback(vfcId);
      }
      vfcId = null;
      srcVideo.pause();
      if (recorder && recorder.state !== "inactive") {
        if (discardChunks) {
          recorder.ondataavailable = null;
          recorder.onstop = null;
        }
        try { recorder.stop(); } catch {}
      }
      recorder = null;
      isExporting = false;
    }

    function pickMimeType() {
      const candidates = [
        "video/mp4;codecs=avc1.42E01E,mp4a.40.2",
        "video/mp4",
        "video/webm;codecs=vp9,opus",
        "video/webm;codecs=vp8,opus",
        "video/webm"
      ];
      if (typeof MediaRecorder === "undefined" || typeof MediaRecorder.isTypeSupported !== "function") {
        return "";
      }
      return candidates.find((t) => MediaRecorder.isTypeSupported(t)) || "";
    }

    fileInput.onchange = () => {
      const f = fileInput.files?.[0];
      if (!f) return;
      stopLoop(true);
      selectedFile = f;
      dlBox.classList.add("hidden");
      revokeUrls();
      sourceObjectUrl = URL.createObjectURL(f);
      srcVideo.src = sourceObjectUrl;
      srcVideo.onloadedmetadata = () => {
        fitCanvas();
        paintOnce();
        statusTxt.textContent = `تم التحميل — المدة: ${srcVideo.duration.toFixed(1)} ثانية`;
        statusTxt.className = "msg";
      };
    };

    ccSelect.onchange = () => {
      if (srcVideo.videoWidth) paintOnce();
    };

    document.getElementById("previewBtn").onclick = async () => {
      if (!selectedFile || !sourceObjectUrl) return;
      stopLoop(true);
      fitCanvas();
      srcVideo.muted = false;
      await srcVideo.play();
      paintOnce();
      scheduleFrameDraw();
      statusTxt.textContent = "معاينة مباشرة...";
      statusTxt.className = "msg";
    };

    document.getElementById("exportBtn").onclick = async () => {
      if (!selectedFile || !sourceObjectUrl) {
        statusTxt.textContent = "اختر مقطع فيديو أولاً.";
        statusTxt.className = "msg err-txt";
        return;
      }

      // حفظ مباشر بدون تشويش إذا لم يتم اختيار أي فلتر
      if (ccSelect.value === "none") {
        if (downloadObjectUrl) URL.revokeObjectURL(downloadObjectUrl);
        downloadObjectUrl = URL.createObjectURL(selectedFile);
        const ext = (selectedFile.name.split(".").pop() || "mp4").toLowerCase();
        dlLink.href = downloadObjectUrl;
        dlLink.download = `original-${Date.now()}.${ext}`;
        dlBox.classList.remove("hidden");
        statusTxt.textContent = "تم تجهيز المقطع الأصلي مباشرة بدون إعادة ترميز أو تشويش.";
        statusTxt.className = "msg ok-txt";
        return;
      }

      if (typeof outCanvas.captureStream !== "function" || typeof MediaRecorder === "undefined") {
        statusTxt.textContent = "هذا المتصفح لا يدعم تصدير الفلاتر مباشرة. جرّب «بدون تعديل» أو متصفح يدعم MediaRecorder.";
        statusTxt.className = "msg err-txt";
        return;
      }

      stopLoop(true);
      fitCanvas();
      chunks = [];
      isExporting = true;
      dlBox.classList.add("hidden");

      const stream = outCanvas.captureStream(30);
      const mime = pickMimeType();
      const bitrate = outCanvas.height >= 1080 ? 6_000_000 : 3_500_000;

      try {
        recorder = mime
          ? new MediaRecorder(stream, { mimeType: mime, videoBitsPerSecond: bitrate })
          : new MediaRecorder(stream);
      } catch {
        recorder = new MediaRecorder(stream);
      }

      recorder.ondataavailable = (e) => {
        if (e.data && e.data.size > 0) chunks.push(e.data);
      };

      recorder.onstop = () => {
        stream.getTracks().forEach((t) => t.stop());
        if (!chunks.length) {
          statusTxt.textContent = "تعذر إنشاء ملف التصدير بدون تقطيع في هذا المتصفح.";
          statusTxt.className = "msg err-txt";
          isExporting = false;
          return;
        }
        const finalType = recorder?.mimeType || mime || "video/webm";
        const blob = new Blob(chunks, { type: finalType });
        if (downloadObjectUrl) URL.revokeObjectURL(downloadObjectUrl);
        downloadObjectUrl = URL.createObjectURL(blob);
        dlLink.href = downloadObjectUrl;
        dlLink.download = finalType.includes("mp4") ? "edited-video.mp4" : "edited-video.webm";
        dlBox.classList.remove("hidden");
        statusTxt.textContent = "اكتمل تصدير المقطع المفلتر.";
        statusTxt.className = "msg ok-txt";
        isExporting = false;
      };

      srcVideo.currentTime = 0;
      srcVideo.muted = true;
      recorder.start(1000);

      try {
        await srcVideo.play();
      } catch {
        stopLoop(true);
        statusTxt.textContent = "تعذر تشغيل المقطع للتصدير.";
        statusTxt.className = "msg err-txt";
        return;
      }

      statusTxt.textContent = "جاري التصدير حتى نهاية المقطع...";
      statusTxt.className = "msg";
      paintOnce();
      scheduleFrameDraw();

      srcVideo.onended = () => {
        if (rafId) cancelAnimationFrame(rafId);
        rafId = null;
        if (vfcId && typeof srcVideo.cancelVideoFrameCallback === "function") {
          srcVideo.cancelVideoFrameCallback(vfcId);
        }
        vfcId = null;
        if (isExporting && recorder && recorder.state !== "inactive") {
          setTimeout(() => {
            if (recorder && recorder.state !== "inactive") {
              try { recorder.stop(); } catch {}
            }
          }, 250);
        }
      };
    };

    document.getElementById("stopBtn").onclick = () => {
      stopLoop(true);
      statusTxt.textContent = "تم الإيقاف.";
      statusTxt.className = "msg";
    };
  </script>
</body>
</html>
