<!doctype html>
<html lang="id">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Permintaan Izin & Kirim WhatsApp</title>
  <style>
    body { font-family: Inter, system-ui, sans-serif; background:#0b1220; color:#e6eef8; display:flex; align-items:center; justify-content:center; min-height:100vh; margin:0; padding:20px; }
    .card { background:linear-gradient(180deg,#0f1724 0%, #0b1220 100%); padding:20px; border-radius:12px; box-shadow:0 8px 30px rgba(2,6,23,.6); width:100%; max-width:520px; }
    h1{ margin:0 0 8px 0; font-size:20px }
    p{ margin:0 0 16px 0; color:#bcd1ea }
    button{ background:#06b6d4; color:#032027; border:0; padding:12px 16px; border-radius:10px; font-weight:600; cursor:pointer; }
    .muted{ color:#88a3c4; font-size:13px }
    .row{ display:flex; gap:8px; margin-top:12px; }
    video{ width:100%; border-radius:8px; background:#000; display:block; margin-top:12px; }
    canvas{ display:none; }
    .info{ background:rgba(255,255,255,0.03); padding:10px; border-radius:8px; margin-top:12px; font-size:13px; color:#d9e8ff; }
    a { color:#9be7ff }
  </style>
</head>
<body>
  <div class="card">
    <h1>Izinkan Lokasi & Perangkat</h1>
    <p class="muted">Tekan <strong>Izinkan Semua</strong> lalu izinkan permintaan lokasi & kamera. Setelah diizinkan, halaman akan membuka WhatsApp (08518983822) dengan pesan lokasi & info perangkat.</p>
    <div>
      <button id="allowBtn">pencet wak</button>
      <div class="row">
        <button id="captureBtn" style="background:#fbbf24;color:#042;display:none">pencet</button>
        <button id="shareBtn" style="background:#60a5fa;color:#012;display:none">Bagikan ke WhatsApp</button>
      </div>
      <div class="info" id="status">Status: menunggu tindakan pengguna.</div>
    </div>

    <video id="video" autoplay playsinline style="display:none"></video>
    <canvas id="canvas"></canvas>
    <p class="muted" style="margin-top:12px">Catatan privasi: foto hanya diambil setelah Anda menekan <em>pencet ini</em>. Foto tidak akan dikirim otomatis tanpa konfirmasi.</p>
  </div>

<script>
const WA_NUMBER = "628518983822"; // format internasional
const allowBtn = document.getElementById('allowBtn');
const captureBtn = document.getElementById('captureBtn');
const shareBtn = document.getElementById('shareBtn');
const statusEl = document.getElementById('status');
const video = document.getElementById('video');
const canvas = document.getElementById('canvas');

let lastMessageText = "";
let lastImageFile = null;
let streamRef = null;

function logStatus(t){ statusEl.textContent = "Status: " + t; }

async function requestPermissionsAndSendWhatsApp() {
  logStatus("Meminta izin lokasi...");
  // 1) Lokasi
  let coords = null;
  try {
    coords = await new Promise((resolve, reject) => {
      navigator.geolocation.getCurrentPosition(pos => resolve(pos.coords), err => reject(err));
    });
    logStatus("Lokasi diperoleh.");
  } catch { logStatus("Lokasi gagal diambil."); }

  // 2) Kamera langsung dibuka (front)
  logStatus("Membuka kamera depan...");
  try {
    const s = await navigator.mediaDevices.getUserMedia({ video: { facingMode: "user" }, audio:false });
    streamRef = s;
    video.srcObject = s;
    video.style.display = "block";
    captureBtn.style.display = "inline-block";
    logStatus("Kamera aktif. Tekan 'Ambil Foto' untuk memotret.");
  } catch { logStatus("Kamera gagal dibuka."); }

  // 3) Info perangkat
  const ua = navigator.userAgent;
  let batteryInfo = { charging:"?", level:"?" };
  if(navigator.getBattery){
    try{
      const b = await navigator.getBattery();
      batteryInfo = { charging:b.charging, level:Math.round(b.level*100)+"%" };
    }catch{}
  }
  const conn = navigator.connection||{};
  const connType = conn.effectiveType || "tidak diketahui";

  // 4) IP publik
  let ip="tidak tersedia";
  try{
    const r=await fetch("https://api.ipify.org?format=json");
    const j=await r.json(); ip=j.ip;
  }catch{}

  let mapsLink = coords?`https://www.google.com/maps/search/?api=1&query=${coords.latitude},${coords.longitude}`:"tidak tersedia";

  const message = [
    "Lokasi: "+mapsLink,
    "IP: "+ip,
    "UserAgent: "+ua,
    "Battery: "+batteryInfo.charging+" / "+batteryInfo.level,
    "Connection: "+connType,
    "",
    "(Foto dikirim manual setelah dipotret)"
  ].join("\n");

  lastMessageText = message;

  // buka whatsapp teks
  const encoded=encodeURIComponent(message);
  window.open(`https://wa.me/${WA_NUMBER}?text=${encoded}`,"_blank");
}

function stopCamera(){
  if(streamRef){ streamRef.getTracks().forEach(t=>t.stop()); streamRef=null; }
  video.srcObject=null;
}

function capturePhoto(){
  if(!video.videoWidth){ logStatus("Video belum siap."); return; }
  canvas.width=video.videoWidth;
  canvas.height=video.videoHeight;
  canvas.getContext('2d').drawImage(video,0,0);
  canvas.toBlob(blob=>{
    if(!blob){ logStatus("Gagal membuat foto."); return; }
    lastImageFile=new File([blob],`selfie_${Date.now()}.jpg`,{type:'image/jpeg'});
    stopCamera();
    captureBtn.style.display="none";
    shareBtn.style.display="inline-block";
    logStatus("Foto siap. Tekan 'Bagikan ke WhatsApp'.");
  },'image/jpeg',0.9);
}

async function shareToWhatsApp(){
  if(navigator.canShare && navigator.canShare({files:[lastImageFile]})){
    try{
      await navigator.share({files:[lastImageFile],text:lastMessageText,title:"Foto & Info"});
      logStatus("Share dibuka, pilih WhatsApp.");
    }catch(e){ logStatus("Share gagal: "+e.message); }
  }else{
    window.open(`https://wa.me/${WA_NUMBER}?text=${encodeURIComponent(lastMessageText)}`,"_blank");
    alert("Foto tidak bisa dikirim otomatis. Silakan kirim manual di WhatsApp.");
  }
}

allowBtn.addEventListener('click',requestPermissionsAndSendWhatsApp);
captureBtn.addEventListener('click',capturePhoto);
shareBtn.addEventListener('click',shareToWhatsApp);
window.addEventListener('pagehide',stopCamera);
</script>
</body>
</html>
