<!DOCTYPE html><html lang="es">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>DELTA FORCE — Plantilla Gamer</title>
  <style>
    :root {
      --bg: #0b0f0e;
      --panel: #111716;
      --muted: #9aa7a0;
      --text: #e7efe9;
      --accent: #00ff6a; /* verde estilo "neón" */
      --accent-2: #0aff9d;
      --danger: #ff4d4d;
      --warn: #ffcc00;
      --radius: 16px;
      --shadow: 0 10px 30px rgba(0, 255, 120, 0.08);
      --glow: 0 0 20px rgba(0,255,120,.35), 0 0 40px rgba(0,255,120,.2);
    }* { box-sizing: border-box; }
html, body { height: 100%; }
body {
  margin: 0; background: radial-gradient(1200px 800px at 80% -10%, rgba(0,255,120,.06), transparent 60%), var(--bg);
  color: var(--text); font-family: system-ui, -apple-system, Segoe UI, Roboto, Ubuntu, Cantarell, Noto Sans, Arial, sans-serif;
  line-height: 1.5;
}

/* Header / Hero */
header.hero {
  position: sticky; top: 0; z-index: 40; backdrop-filter: blur(8px);
  background: linear-gradient(180deg, rgba(11,15,14,.8), rgba(11,15,14,.55));
  border-bottom: 1px solid rgba(255,255,255,.06);
}
.container { max-width: 1100px; margin: 0 auto; padding: 16px; }

.brand {
  display: flex; align-items: center; gap: 14px;
}
.brand-logo {
  width: 44px; height: 44px; border-radius: 10px;
  background: conic-gradient(from 180deg, var(--accent), var(--accent-2), var(--accent));
  filter: drop-shadow(0 0 10px rgba(0,255,120,.35));
}
.brand-title {
  margin: 0; font-size: clamp(22px, 4vw, 36px); letter-spacing: .08em; font-weight: 900;
  background: linear-gradient(90deg, var(--accent) 0%, #b9ffd7 60%, var(--accent) 100%);
  -webkit-background-clip: text; background-clip: text; color: transparent; text-shadow: 0 0 8px rgba(0,255,120,.22);
}
.subtitle { margin: 2px 0 0; color: var(--muted); font-size: 14px; }

/* Nav */
nav.menu { display: flex; flex-wrap: wrap; gap: 8px; margin-top: 12px; }
nav.menu a {
  text-decoration: none; color: var(--text); font-weight: 600; font-size: 14px;
  padding: 10px 14px; border-radius: 999px; border: 1px solid rgba(255,255,255,.08);
  background: rgba(255,255,255,.02); transition: .18s; box-shadow: var(--shadow);
}
nav.menu a:hover, nav.menu a.active {
  border-color: rgba(0,255,120,.4); box-shadow: var(--glow);
}

/* Sections */
section { padding: 26px 16px; }
.panel { background: linear-gradient(180deg, rgba(255,255,255,.02), rgba(255,255,255,.01)); border: 1px solid rgba(255,255,255,.08);
  border-radius: var(--radius); padding: 18px; box-shadow: var(--shadow);
}
.grid { display: grid; gap: 16px; }
.grid.cols-2 { grid-template-columns: repeat(2, minmax(0, 1fr)); }
.grid.cols-3 { grid-template-columns: repeat(3, minmax(0, 1fr)); }
@media (max-width: 900px) {
  .grid.cols-2, .grid.cols-3 { grid-template-columns: 1fr; }
}

h2.section-title { margin: 0 0 10px; font-size: 22px; display: flex; align-items: center; gap: 10px; }
.glow-chip { font-size: 12px; padding: 4px 10px; border-radius: 999px; border: 1px solid rgba(0,255,120,.35);
  background: rgba(0,255,120,.08); text-shadow: 0 0 10px rgba(0,255,120,.35);
}

/* Controls */
.controls { display: flex; flex-wrap: wrap; gap: 10px; align-items: center; }
.btn { cursor: pointer; padding: 10px 14px; border-radius: 10px; border: 1px solid rgba(255,255,255,.1);
  background: rgba(255,255,255,.04); color: var(--text); font-weight: 700; letter-spacing: .02em; transition: .18s; }
.btn:hover { border-color: rgba(0,255,120,.45); box-shadow: var(--glow); }
.btn.primary { background: linear-gradient(180deg, rgba(0,255,120,.2), rgba(0,255,120,.06)); border-color: rgba(0,255,120,.5); }
.btn.danger { border-color: rgba(255,70,70,.45); background: rgba(255,70,70,.1); }

label { font-size: 12px; color: var(--muted); }
input[type="text"], input[type="url"], input[type="number"], textarea, select {
  width: 100%; padding: 10px 12px; border-radius: 10px; border: 1px solid rgba(255,255,255,.1);
  background: rgba(255,255,255,.03); color: var(--text); outline: none; transition: .18s;
}
input:focus, textarea:focus, select:focus { border-color: rgba(0,255,120,.5); box-shadow: var(--glow); }
textarea { min-height: 90px; resize: vertical; }

.switch { display: inline-flex; align-items: center; gap: 8px; cursor: pointer; user-select: none; }
.switch input { display: none; }
.slider { width: 44px; height: 24px; background: rgba(255,255,255,.1); border-radius: 999px; position: relative; transition: .18s; }
.slider::after { content: ""; position: absolute; top: 3px; left: 3px; width: 18px; height: 18px; border-radius: 50%; background: #fff; transition: .18s; }
.switch input:checked + .slider { background: rgba(0,255,120,.5); box-shadow: var(--glow); }
.switch input:checked + .slider::after { transform: translateX(20px); }

/* Cards */
.card { border-radius: 14px; border: 1px solid rgba(255,255,255,.08); background: rgba(255,255,255,.03); overflow: hidden; box-shadow: var(--shadow); }
.card .media { aspect-ratio: 16/9; background: #0f1413; display: grid; place-items: center; color: var(--muted); }
.card .media img { width: 100%; height: 100%; object-fit: cover; }
.card .body { padding: 14px; }
.pill { display: inline-flex; align-items: center; gap: 6px; font-size: 12px; padding: 4px 8px; border-radius: 999px; border: 1px solid rgba(255,255,255,.12); background: rgba(255,255,255,.04); }

.hidden { display: none !important; }
.muted { color: var(--muted); }
.center { text-align: center; }
.spacer { height: 18px; }

/* LED / brillos */
.neon { text-shadow: 0 0 8px rgba(0,255,120,.4), 0 0 18px rgba(0,255,120,.25); }
.pulse { animation: pulse 2.6s ease-in-out infinite; }
@keyframes pulse { 0%,100%{ filter: drop-shadow(0 0 0 rgba(0,255,120,.0)); } 50%{ filter: drop-shadow(0 0 18px rgba(0,255,120,.55)); } }

footer { padding: 30px 16px; color: var(--muted); text-align: center; }
details summary { cursor: pointer; }

  </style>
</head>
<body>
  <!-- ====== HEADER / NAV ====== -->
  <header class="hero">
    <div class="container">
      <div class="brand">
        <div class="brand-logo pulse" aria-hidden="true"></div>
        <div>
          <h1 id="siteTitle" class="brand-title neon">DELTA FORCE</h1>
          <p class="subtitle">Guía, configuraciones y comunidad — versión básica editable</p>
        </div>
      </div><nav class="menu" id="navMenu">
    <a href="#inicio" class="active">Inicio</a>
    <a href="#instrucciones">Instrucciones</a>
    <a href="#basicos">Básicos</a>
    <a href="#armas">Armas</a>
    <a href="#config">Config</a>
    <a href="#comunidad">Comunidad</a>
  </nav>
</div>

  </header>  <main class="container">
    <!-- ====== CONTROLES GLOBALES ====== -->
    <section id="inicio">
      <div class="panel">
        <h2 class="section-title">Panel de control <span class="glow-chip">modo edición</span></h2>
        <div class="controls">
          <label class="switch"><input id="toggleEdit" type="checkbox"><span class="slider"></span></label>
          <span>Activar edición en página</span>
          <button class="btn" id="btnToggleLED">LED: <span id="ledState">ON</span></button>
          <label>Color principal <input id="accentPicker" type="color" value="#00ff6a" /></label>
          <button class="btn" id="btnExport">Exportar datos</button>
          <label><input id="importFile" type="file" accept="application/json" hidden> <button class="btn" id="btnImport">Importar datos</button></label>
          <button class="btn danger" id="btnReset">Reiniciar todo</button>
        </div>
        <div class="spacer"></div>
        <div class="grid cols-3">
          <div class="panel">
            <h3 class="neon">Visibilidad de secciones</h3>
            <div class="controls" id="visibilityControls"></div>
          </div>
          <div class="panel">
            <h3 class="neon">Título del sitio</h3>
            <input id="titleInput" type="text" placeholder="DELTA FORCE" />
            <small class="muted">Consejo: usa MAYÚSCULAS para estilo más "logo". (Nota: no incluye logotipo oficial.)</small>
          </div>
          <div class="panel">
            <h3 class="neon">Subtítulo (editable)</h3>
            <div id="subtitleEditable" contenteditable="true" class="panel" style="min-height:72px">Guía, configuraciones y comunidad — versión básica editable</div>
          </div>
        </div>
      </div>
    </section><!-- ====== INSTRUCCIONES ====== -->
<section id="instrucciones">
  <div class="panel">
    <h2 class="section-title">Instrucciones</h2>
    <details open class="panel">
      <summary><strong>¿Cómo usar esta plantilla?</strong></summary>
      <ol>
        <li>Activa <em>modo edición</em> en el panel de control.</li>
        <li>Edita textos directamente (bloques <code>contenteditable</code>) o usa formularios.</li>
        <li>Agrega armas con imagen y video (YouTube o archivo mp4 alojado).</li>
        <li>Oculta/mostrar secciones desde <em>Visibilidad</em>.</li>
        <li>Todos los datos se guardan en <code>localStorage</code>. Exporta/Importa JSON para respaldar.</li>
      </ol>
    </details>
    <div class="spacer"></div>
    <div id="howtoEditable" contenteditable="true" class="panel">
      <p>Puedes personalizar colores, textos y contenido sin tocar archivos externos. Esta plantilla no incluye recursos ni logotipos oficiales del juego; usa tus propias imágenes.</p>
    </div>
  </div>
</section>

<!-- ====== BASICOS ====== -->
<section id="basicos">
  <div class="panel">
    <h2 class="section-title">Básicos</h2>
    <div class="grid cols-3">
      <div class="card"><div class="body"><h3>Movimiento</h3><p contenteditable="true">Explica sprint, deslizar, saltos, parkour, etc.</p></div></div>
      <div class="card"><div class="body"><h3>Roles</h3><p contenteditable="true">Asalto, apoyo, francotirador, médico…</p></div></div>
      <div class="card"><div class="body"><h3>Mapas</h3><p contenteditable="true">Rutas, zonas calientes, puntos de control.</p></div></div>
    </div>
  </div>
</section>

<!-- ====== ARMAS ====== -->
<section id="armas">
  <div class="panel">
    <h2 class="section-title">Configuraciones de armas <span class="glow-chip">CRUD</span></h2>
    <div class="grid cols-2">
      <!-- Formulario -->
      <div class="panel">
        <h3 class="neon">Agregar / editar arma</h3>
        <form id="weaponForm" autocomplete="off">
          <input type="hidden" id="weaponId" />
          <label>Nombre <input id="wName" type="text" placeholder="Ej: M4 Tactical" required /></label>
          <label>Tipo <select id="wType"><option>Asalto</option><option>SMG</option><option>LMG</option><option>Francotirador</option><option>Escopeta</option><option>Pistola</option></select></label>
          <div class="grid cols-3">
            <label>Daño <input id="wDamage" type="number" min="0" max="100" placeholder="70" /></label>
            <label>Retroceso <input id="wRecoil" type="number" min="0" max="100" placeholder="30" /></label>
            <label>Cadencia (RPM) <input id="wRPM" type="number" min="0" placeholder="750" /></label>
          </div>
          <label>Descripción <textarea id="wDesc" placeholder="Notas, accesorios, consejos…"></textarea></label>
          <label>URL de imagen <input id="wImg" type="url" placeholder="https://.../arma.png" /></label>
          <label>Video (YouTube o .mp4) <input id="wVid" type="url" placeholder="https://youtu.be/ID o https://.../clip.mp4" /></label>
          <div class="controls">
            <button class="btn primary" type="submit">Guardar</button>
            <button class="btn" type="button" id="btnClearForm">Limpiar</button>
          </div>
        </form>
      </div>

      <!-- Lista -->
      <div class="panel">
        <div class="controls" style="justify-content: space-between;">
          <div>
            <strong>Armas guardadas</strong>
            <span class="muted" id="weaponCount"></span>
          </div>
          <div class="controls">
            <label>Filtrar <select id="filterType"><option value="">Todas</option><option>Asalto</option><option>SMG</option><option>LMG</option><option>Francotirador</option><option>Escopeta</option><option>Pistola</option></select></label>
            <button class="btn" id="btnSortAZ">A→Z</button>
          </div>
        </div>
        <div id="weaponList" class="grid cols-2"></div>
      </div>
    </div>
  </div>
</section>

<!-- ====== CONFIG / APARIENCIA ====== -->
<section id="config">
  <div class="panel">
    <h2 class="section-title">Configuración & Apariencia</h2>
    <div class="grid cols-3">
      <div class="panel">
        <h3 class="neon">Colores</h3>
        <label>Principal (neón) <input id="colorPrimary" type="color" value="#00ff6a" /></label>
        <label>Secundario <input id="colorSecondary" type="color" value="#0aff9d" /></label>
        <button class="btn" id="btnApplyColors">Aplicar</button>
      </div>
      <div class="panel">
        <h3 class="neon">Efecto LED</h3>
        <label class="switch"><input id="ledToggle" type="checkbox" checked><span class="slider"></span></label>
        <span>Animación de pulso / glow</span>
      </div>
      <div class="panel">
        <h3 class="neon">Secciones</h3>
        <p class="muted">También puedes ocultar/mostrar desde el panel de control.</p>
        <div class="controls" id="visibilityControls2"></div>
      </div>
    </div>
  </div>
</section>

<!-- ====== COMUNIDAD (comentarios locales) ====== -->
<section id="comunidad">
  <div class="panel">
    <h2 class="section-title">Comunidad (local)</h2>
    <div class="grid cols-2">
      <div class="panel">
        <h3 class="neon">Nuevo comentario</h3>
        <label>Nombre <input id="cName" type="text" placeholder="Tu nick" /></label>
        <label>Comentario <textarea id="cText" placeholder="Escribe algo…"></textarea></label>
        <button class="btn primary" id="btnAddComment">Publicar</button>
      </div>
      <div class="panel">
        <h3 class="neon">Comentarios</h3>
        <div id="commentList" class="grid"></div>
      </div>
    </div>
  </div>
</section>

  </main>  <footer>
    <small>Plantilla educativa/fan-made. No contiene ni distribuye logotipos oficiales. Usa tus propios recursos. © 2025</small>
  </footer>  <script>
    // ====== Estado / almacenamiento ======
    const KEYS = {
      settings: 'df_settings_v1',
      weapons: 'df_weapons_v1',
      comments: 'df_comments_v1'
    };

    const $ = s => document.querySelector(s);
    const $$ = s => Array.from(document.querySelectorAll(s));

    const state = {
      edit: false,
      settings: {
        accent: '#00ff6a',
        accent2: '#0aff9d',
        led: true,
        title: 'DELTA FORCE',
        subtitle: 'Guía, configuraciones y comunidad — versión básica editable',
        visibility: { inicio:true, instrucciones:true, basicos:true, armas:true, config:true, comunidad:true },
      },
      weapons: [],
      comments: []
    };

    function saveAll(){ localStorage.setItem(KEYS.settings, JSON.stringify(state.settings)); localStorage.setItem(KEYS.weapons, JSON.stringify(state.weapons)); localStorage.setItem(KEYS.comments, JSON.stringify(state.comments)); }
    function loadAll(){
      try {
        const s = JSON.parse(localStorage.getItem(KEYS.settings)); if (s) Object.assign(state.settings, s);
        const w = JSON.parse(localStorage.getItem(KEYS.weapons)); if (w) state.weapons = w;
        const c = JSON.parse(localStorage.getItem(KEYS.comments)); if (c) state.comments = c;
      } catch(e){ console.warn('No se pudo cargar localStorage', e); }
    }

    // ====== Apariencia ======
    function applyTheme(){
      document.documentElement.style.setProperty('--accent', state.settings.accent);
      document.documentElement.style.setProperty('--accent-2', state.settings.accent2);
      $('#siteTitle').textContent = state.settings.title;
      $('#subtitleEditable').textContent = state.settings.subtitle;
      $('#colorPrimary').value = state.settings.accent; $('#colorSecondary').value = state.settings.accent2; $('#accentPicker').value = state.settings.accent;
      $('#ledToggle').checked = state.settings.led; $('#ledState').textContent = state.settings.led? 'ON':'OFF';
      $('.brand-logo').classList.toggle('pulse', state.settings.led);
      // Visibilidad
      Object.entries(state.settings.visibility).forEach(([id, on])=> document.getElementById(id)?.classList.toggle('hidden', !on));
      // Refrescar chips de controles
      renderVisibilityControls();
    }

    // ====== Controles de visibilidad ======
    function renderVisibilityControls(){
      const html = Object.keys(state.settings.visibility).map(id => {
        const on = state.settings.visibility[id];
        return `<label class="switch"><input data-section="${id}" type="checkbox" ${on?'checked':''}><span class="slider"></span></label><span>${id}</span>`;
      }).join('');
      $('#visibilityControls').innerHTML = html;
      $('#visibilityControls2').innerHTML = html;
      [...$$('#visibilityControls input'), ...$$('#visibilityControls2 input')].forEach(inp=>{
        inp.onchange = (e)=>{ const sec = e.target.getAttribute('data-section'); state.settings.visibility[sec] = e.target.checked; applyTheme(); saveAll(); };
      });
    }

    // ====== Modo edición ======
    function setEditMode(on){
      state.edit = on; document.body.classList.toggle('edit', on);
      // Habilitar contenteditable
      ['subtitleEditable','howtoEditable'].forEach(id => { const el = document.getElementById(id); if (el) el.setAttribute('contenteditable', on); });
      $('#titleInput').disabled = !on; $('#accentPicker').disabled = !on;
    }

    // ====== Armas CRUD ======
    function renderWeapons(){
      const list = $('#weaponList'); const filter = $('#filterType').value;
      let arr = [...state.weapons];
      if (filter) arr = arr.filter(w => w.type === filter);
      list.innerHTML = arr.map(w => weaponCardHTML(w)).join('');
      $('#weaponCount').textContent = `(${arr.length})`;
      // Bind botones
      arr.forEach(w => bindWeaponActions(w.id));
    }

    function weaponCardHTML(w){
      const hasVid = !!w.video;
      const embed = hasVid ? makeVideoEmbed(w.video) : '';
      return `
        <div class="card" id="weapon-${w.id}">
          <div class="media">${w.img ? `<img src="${w.img}" alt="${w.name}">` : '<span class="muted">Sin imagen</span>'}</div>
          <div class="body">
            <div class="controls" style="justify-content: space-between;">
              <h3 class="neon" style="margin:0">${w.name}</h3>
              <span class="pill">${w.type}</span>
            </div>
            <p class="muted">Daño: <strong>${w.damage??'-'}</strong> · Retroceso: <strong>${w.recoil??'-'}</strong> · RPM: <strong>${w.rpm??'-'}</strong></p>
            <p>${w.desc||''}</p>
            ${embed}
            <div class="controls" style="margin-top:8px">
              <button class="btn" data-action="edit" data-id="${w.id}">Editar</button>
              <button class="btn danger" data-action="del" data-id="${w.id}">Borrar</button>
            </div>
          </div>
        </div>`;
    }

    function bindWeaponActions(id){
      const card = document.getElementById(`weapon-${id}`); if (!card) return;
      card.querySelector('[data-action="edit"]').onclick = ()=> fillWeaponForm(id);
      card.querySelector('[data-action="del"]').onclick = ()=> deleteWeapon(id);
    }

    function makeVideoEmbed(url){
      try {
        const yt = parseYouTube(url);
        if (yt) return `<div class="media"><iframe width="100%" height="100%" src="https://www.youtube.com/embed/${yt}" frameborder="0" allowfullscreen></iframe></div>`;
        if (url.endsWith('.mp4')) return `<video class="media" controls src="${url}" style="width:100%"></video>`;
      } catch (e) {}
      return '';
    }

    function parseYouTube(url){
      const rx = /(?:youtu.be\/|v=|embed\/)([A-Za-z0-9_-]{6,})/; const m = url.match(rx); return m? m[1]: null;
   
