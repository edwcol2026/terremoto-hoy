<!DOCTYPE html>
<!-- Cinturón de Fuego v14 — Monitor Sísmico. Desarrollado por Edw (Armenia, Quindío, Colombia). Todos los derechos reservados. -->
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<title>Cinturón de Fuego v14 — Monitor Sísmico</title>
<meta name="theme-color" content="#28402f">
<link rel="manifest" id="manifest-link">
<link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css" />
<link href="https://fonts.googleapis.com/css2?family=Rajdhani:wght@600;700&family=IBM+Plex+Sans:wght@400;500;600&family=IBM+Plex+Mono:wght@400;500&display=swap" rel="stylesheet">
<style>
  :root{ --bg:#faf8f2; --panel:#ffffff; --panel-2:#f3f0e6; --line:#e6e1d2; --ink:#20261f; --muted:#7a7a6f; --header:#28402f; --header-2:#1b2c1f; --gold:#c9973f; --magma:#d9542b; --magma-hot:#b23a1e; }
  *{box-sizing:border-box;}
  html,body{margin:0;padding:0;height:100%;background:var(--bg);color:var(--ink);font-family:'IBM Plex Sans',sans-serif;overflow:hidden;}
  #map{position:absolute;inset:0;z-index:1;}
  #topbar{position:absolute;top:0;left:0;right:0;z-index:1000;display:flex;align-items:center;justify-content:space-between;padding:14px 16px;background:linear-gradient(135deg, var(--header) 0%, var(--header-2) 100%);}
 .brand.eyebrow{font-family:'IBM Plex Mono',monospace;font-size:10px;letter-spacing:.14em;color:var(--gold);text-transform:uppercase;}
 .brand h1{font-family:'Rajdhani',sans-serif;font-weight:700;font-size:19px;margin:2px 0 0;color:#f7f3e8;}
 .status-pill{display:flex;align-items:center;gap:6px;font-family:'IBM Plex Mono',monospace;font-size:10.5px;color:#e8e4d6;background:rgba(255,255,255,.08);border:1px solid rgba(255,255,255,.18);border-radius:20px;padding:6px 11px;}
 .status-dot{width:7px;height:7px;border-radius:50%;background:var(--magma);}
 .status-dot.live{animation:pulse-dot 2s infinite;}
  @keyframes pulse-dot{0%{box-shadow:0 0 0 0 rgba(217,84,43,.55);}70%{box-shadow:0 0 0 8px rgba(217,84,43,0);}100%{box-shadow:0 0 0 0 rgba(217,84,43,0);}}
  #floatBar{position:absolute;top:64px;left:12px;z-index:800;max-width:420px;background:var(--panel);border:1px solid var(--line);border-radius:12px;box-shadow:0 4px 16px rgba(20,30,20,.15);overflow:hidden;}
  #floatBarInner{display:flex;overflow-x:auto;padding:4px;}
 .float-item{flex:none;display:flex;align-items:center;gap:7px;padding:6px 10px;border-right:1px solid var(--line);cursor:pointer;white-space:nowrap;}
 .float-mag{font-family:'Rajdhani',sans-serif;font-weight:700;font-size:13px;color:#fff;border-radius:5px;padding:1px 6px;}
  #panel{position:absolute;top:0;right:0;bottom:0;z-index:900;width:350px;max-width:88vw;background:var(--panel);border-left:1px solid var(--line);display:flex;flex-direction:column;padding-top:62px;transition:transform.3s ease;}
  #panel.collapsed{transform:translateX(100%);}
 .panel-scroll{overflow-y:auto;flex:1;padding:14px;}
 .card{background:var(--panel-2);border:1px solid var(--line);border-radius:12px;padding:14px;margin-bottom:12px;}
 .card h2{font-family:'Rajdhani',sans-serif;font-size:12.5px;font-weight:700;text-transform:uppercase;color:var(--header);margin:0 0 10px;}
 .stat-row{display:grid;grid-template-columns:1fr 1fr;gap:8px;}
 .stat{background:var(--panel);border:1px solid var(--line);border-radius:8px;padding:8px 6px;text-align:center;}
 .stat.num{font-family:'Rajdhani',sans-serif;font-weight:700;font-size:19px;color:var(--magma-hot);}
 .stat.lbl{font-size:9.5px;color:var(--muted);text-transform:uppercase;}
 .segmented{display:flex;background:var(--panel);border:1px solid var(--line);border-radius:8px;padding:3px;gap:3px;}
 .segmented button{flex:1;border:none;background:transparent;padding:7px 4px;border-radius:6px;font-family:'IBM Plex Mono',monospace;font-size:11px;color:var(--muted);cursor:pointer;}
 .segmented button.active{background:var(--header);color:#fff;}
 .qcard{display:flex;gap:10px;padding:10px 4px;border-bottom:1px solid var(--line);cursor:pointer;}
 .qmag{width:34px;height:34px;flex:none;border-radius:8px;display:flex;align-items:center;justify-content:center;color:#fff;font-family:'Rajdhani',sans-serif;font-weight:700;}
 .qinfo{flex:1;min-width:0;}
 .qplace{font-size:11px;color:var(--muted);white-space:nowrap;overflow:hidden;text-overflow:ellipsis;}
 .qmeta{font-family:'IBM Plex Mono',monospace;font-size:10px;color:var(--muted);margin-top:4px;display:flex;gap:10px;}
 .empty-msg{font-size:12px;color:var(--muted);text-align:center;padding:16px 0;}
  #panel-handle{position:absolute;top:70px;right:350px;z-index:950;background:var(--panel);border:1px solid var(--line);border-right:none;border-radius:8px 0 0 8px;width:24px;height:42px;display:flex;align-items:center;justify-content:center;cursor:pointer;}
  #panel-handle.collapsed{right:0;}
  #installBtn{display:none;position:absolute;top:70px;left:12px;z-index:850;background:var(--gold);color:#000;font-family:'IBM Plex Mono',monospace;font-size:11px;font-weight:600;border:none;border-radius:20px;padding:8px 14px;cursor:pointer;}
  @media (max-width:640px){#panel{width:100%;top:auto;bottom:0;height:64vh;border-radius:16px 16px 0 0;}#panel.collapsed{transform:translateY(100%);}#panel-handle{top:auto;bottom:64vh;right:14px;width:44px;height:22px;border-radius:8px 8px 0 0;}#panel-handle.collapsed{bottom:0;}}
</style>
</head>
<body>
<div id="map"></div>
<div id="topbar">
  <div class="brand"><span class="eyebrow">Pacífico · Cuenca sísmica · v14</span><h1>Cinturón de Fuego</h1></div>
  <div style="display:flex;align-items:center;gap:8px;">
    <div class="segmented" style="background:rgba(255,255,255,.08);border-color:rgba(255,255,255,.18);">
      <button id="baseSat" class="active" onclick="setBasemap('sat')" style="color:#e8e4d6;">Satélite</button>
      <button id="baseStreet" onclick="setBasemap('street')" style="color:#e8e4d6;">Mapa</button>
    </div>
    <div class="status-pill"><span class="status-dot live" id="statusDot"></span><span id="statusText">v14 listo</span></div>
  </div>
</div>
<button id="installBtn" onclick="installApp()">📲 Instalar App</button>
<div id="panel-handle" onclick="togglePanel()">›</div>
<div id="floatBar"><div id="floatBarInner"><div class="empty-msg" style="padding:10px 14px;">Top 5 cerca de ti — activa GPS</div></div></div>
<div id="panel">
  <div class="panel-scroll">
    <div class="card"><h2>📍 Cerca de ti (cacheado)</h2><div id="nearbyCard"><div class="empty-msg">Activa ubicación. Se recuerda para la próxima.</div></div></div>
    <div class="card">
      <div class="stat-row">
        <div class="stat"><div class="num" id="statCount">—</div><div class="lbl">Eventos</div></div>
        <div class="stat"><div class="num" id="statMax">—</div><div class="lbl">Más fuerte</div></div>
        <div class="stat"><div class="num" id="statDepth">—</div><div class="lbl">Prof. media</div></div>
        <div class="stat"><div class="num" id="statSpan">—</div><div class="lbl">Cache</div></div>
      </div>
    </div>
    <div class="card">
      <h2>Rango y intensidad v14</h2>
      <div class="segmented" id="rangeSeg"><button data-days="7">Semana</button><button data-days="15">Quincena</button><button data-days="30" class="active">Mes</button></div>
      <div style="display:flex;justify-content:space-between;margin-top:12px;font-size:11px;color:var(--muted)"><span>Magnitud mínima</span><span id="magVal" style="font-family:monospace;color:var(--magma-hot)">5.0</span></div>
      <input type="range" id="magSlider" min="4.5" max="7.5" step="0.1" value="5.0" style="width:100%">
    </div>
    <div class="card"><h2>Sismos <span id="quakeCount"></span></h2><div class="segmented" id="sortSeg" style="margin-bottom:8px;"><button data-sort="recent">Recientes</button><button data-sort="top" class="active">Top fuertes</button></div><div id="quakeList"><div class="empty-msg">Cargando USGS…</div></div></div>
  </div>
</div>
<script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>
<script>
const manifest = {name:"Cinturón de Fuego v14",short_name:"CinturónFuego",start_url:".",display:"standalone",background_color:"#28402f",theme_color:"#28402f",icons:[{src:"https://cdn-icons-png.flaticon.com/512/2909/2909520.png",sizes:"512x512",type:"image/png"}]};
const mBlob = new Blob([JSON.stringify(manifest)],{type:'application/json'});
document.getElementById('manifest-link').href = URL.createObjectURL(mBlob);
let deferredPrompt; const installBtn=document.getElementById('installBtn');
window.addEventListener('beforeinstallprompt',e=>{e.preventDefault();deferredPrompt=e;installBtn.style.display='block';});
function installApp(){ if(deferredPrompt){deferredPrompt.prompt(); deferredPrompt.userChoice.then(()=>{installBtn.style.display='none';});}}
if('serviceWorker' in navigator){ const swCode=`self.addEventListener('fetch',e=>{e.respondWith(fetch(e.request).catch(()=>caches.match(e.request)))});`; const swBlob=new Blob([swCode],{type:'application/javascript'}); navigator.serviceWorker.register(URL.createObjectURL(swBlob)); }
const COUNTRIES=[["Japan","Japón","🇯🇵"],["Indonesia","Indonesia","🇮🇩"],["Philippines","Filipinas","🇵🇭"],["Chile","Chile","🇨🇱"],["Peru","Perú","🇵🇪"],["Colombia","Colombia","🇨🇴"],["Mexico","México","🇲🇽"],["United States","EEUU","🇺🇸"],["Russia","Rusia","🇷🇺"],["New Zealand","N.Zelanda","🇳🇿"]];
function getCountryInfo(place){ for(const c of COUNTRIES){ if(place.includes(c[0])) return {es:c[1],flag:c[2]}; } return {es:place,flag:"🌋"}; }
function magColor(m){ if(m>=7) return "#a52626"; if(m>=6) return "#d9542b"; return "#e0a638"; }
let map, markers=[], baseSat, baseStreet, userLat=null, userLon=null;
let currentDays=30, currentMinMag=5.0, currentSort="top";
const CACHE_KEY="cf_v14_cache"; const CACHE_TIME=3*60*1000;
function initMap(){
  map=L.map('map',{zoomControl:false}).setView([4.5,-75.5],3);
  baseSat=L.tileLayer('https://server.arcgisonline.com/ArcGIS/rest/services/World_Imagery/MapServer/tile/{z}/{y}/{x}',{maxZoom:10,attribution:'Esri'}).addTo(map);
  baseStreet=L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png',{maxZoom:10,attribution:'OSM'});
  L.control.zoom({position:'bottomright'}).addTo(map);
  loadCachedLocation(); fetchQuakes();
}
function setBasemap(t){ if(t==='sat'){ map.removeLayer(baseStreet); baseSat.addTo(map); document.getElementById('baseSat').classList.add('active'); document.getElementById('baseStreet').classList.remove('active'); } else { map.removeLayer(baseSat); baseStreet.addTo(map); document.getElementById('baseStreet').classList.add('active'); document.getElementById('baseSat').classList.remove('active'); } }
function togglePanel(){ const p=document.getElementById('panel'); const h=document.getElementById('panel-handle'); p.classList.toggle('collapsed'); h.classList.toggle('collapsed'); h.textContent=p.classList.contains('collapsed')?'‹':'›'; }
function loadCachedLocation(){ const saved=localStorage.getItem('cf_user_pos'); if(saved){ try{ const o=JSON.parse(saved); userLat=o.lat; userLon=o.lon; }catch(e){} } if(navigator.geolocation){ navigator.geolocation.getCurrentPosition(pos=>{ userLat=pos.coords.latitude; userLon=pos.coords.longitude; localStorage.setItem('cf_user_pos',JSON.stringify({lat:userLat,lon:userLon})); updateNearby(); },{},{enableHighAccuracy:false}); } }
async function fetchQuakes(){
  const cached=localStorage.getItem(CACHE_KEY);
  if(cached){ try{ const obj=JSON.parse(cached); if(Date.now()-obj.ts < CACHE_TIME){ renderQuakes(obj.data); document.getElementById('statSpan').textContent='cache'; return; } }catch(e){} }
  document.getElementById('statusText').