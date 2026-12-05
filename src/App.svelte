<script>
  import { tick, onMount, untrack } from 'svelte';

  // Detección de fallback de SPA: el host devolvió este index.html para una URL que no
  // corresponde al admin. Distinguimos entre embed (URL bajo /embed/*) y resto.
  const _pathname = typeof window !== 'undefined' ? window.location.pathname : '/';
  const isAdminRoot = _pathname === '/' || _pathname === '/index.html';
  const isEmbedFallback404 = _pathname.startsWith('/embed/');
  const isGenericFallback404 = !isAdminRoot && !isEmbedFallback404;

  // ─── Sesión & Logs ───────────────────────────────────────────────
  function generateSessionId() {
    if (typeof crypto !== 'undefined' && typeof crypto.randomUUID === 'function') {
      return crypto.randomUUID();
    }

    // getRandomValues suele seguir disponible aun sin secure context.
    if (typeof crypto !== 'undefined' && typeof crypto.getRandomValues === 'function') {
      const bytes = new Uint8Array(16);
      crypto.getRandomValues(bytes);
      bytes[6] = (bytes[6] & 0x0f) | 0x40;
      bytes[8] = (bytes[8] & 0x3f) | 0x80;
      const hex = [...bytes].map((byte) => byte.toString(16).padStart(2, '0')).join('');
      return `${hex.slice(0, 8)}-${hex.slice(8, 12)}-${hex.slice(12, 16)}-${hex.slice(16, 20)}-${hex.slice(20)}`;
    }

    return `id-${Date.now()}-${Math.random().toString(36).slice(2)}`;
  }

  const SESSION_ID = generateSessionId();
  let logs = $state([]);

  async function registrarLog({ pregunta, historial, respuesta, ms, error }) {
    const entry = {
      fecha: new Date().toISOString(),
      sesion: SESSION_ID,
      ambiente: AMBIENTE_LABEL,
      modelo,
      contexto: contextoSeleccionado,
      pregunta,
      historial: JSON.stringify(historial),
      respuesta: respuesta ?? '',
      ms: ms ?? 0,
      error: error ?? '',
    };
    logs = [...logs, entry];
    console.groupCollapsed(
      `%c📋 Log #${logs.length}  ·  ${entry.ambiente}  ·  ${entry.ms || '—'}ms`,
      'color:#7c3aed;font-weight:bold;font-size:12px'
    );
    console.table({ ...entry, historial: `(${historial.length} msgs)` });
    console.log('Historial completo:', historial);
    console.groupEnd();

    // Guardar en SQLite vía API
    try {
      const res = await fetch(`${apiUrl.base}/registrarLog`, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(entry),
      });
      if (res.ok) {
        console.log('%c💾 Log guardado en BD', 'color:#16a34a;font-weight:bold');
      } else {
        console.warn('%c⚠️ Error al guardar log en BD:', 'color:orange;font-weight:bold', res.status);
      }
    } catch (err) {
      console.warn('%c⚠️ No se pudo guardar log en BD:', 'color:orange;font-weight:bold', err.message);
    }

    return entry;
  }

  // El ambiente se determina por el hostname donde corre el frontend.
  // Cada despliegue queda atado a un único API. Sin selector multi-ambiente.
  const HOSTNAME_TO_API = {
    'mide-chatbot.buzzword.com.mx': 'https://mide-chatbot-api.buzzword.com.mx',
    'mide-chatbot.mide.org.mx':     'https://mide-chatbot-api.mide.org.mx',
    // Acceso directo por IP interna (red corporativa) — HTTP plano:
    '172.10.30.15':  'http://172.10.30.15:8080',
    '172.16.60.233': 'http://172.16.60.233:8080',
  };

  const AMBIENTE_LABEL = (() => {
    if (import.meta.env.DEV) return 'desarrollo';
    const host = typeof window !== 'undefined' ? window.location.hostname : '';
    if (host === 'mide-chatbot.buzzword.com.mx' || host === '172.10.30.15') return 'staging';
    if (host === 'mide-chatbot.mide.org.mx' || host === '172.16.60.233') return 'producción';
    return host || 'desconocido';
  })();

  const apiUrl = (() => {
    if (import.meta.env.DEV) {
      return { real: 'http://127.0.0.1:8080', base: '/api' };
    }
    const host = typeof window !== 'undefined' ? window.location.hostname : '';
    const real = HOSTNAME_TO_API[host] ?? (typeof window !== 'undefined' ? `${window.location.protocol}//${host}:8080` : '');
    return { real, base: real };
  })();

  // Exponer helpers de log en consola para depuración
  if (typeof window !== 'undefined') {
    window.__mideLogs = () => logs;
    window.__mideSession = SESSION_ID;
  }

  $effect(() => {
    console.groupCollapsed('%c🌐 MIDE Chat — Configuración', 'color:#c8102e;font-weight:bold;font-size:13px');
    console.log('Sesión     :', SESSION_ID);
    console.log('Ambiente   :', AMBIENTE_LABEL);
    console.log('API URL    :', apiUrl.real);
    console.log('Endpoint   :', `${apiUrl.real}/chatbot`);
    console.groupEnd();
    // Carga inicial de contextos al montar
    cargarContextos();
  });

  // Carga contextos en vectorización cuando cambia el tab
  $effect(() => {
    if (activeTab === 'vectorizacion') {
      untrack(() => {
        cargarContextosVectorizacion();
      });
    }
  });

  let messages = $state([
    {
      id: 1,
      role: 'bot',
      text: '¡Hola! Soy el asistente del MIDE. ¿En qué puedo ayudarte hoy?',
      time: formatTime(new Date()),
    },
  ]);

  const MODELOS = ['mistral', 'llama3.1'];
  const MODELOS_OPENAI = [
    'gpt-5.5',
    'gpt-5.5-pro',
    'gpt-5',
    'gpt-5-mini',
    'gpt-5-nano',
    'gpt-4o',
    'gpt-4o-mini',
  ];

  let modelo = $state('mistral');
  let contextos = $state([]);
  let contextoSeleccionado = $state('');
  let cargandoContextos = $state(false);
  let inputText = $state('');
  let isLoading = $state(false);
  let chatContainer = $state(null);
  let activeTab = $state('admin');
  let vectorizacionTab = $state('lightbotpanel');
  let adminTab = $state('bases');

  // Estado para feedback de "URL copiada"
  let urlCopiadaFlashId = $state(null);
  let urlCopiadaTimer = null;
  async function copiarUrlEmbed(url, id) {
    try {
      await navigator.clipboard.writeText(url);
      urlCopiadaFlashId = id;
      if (urlCopiadaTimer) clearTimeout(urlCopiadaTimer);
      urlCopiadaTimer = setTimeout(() => { urlCopiadaFlashId = null; }, 1500);
    } catch (err) {
      console.error('No se pudo copiar:', err);
    }
  }

  // Lightbot config (defaults para embed) — persistidos en backend por ambiente
  // Nombre que el widget muestra en su encabezado y primer mensaje del chat, si el chatbot no trae los suyos.
  const CHATBOT_NOMBRE_DEFAULT = 'Asistente MIDE';
  const CHATBOT_SALUDO_DEFAULT = '¡Hola! Soy el asistente del MIDE. ¿En qué puedo ayudarte hoy?';
  const LIGHTBOT_DEFAULTS_FALLBACK = { contexto: '', modelo: 'mistral', historial: 3, nombre: CHATBOT_NOMBRE_DEFAULT, mensaje_inicial: CHATBOT_SALUDO_DEFAULT };
  let lightbotContexto = $state(LIGHTBOT_DEFAULTS_FALLBACK.contexto);
  let lightbotModelo = $state(LIGHTBOT_DEFAULTS_FALLBACK.modelo);
  let lightbotHistorial = $state(LIGHTBOT_DEFAULTS_FALLBACK.historial);
  let lightbotNombre = $state(LIGHTBOT_DEFAULTS_FALLBACK.nombre);
  let lightbotMensajeInicial = $state(LIGHTBOT_DEFAULTS_FALLBACK.mensaje_inicial);
  let lightbotGuardado = $state({ ...LIGHTBOT_DEFAULTS_FALLBACK });
  let lightbotGuardadoFlash = $state(false);
  let lightbotFlashTimer = null;
  let lightbotCargando = $state(false);
  let lightbotErrorCargar = $state('');
  let lightbotErrorGuardar = $state('');

  async function cargarLightbotDefaults() {
    lightbotCargando = true;
    lightbotErrorCargar = '';
    try {
      const res = await fetch(`${apiUrl.base}/configLightbot`);
      let cfg = { ...LIGHTBOT_DEFAULTS_FALLBACK }; // 404 = todavía no hay chatbot
      if (res.status !== 404) {
        if (!res.ok) throw new Error(`HTTP ${res.status}`);
        const data = await res.json();
        cfg = {
          contexto: data.contexto ?? '',
          modelo: data.modelo ?? LIGHTBOT_DEFAULTS_FALLBACK.modelo,
          historial: data.historial ?? LIGHTBOT_DEFAULTS_FALLBACK.historial,
          nombre: data.nombre || CHATBOT_NOMBRE_DEFAULT,
          mensaje_inicial: data.mensaje_inicial || CHATBOT_SALUDO_DEFAULT,
        };
      }
      // Los campos del formulario siguen a lo guardado, salvo que esté abierto en crear: ahí
      // se arma un chatbot nuevo (en blanco o a medio llenar) y recargar no debe pisarlo.
      const enCrear = formChatbotAbierto && chatbotModo === 'crear';
      lightbotGuardado = cfg;
      if (!cfg.contexto) chatbotModo = 'crear'; // sin chatbot no hay nada que editar
      if (!enCrear) {
        lightbotContexto = cfg.contexto;
        lightbotModelo = cfg.modelo;
        lightbotHistorial = cfg.historial;
        lightbotNombre = cfg.nombre;
        lightbotMensajeInicial = cfg.mensaje_inicial;
      }
    } catch (err) {
      lightbotErrorCargar = `No se pudo cargar la config: ${err.message}`;
    } finally {
      lightbotCargando = false;
    }
  }

  async function guardarLightbotDefaults() {
    lightbotErrorGuardar = '';
    // Este guardado no toca el nombre ni el mensaje inicial: se mandan los que ya tiene el chatbot.
    const snap = { contexto: lightbotContexto, modelo: lightbotModelo, historial: lightbotHistorial, nombre: lightbotGuardado.nombre, mensaje_inicial: lightbotGuardado.mensaje_inicial };
    try {
      const res = await fetch(`${apiUrl.base}/configLightbot`, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(snap),
      });
      if (!res.ok) throw new Error(`HTTP ${res.status}`);
      lightbotGuardado = snap;
      lightbotGuardadoFlash = true;
      if (lightbotFlashTimer) clearTimeout(lightbotFlashTimer);
      lightbotFlashTimer = setTimeout(() => { lightbotGuardadoFlash = false; }, 2500);
    } catch (err) {
      lightbotErrorGuardar = `No se pudo guardar: ${err.message}`;
    }
  }

  function lightbotIgualAlGuardado() {
    return lightbotContexto === lightbotGuardado.contexto
        && lightbotModelo === lightbotGuardado.modelo
        && lightbotHistorial === lightbotGuardado.historial;
  }

  // ContextLight config (defaults para embed) — persistidos en backend por ambiente
  const CONTEXTLIGHT_DEFAULTS_FALLBACK = { contexto: '' };
  let contextlightContexto = $state(CONTEXTLIGHT_DEFAULTS_FALLBACK.contexto);
  let contextlightGuardado = $state({ ...CONTEXTLIGHT_DEFAULTS_FALLBACK });
  let contextlightGuardadoFlash = $state(false);
  let contextlightFlashTimer = null;
  let contextlightCargando = $state(false);
  let contextlightErrorCargar = $state('');
  let contextlightErrorGuardar = $state('');

  async function cargarContextlightDefaults() {
    contextlightCargando = true;
    contextlightErrorCargar = '';
    try {
      const res = await fetch(`${apiUrl.base}/configContextlight`);
      if (res.status === 404) {
        contextlightGuardado = { ...CONTEXTLIGHT_DEFAULTS_FALLBACK };
        contextlightContexto = CONTEXTLIGHT_DEFAULTS_FALLBACK.contexto;
        return;
      }
      if (!res.ok) throw new Error(`HTTP ${res.status}`);
      const data = await res.json();
      const cfg = { contexto: data.contexto ?? '' };
      contextlightGuardado = cfg;
      contextlightContexto = cfg.contexto;
    } catch (err) {
      contextlightErrorCargar = `No se pudo cargar la config: ${err.message}`;
    } finally {
      contextlightCargando = false;
    }
  }

  async function guardarContextlightDefaults() {
    contextlightErrorGuardar = '';
    const snap = { contexto: contextlightContexto };
    try {
      const res = await fetch(`${apiUrl.base}/configContextlight`, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(snap),
      });
      if (!res.ok) throw new Error(`HTTP ${res.status}`);
      contextlightGuardado = snap;
      contextlightGuardadoFlash = true;
      if (contextlightFlashTimer) clearTimeout(contextlightFlashTimer);
      contextlightFlashTimer = setTimeout(() => { contextlightGuardadoFlash = false; }, 2500);
    } catch (err) {
      contextlightErrorGuardar = `No se pudo guardar: ${err.message}`;
    }
  }

  function contextlightIgualAlGuardado() {
    return contextlightContexto === contextlightGuardado.contexto;
  }

  // Cargar config al montar
  $effect(() => {
    cargarLightbotDefaults();
    cargarContextlightDefaults();
  });

  let vectorizacionContextos = $state([]);
  let cargandoVectorizacionContextos = $state(false);
  // true cuando el listado de bases ya llegó bien del API (false mientras carga o si falló):
  // distingue "no hay bases" de "todavía no sé".
  let vectorizacionContextosListo = $state(false);

  // Modelos de Embedding
  let modelosEmbedding = $state([]);
  let cargandoModelosEmbedding = $state(false);

  let errorVectorizacionContextos = $state('');
  const DEFAULT_EMBEDDING_MODEL = 'mxbai';
  const MODELOS_EMBEDDING_OPENAI = ['text-embedding-3-small', 'text-embedding-3-large'];

  // Mapeo manual de alias para modelos de embedding cuyo "primer fragmento"
  // colisionaría con otro (p. ej. snowflake-arctic-embed vs snowflake-arctic-embed2,
  // o text-embedding-3-small vs text-embedding-3-large).
  // Clave: nombre completo del modelo. Valor: alias corto a usar en el nombre del contexto.
  // Si un modelo no aparece aquí, se usa la regla por defecto (primera palabra antes de -/_/:/espacio).
  const MODELO_ALIAS_DEFAULT = {
    'text-embedding-3-small': 'openai3small',
    'text-embedding-3-large': 'openai3large',
    'snowflake-arctic-embed': 'snowflake',
    'snowflake-arctic-embed2': 'snowflake2',
    'snowflake-arctic-embed:latest': 'snowflake',
    'snowflake-arctic-embed2:latest': 'snowflake2',
  };

  const ALIAS_STORAGE_KEY = 'mide.modeloAlias';

  function cargarAliasGuardados() {
    try {
      const raw = localStorage.getItem(ALIAS_STORAGE_KEY);
      if (!raw) return { ...MODELO_ALIAS_DEFAULT };
      const parsed = JSON.parse(raw);
      return { ...MODELO_ALIAS_DEFAULT, ...parsed };
    } catch {
      return { ...MODELO_ALIAS_DEFAULT };
    }
  }

  let MODELO_ALIAS = $state(cargarAliasGuardados());

  function guardarAlias() {
    try {
      localStorage.setItem(ALIAS_STORAGE_KEY, JSON.stringify(MODELO_ALIAS));
    } catch {}
  }

  // Devuelve el alias corto para un modelo dado.
  function aliasModeloEmbedding(modelo) {
    if (!modelo) return '';
    const limpio = modelo.trim();
    const manual = MODELO_ALIAS[limpio];
    if (manual && manual.trim()) return manual.trim();
    // Fallback: primera palabra antes de -/_/:/espacio
    return limpio.split(/[-:_\s]/)[0].toLowerCase();
  }

  let nuevoContextoNombre = $state('');
  let nuevoContextoEmbedding = $state('');
  let nuevoContextoChunkSize = $state('1500');

  // Nombre auto-generado: mide-<alias_modelo>-<chunk>-<n>
  // donde <n> es el siguiente número disponible (1 si no existe ninguno con ese prefijo)
  const nombreContextoGenerado = $derived.by(() => {
    const alias = aliasModeloEmbedding(nuevoContextoEmbedding);
    const chunk = nuevoContextoChunkSize || '1500';
    if (!alias) return 'mide--1500-1';
    const prefix = `mide-${alias}-${chunk}-`;
    // Mira tanto la lista del chat (contextos) como la del admin (vectorizacionContextos)
    const nombres = [
      ...contextos,
      ...vectorizacionContextos.map(c => c.nombre),
    ];
    const numeros = nombres
      .filter(n => typeof n === 'string' && n.startsWith(prefix))
      .map(n => parseInt(n.slice(prefix.length), 10))
      .filter(n => !isNaN(n) && n >= 1);
    const next = numeros.length === 0 ? 1 : Math.max(...numeros) + 1;
    return `${prefix}${next}`;
  });
  let cargandoCrearContexto = $state(false);
  let mensajeCrearContexto = $state('');
  let contextoABorrar = $state('');
  let mostrarConfirmacionBorrar = $state(false);
  let cargandoBorrarContexto = $state(false);
  let mensajeBorrarContexto = $state('');
  let vectorizacionDocumentos = $state([]);
  let cargandoVectorizacionDocumentos = $state(false);
  let documentoSeleccionadoParaBorrar = $state('');
  let contextoSeleccionadoParaDocumentos = $state('');
  let vinoDeEditarContexto = $state(false);
  let crearContextoAbierto = $state(false);
  let archivoParaIntegrar = $state(null);
  let cargandoIntegrarDocumento = $state(false);
  let progresoIntegrar = $state(0);
  let mensajeIntegrarDocumento = $state('');
  let cargandoBorrarDocumento = $state(false);
  let mensajeBorrarDocumento = $state('');
  let mostrarConfirmacionBorrarDocumento = $state(false);
  let integracionEnCurso = $state(null);
  let modelosDisponibles = $state([]);
  let cargandoModelos = $state(false);
  let errorModelos = $state('');
  let modeloSeleccionado = $state(null);
  let infoModeloSeleccionado = $state(null);
  let cargandoInfoModelo = $state(false);
  // Cache por ambiente para modelos de embedding
  let cacheModelosEmbedding = {};
  let chunkSugeridoPorModelo = {
    // Defaults estáticos para modelos de OpenAI (max tokens del modelo)
    'text-embedding-3-small': '8191',
    'text-embedding-3-large': '8191',
  };
  let estadoSalud = $state('checking'); // 'online', 'offline', 'checking'
  let ultimaVerificacion = $state(null);
  let timerVerificacion = null;
  let debounceInputHealth = null;

  function verificarSaludDesdeInput() {
    clearTimeout(debounceInputHealth);
    debounceInputHealth = setTimeout(verificarSalud, 500);
  }

  function reprogramarTimer() {
    clearInterval(timerVerificacion);
    const intervalo = estadoSalud === 'online' ? 60000 : 180000; // 1 min online, 3 min offline
    timerVerificacion = setInterval(verificarSalud, intervalo);
  }

  async function verificarSalud() {
    // No interferir con peticiones de chat activas
    if (isLoading) return;
    const estadoPrevio = estadoSalud;
    estadoSalud = 'checking';
    try {
      const controller = new AbortController();
      const timeout = setTimeout(() => controller.abort(), 5000);
      const res = await fetch(`${apiUrl.base}/health`, { signal: controller.signal });
      clearTimeout(timeout);
      if (!res.ok) throw new Error(`HTTP ${res.status}`);
      const data = await res.json();
      estadoSalud = data.status === 'ok' ? 'online' : 'offline';
      if (estadoSalud === 'online') {
        errorVectorizacionContextos = '';
        if (estadoPrevio === 'offline') {
          console.log('%c🔄 API regresó online — recargando contextos', 'color:#16a34a;font-weight:bold');
          cargarContextos();
        } else if (estadoPrevio === 'checking' && import.meta.env.PROD) {
          console.log(`%c✅ API online [${AMBIENTE_LABEL}] → ${apiUrl.real}`, 'color:#16a34a;font-weight:bold');
        }
      } else {
        console.warn(`%c⚠️ API respondió pero status != ok [${AMBIENTE_LABEL}] → ${apiUrl.real}`, 'color:#d97706;font-weight:bold', data);
      }
      ultimaVerificacion = new Date();
    } catch (err) {
      const wasOnline = estadoPrevio === 'online';
      estadoSalud = 'offline';
      ultimaVerificacion = new Date();
      const label = err.name === 'AbortError' ? 'Timeout (>5s)' : err.message;
      if (wasOnline) {
        console.error(
          `%c🔴 API caída [${AMBIENTE_LABEL}] → ${apiUrl.real}\n   Motivo: ${label}\n   Hora: ${new Date().toLocaleTimeString()}`,
          'color:#dc2626;font-weight:bold'
        );
      } else if (estadoPrevio === 'checking') {
        console.warn(
          `%c⚠️ API no disponible [${AMBIENTE_LABEL}] → ${apiUrl.real}\n   Motivo: ${label}`,
          'color:#d97706;font-weight:bold'
        );
      }
    }
    reprogramarTimer();
  }

  onMount(() => {
    verificarSalud(); // incluye reprogramarTimer() al terminar
    // La vista inicial es Administración: carga lo mismo que cargan sus botones al abrirla.
    cargarModelos();
    cargarModelosEmbedding();
    cargarContextosVectorizacion();
    return () => clearInterval(timerVerificacion);
  });

  async function cargarModelos() {
    cargandoModelos = true;
    modelosDisponibles = [];
    errorModelos = '';
    modeloSeleccionado = null;
    infoModeloSeleccionado = null;
    try {
      const controller = new AbortController();
      const timeout = setTimeout(() => controller.abort(), 10000);
      const res = await fetch(`${apiUrl.base}/listarModelos`, { signal: controller.signal });
      clearTimeout(timeout);
      if (!res.ok) throw new Error(`HTTP ${res.status}`);
      const data = await res.json();
      // Maneja array directo o {modelos: [...]}
      if (Array.isArray(data)) {
        modelosDisponibles = data;
      } else if (data.modelos && Array.isArray(data.modelos)) {
        modelosDisponibles = data.modelos;
      } else {
        modelosDisponibles = [];
      }
      console.log('%c🤖 Modelos cargados:', 'color:#0077ff;font-weight:bold', modelosDisponibles);
    } catch (err) {
      if (err.name === 'AbortError') {
        errorModelos = '⏳ La API no respondió (tiempo de espera agotado). Intenta recargar en unos momentos.';
        console.warn('%c⏳ Timeout al cargar modelos', 'color:orange;font-weight:bold');
      } else {
        errorModelos = `API ${AMBIENTE_LABEL.charAt(0).toUpperCase() + AMBIENTE_LABEL.slice(1)} offline`;
        console.error('%c❌ Error al cargar modelos', 'color:red;font-weight:bold', err);
      }
    } finally {
      cargandoModelos = false;
    }
  }

  function seleccionarModeloDefault(lista) {
    const match = lista.find(m => m.toLowerCase().includes(DEFAULT_EMBEDDING_MODEL.toLowerCase()));
    return match || lista[0];
  }

  function aplicarChunkSugerido(modelo) {
    if (modelo && chunkSugeridoPorModelo[modelo]) {
      nuevoContextoChunkSize = chunkSugeridoPorModelo[modelo];
    }
  }

  async function cargarInfoModelo(modelo) {
    cargandoInfoModelo = true;
    try {
      const controller = new AbortController();
      const timeout = setTimeout(() => controller.abort(), 10000);
      const res = await fetch(`${apiUrl.base}/infoModelo/${encodeURIComponent(modelo)}`, { signal: controller.signal });
      clearTimeout(timeout);
      if (!res.ok) throw new Error(`HTTP ${res.status}`);
      const data = await res.json();
      infoModeloSeleccionado = data;
      console.log('%c📋 Info modelo cargada:', 'color:#0077ff;font-weight:bold', data);
    } catch (err) {
      console.error('%c❌ Error al cargar info del modelo', 'color:red;font-weight:bold', err);
      infoModeloSeleccionado = null;
    } finally {
      cargandoInfoModelo = false;
    }
  }

  async function cargarContextos() {
    cargandoContextos = true;
    contextos = [];
    contextoSeleccionado = '';
    try {
      const controller = new AbortController();
      const timeout = setTimeout(() => controller.abort(), 10000);
      const res = await fetch(`${apiUrl.base}/listarContextos`, { signal: controller.signal });
      clearTimeout(timeout);
      if (!res.ok) throw new Error(`HTTP ${res.status}`);
      const data = await res.json();
      console.log('%c📂 Respuesta /listarContextos:', 'color:#c8102e;font-weight:bold', data);
      
      // Soportar múltiples formatos de respuesta
      let mapa = {};
      if (data['Contextos existentes para este chatbot']) {
        mapa = data['Contextos existentes para este chatbot'];
      } else if (Array.isArray(data)) {
        // Si devuelve un array directo de nombres
        contextos = data;
        contextoSeleccionado = contextos[0] ?? '';
        console.log('%c📂 Contextos cargados:', 'color:#c8102e;font-weight:bold', contextos);
        return;
      } else if (data.contextos && typeof data.contextos === 'object') {
        mapa = data.contextos;
      } else {
        // Último recurso: usar las keys del primer objeto que encuentre
        const firstObjKey = Object.keys(data).find(k => typeof data[k] === 'object' && data[k] !== null);
        if (firstObjKey) mapa = data[firstObjKey];
      }
      
      contextos = Array.isArray(mapa) ? mapa : Object.keys(mapa);
      contextoSeleccionado = contextos[0] ?? '';
      console.log('%c📂 Contextos cargados:', 'color:#c8102e;font-weight:bold', contextos);
    } catch (err) {
      if (err.name === 'AbortError') {
        console.warn('%c⏳ Timeout al cargar contextos — la API puede estar ocupada', 'color:orange;font-weight:bold');
      } else {
        console.error('%c❌ Error al cargar contextos', 'color:red;font-weight:bold', err);
      }
    } finally {
      cargandoContextos = false;
    }
  }

  async function cargarModelosEmbedding() {
    cargandoModelosEmbedding = true;
    modelosEmbedding = [];
    try {
      // Reuse cache for current environment if available
      if (cacheModelosEmbedding[AMBIENTE_LABEL]?.length) {
        modelosEmbedding = cacheModelosEmbedding[AMBIENTE_LABEL];
        if (modelosEmbedding.length > 0 && !nuevoContextoEmbedding) {
          const preferido = seleccionarModeloDefault(modelosEmbedding);
          nuevoContextoEmbedding = preferido;
          aplicarChunkSugerido(preferido);
        }
        return;
      }

      // 1. Listar todos los modelos
      const controller = new AbortController();
      const timeout = setTimeout(() => controller.abort(), 10000);
      const res = await fetch(`${apiUrl.base}/listarModelos`, { signal: controller.signal });
      clearTimeout(timeout);
      
      if (!res.ok) throw new Error(`HTTP ${res.status}`);
      const data = await res.json();
      
      // Parse response based on format
      let listaModelos = [];
      if (Array.isArray(data)) listaModelos = data;
      else if (data.modelos && Array.isArray(data.modelos)) listaModelos = data.modelos;

      // 2. Verificar cada modelo para ver si es de embedding
      const modelosConfirmados = [];

      // Validar cada modelo
      for (const modelo of listaModelos) {
        try {
          const c2 = new AbortController();
          const t2 = setTimeout(() => c2.abort(), 5000); // 5s por modelo
          const r2 = await fetch(`${apiUrl.base}/infoModelo/${encodeURIComponent(modelo)}`, { signal: c2.signal });
          clearTimeout(t2);
          
          if (r2.ok) {
            const info = await r2.json();

            // Preferir la bandera que ya entrega la API
            // Guardar chunk_size_sugerido si viene en la respuesta
            if (info.chunk_size_sugerido) {
              chunkSugeridoPorModelo[modelo] = String(info.chunk_size_sugerido);
            }

            const tipo = (info.tipo || '').toString().toLowerCase();
            if (tipo === 'embedding') {
              modelosConfirmados.push(modelo);
              continue;
            }

            // Fallback heurístico si la API no trae tipo
            let familiesStr = "";
            const details = info.details || {};
            if (Array.isArray(details.families)) familiesStr = details.families.join(" ").toLowerCase();
            else if (typeof details.family === "string") familiesStr = details.family.toLowerCase();
            
            const nombre = modelo.toLowerCase();

            if (nombre.includes('embed') || familiesStr.includes('bert')) {
              modelosConfirmados.push(modelo);
            }
          }
        } catch (e) {
          console.warn(`Error al verificar modelo ${modelo} para embeddings:`, e);
        }
      }
      // Combinar modelos de Ollama con los de OpenAI (evitando duplicados)
      const todosLosModelos = [
        ...modelosConfirmados,
        ...MODELOS_EMBEDDING_OPENAI.filter(m => !modelosConfirmados.includes(m))
      ];
      modelosEmbedding = todosLosModelos;
      cacheModelosEmbedding[AMBIENTE_LABEL] = modelosEmbedding;
      // Seleccionar por defecto uno si hay y no hay seleccion
      if (modelosEmbedding.length > 0 && !nuevoContextoEmbedding) {
        const preferido = seleccionarModeloDefault(modelosEmbedding);
        nuevoContextoEmbedding = preferido;
        aplicarChunkSugerido(preferido);
      }

      console.log('%c🧬 Modelos Embeddings detectados:', 'color:#d0f;font-weight:bold', modelosEmbedding);

    } catch (err) {
      console.error('Error al cargar modelos de embedding:', err);
      // Aunque falle la API, mostrar siempre los modelos de OpenAI
      if (modelosEmbedding.length === 0) {
        modelosEmbedding = [...MODELOS_EMBEDDING_OPENAI];
        if (!nuevoContextoEmbedding) {
          const preferido = seleccionarModeloDefault(modelosEmbedding);
          nuevoContextoEmbedding = preferido;
          aplicarChunkSugerido(preferido);
        }
      }
    } finally {
      cargandoModelosEmbedding = false;
    }
  }

  // Conteo de documentos por base — { nombreBase: número | 'cargando' | 'error' }
  let vectorizacionDocCounts = $state({});
  // Nombres de los documentos por base — { nombreBase: string[] }. Se llena con la
  // misma respuesta que da el conteo, para listar sin pedirle nada más a la API.
  let vectorizacionDocLists = $state({});
  // Base cuyos documentos se muestran en el modal de Administración › Bases (null = cerrado).
  let baseDocsAbierta = $state(null);
  // Formulario "Crear nueva base de conocimiento" (Administración › Bases): oculto hasta
  // que se pica el botón Crear del encabezado del listado.
  let crearBaseAbierta = $state(false);

  // Abre el documento original en una pestaña nueva (igual que el widget de Gestión).
  function verDocumentoDeBase(nombreBase, nombreDoc) {
    const url = `${apiUrl.base}/verDocumento?contexto=${encodeURIComponent(nombreBase)}&filename=${encodeURIComponent(nombreDoc)}`;
    window.open(url, '_blank', 'noopener');
  }

  // Trae los documentos de una base (conteo y nombres). Devuelve true si la lectura salió bien.
  // Con `silencioso` no pasa por el estado 'cargando' ni marca 'error': deja lo que había
  // mientras llega lo nuevo, para refrescar tras agregar o borrar sin que parpadee.
  async function cargarConteoDocumentos(nombreBase, { silencioso = false } = {}) {
    if (!silencioso) vectorizacionDocCounts[nombreBase] = 'cargando';
    try {
      const res = await fetch(`${apiUrl.base}/listarDocumentos?contexto=${encodeURIComponent(nombreBase)}`);
      if (!res.ok) {
        if (!silencioso) vectorizacionDocCounts[nombreBase] = 'error';
        return false;
      }
      const data = await res.json();
      const docs = Array.isArray(data.documentos) ? data.documentos : [];
      vectorizacionDocLists[nombreBase] = docs;
      vectorizacionDocCounts[nombreBase] = docs.length;
      return true;
    } catch {
      if (!silencioso) vectorizacionDocCounts[nombreBase] = 'error';
      return false;
    }
  }

  // ─── Documentos de una base (modal de Administración › Bases) ───────────────
  // Cada base administra sus propios documentos: aquí se ven, se agregan y se borran,
  // sea o no la base del chatbot.
  //
  // Cola de PDFs por integrar a docsColaBase: [{ id, archivo, estado, detalle }], con
  // estado 'espera' | 'subiendo' | 'ok' | 'duplicado' | 'error'.
  let docsCola = $state([]);
  let docsColaBase = $state('');
  let docsIntegrando = $state(false);
  let docsColaSeq = 0;
  // Documento que espera confirmación para borrarse (null = ninguno) y resultado del último borrado.
  let docABorrar = $state(null);
  let docsBorrando = $state(false);
  let docsMensaje = $state('');
  let inputDocs = $state(null);

  function abrirDocsDeBase(nombreBase) {
    // La cola es de una sola base: al abrir otra se descarta, salvo que siga integrando.
    if (!docsIntegrando && docsColaBase !== nombreBase) {
      docsCola = [];
      docsColaBase = '';
    }
    docsMensaje = '';
    baseDocsAbierta = nombreBase;
  }

  function cerrarDocsDeBase() {
    if (docsBorrando) return;
    docABorrar = null;
    baseDocsAbierta = null;
    // Si se cierra a media integración, la cola sigue y se vuelve a ver al reabrir esa base.
    if (!docsIntegrando) {
      docsCola = [];
      docsColaBase = '';
    }
  }

  function elegirDocsParaIntegrar(e) {
    const archivos = [...(e.target.files ?? [])];
    e.target.value = ''; // para poder volver a elegir el mismo archivo
    if (archivos.length === 0 || docsIntegrando || !baseDocsAbierta) return;
    // Lo elegido se suma a lo que sigue en espera; lo ya terminado sale de la lista.
    const enEspera = docsColaBase === baseDocsAbierta ? docsCola.filter(i => i.estado === 'espera') : [];
    const yaEnCola = new Set(enEspera.map(i => i.archivo.name));
    docsColaBase = baseDocsAbierta;
    docsCola = [
      ...enEspera,
      ...archivos.filter(a => !yaEnCola.has(a.name)).map(a => {
        // El API solo sabe leer PDF: lo demás se marca aquí, sin mandarlo.
        const esPdf = a.name.toLowerCase().endsWith('.pdf');
        return {
          id: ++docsColaSeq,
          archivo: a,
          estado: esPdf ? 'espera' : 'error',
          detalle: esPdf ? '' : 'Solo se pueden integrar archivos PDF.',
        };
      }),
    ];
  }

  function quitarDeColaDocs(id) {
    docsCola = docsCola.filter(i => i.id !== id);
  }

  // " (N docs)" para poner junto al nombre de una base: el conteo leído de la base —que se
  // refresca al agregar o borrar— y, mientras no llega, el que vino con el listado.
  function etiquetaDocsDeBase(ctx) {
    const leido = vectorizacionDocCounts[ctx.nombre];
    const n = typeof leido === 'number' ? leido : ctx.info.documentos;
    return typeof n === 'number' ? ` (${n} ${n === 1 ? 'doc' : 'docs'})` : '';
  }

  function tamanoArchivo(bytes) {
    return bytes >= 1024 * 1024
      ? `${(bytes / (1024 * 1024)).toFixed(1)} MB`
      : `${Math.max(1, Math.round(bytes / 1024))} KB`;
  }

  // Integra en la base, uno por uno, los PDFs en espera. Sigue aunque se cierre el modal.
  async function integrarColaDocs() {
    const base = docsColaBase;
    if (!base || docsIntegrando) return;
    docsIntegrando = true;
    docsMensaje = '';
    // Si el API contesta que la base ya no existe, lo que falta de la cola no se manda.
    let baseFalta = false;
    try {
      for (const item of docsCola) {
        if (item.estado !== 'espera') continue;
        if (baseFalta) {
          item.estado = 'error';
          item.detalle = 'No se envió: la base ya no existe.';
          continue;
        }
        item.estado = 'subiendo';
        try {
          const formData = new FormData();
          formData.append('documento', item.archivo);

          console.groupCollapsed(`%c📤 POST /integrarDocumento`, 'color:#0077ff;font-weight:bold;font-size:12px');
          console.log('URL enviada :', `${apiUrl.real}/integrarDocumento`);
          console.log('Base        :', base);
          console.log('Archivo     :', item.archivo.name);
          console.groupEnd();

          const res = await fetch(`${apiUrl.base}/integrarDocumento?contexto=${encodeURIComponent(base)}`, {
            method: 'POST',
            body: formData,
          });
          const texto = await res.text().catch(() => '');
          let data = null;
          try { data = JSON.parse(texto); } catch {}
          if (!res.ok) {
            const detalle = data?.detail
              ? (typeof data.detail === 'string' ? data.detail : JSON.stringify(data.detail))
              : (texto || '(sin detalles)');
            throw new Error(`HTTP ${res.status}: ${detalle}`);
          }
          // El API contesta 200 también cuando no integró nada —el PDF ya estaba (mismo
          // contenido) o la base no existe— y solo lo dice en el mensaje.
          const mensaje = typeof data?.mensaje === 'string' ? data.mensaje : '';
          if (mensaje.includes('No existe el contexto')) {
            baseFalta = true;
            throw new Error(mensaje);
          }
          item.estado = mensaje.includes('ya había sido integrado') ? 'duplicado' : 'ok';
          item.detalle = mensaje;
        } catch (err) {
          console.error('%c❌ Error al integrar documento', 'color:red;font-weight:bold', err);
          item.estado = 'error';
          item.detalle = err.message;
        }
        // Tras cada archivo se refresca la base, para que el listado crezca conforme avanza.
        // Si la base ya no existe no se relee: en el API, pedir los documentos de una base
        // que no existe la crea vacía.
        if (!baseFalta) await cargarConteoDocumentos(base, { silencioso: true });
      }
    } finally {
      docsIntegrando = false;
    }
  }

  // Borra de la base abierta el documento que está en confirmación.
  async function borrarDocDeBase() {
    const base = baseDocsAbierta;
    const doc = docABorrar;
    if (!base || !doc || docsBorrando) return;
    docsBorrando = true;
    docsMensaje = '';
    try {
      const payload = { filename: doc, contexto: base };

      console.groupCollapsed(`%c📤 DELETE /quitarDocumento`, 'color:#ff6b35;font-weight:bold;font-size:12px');
      console.log('URL enviada :', `${apiUrl.real}/quitarDocumento`);
      console.log('Payload     :', payload);
      console.groupEnd();

      const res = await fetch(`${apiUrl.base}/quitarDocumento`, {
        method: 'DELETE',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(payload),
      });
      if (!res.ok) {
        const texto = await res.text().catch(() => '');
        let detalle = texto || '(sin detalles)';
        try {
          const j = JSON.parse(texto);
          if (j.detail) detalle = typeof j.detail === 'string' ? j.detail : JSON.stringify(j.detail);
        } catch {}
        throw new Error(`HTTP ${res.status}: ${detalle}`);
      }
      // El API contesta "borrado" aunque no haya encontrado nada que borrar; lo que cuenta
      // es si el documento sigue en la base al volver a leerla.
      const releida = await cargarConteoDocumentos(base, { silencioso: true });
      if (!releida) {
        docsMensaje = `✅ El API contestó que borró "${doc}" (no se pudo releer la base para confirmarlo).`;
      } else if ((vectorizacionDocLists[base] ?? []).includes(doc)) {
        docsMensaje = `❌ El API contestó que borró "${doc}", pero sigue en la base.`;
      } else {
        docsMensaje = `✅ Documento "${doc}" borrado.`;
      }
    } catch (err) {
      console.error('%c❌ Error al borrar documento', 'color:red;font-weight:bold', err);
      docsMensaje = `❌ No se pudo borrar "${doc}": ${err.message}`;
    } finally {
      docsBorrando = false;
      docABorrar = null;
    }
  }

  async function cargarContextosVectorizacion() {
    cargandoVectorizacionContextos = true;
    // Solo carga modelos si no están en caché
    if (modelosEmbedding.length === 0) {
      cargarModelosEmbedding();
    }
    vectorizacionContextos = [];
    vectorizacionContextosListo = false;
    errorVectorizacionContextos = '';
    try {
      const controller = new AbortController();
      const timeout = setTimeout(() => controller.abort(), 10000);
      const res = await fetch(`${apiUrl.base}/listarContextos`, { signal: controller.signal });
      clearTimeout(timeout);
      if (!res.ok) throw new Error(`HTTP ${res.status}`);
      const data = await res.json();
      const mapa = data['Contextos existentes para este chatbot'] ?? {};
      vectorizacionContextos = Object.entries(mapa).map(([nombre, info]) => ({
        nombre,
        info: typeof info === 'object' && info !== null ? info : {},
        timestamp: new Date().toLocaleTimeString('es-MX', { hour: '2-digit', minute: '2-digit' })
      }));
      vectorizacionContextosListo = true;
      console.log('%c📂 Contextos Admin cargados:', 'color:#0077ff;font-weight:bold', $state.snapshot(vectorizacionContextos));

      // Cargar conteos de docs en paralelo (no bloquea)
      vectorizacionDocCounts = {};
      vectorizacionDocLists = {};
      vectorizacionContextos.forEach(c => cargarConteoDocumentos(c.nombre));
    } catch (err) {
      if (err.name === 'AbortError') {
        errorVectorizacionContextos = '⏳ La API no respondió (tiempo de espera agotado). Puede estar ocupada procesando un documento. Intenta recargar en unos momentos.';
        console.warn('%c⏳ Timeout al cargar contextos admin — la API puede estar ocupada', 'color:orange;font-weight:bold');
      } else {
        errorVectorizacionContextos = `API ${AMBIENTE_LABEL.charAt(0).toUpperCase() + AMBIENTE_LABEL.slice(1)} offline`;
        console.error('%c❌ Error al cargar contextos admin', 'color:red;font-weight:bold', err);
      }
    } finally {
      cargandoVectorizacionContextos = false;
    }
  }

  // Crea una base de conocimiento vacía (Administración › Bases › Crear). Solo crea la base:
  // no toca al chatbot, que se crea aparte y elige una base que ya exista.
  async function crearContexto() {
    if (!nombreContextoGenerado || !nuevoContextoEmbedding.trim()) {
      mensajeCrearContexto = '❌ Selecciona un modelo de embedding';
      return;
    }

    const chunkSizeNum = parseInt(nuevoContextoChunkSize, 10);
    if (isNaN(chunkSizeNum) || chunkSizeNum < 1) {
      mensajeCrearContexto = '❌ La medida del embedding debe ser un número válido mayor a 0';
      return;
    }

    cargandoCrearContexto = true;
    mensajeCrearContexto = '';
    // El nombre generado cambia en cuanto se recarga el listado; este es el que se pide crear.
    const nombreCreado = nombreContextoGenerado;

    try {
      const nombre = encodeURIComponent(nombreCreado);
      const modelo = encodeURIComponent(nuevoContextoEmbedding.trim());
      const chunk = encodeURIComponent(chunkSizeNum);
      const url = `${apiUrl.base}/crearContexto?nombre_contexto=${nombre}&embedding_model=${modelo}&chunk_size=${chunk}`;

      console.groupCollapsed(`%c📤 POST /crearContexto`, 'color:#0077ff;font-weight:bold;font-size:12px');
      console.log('URL enviada :', `${apiUrl.real}/crearContexto`);
      console.log('Query params:', { nombre_contexto: nombre, embedding_model: modelo, chunk_size: chunk });
      console.groupEnd();

      const res = await fetch(url, {
        method: 'POST'
      });

      if (!res.ok) {
        const errorText = await res.text().catch(() => '(sin detalles)');
        let friendlyMessage = errorText;
        try {
           const jsonError = JSON.parse(errorText);
           // Handle FastAPI detail format (string or array/object)
           if (jsonError.detail) {
             friendlyMessage = typeof jsonError.detail === 'string' 
               ? jsonError.detail 
               : JSON.stringify(jsonError.detail);
           } else {
             friendlyMessage = jsonError.message || jsonError.error || friendlyMessage;
           }
        } catch (e) {}

        if (res.status === 400) {
             throw new Error(friendlyMessage); 
        }
        throw new Error(`HTTP ${res.status}: ${friendlyMessage}`);
      }

      const data = await res.json();

      console.groupCollapsed(`%c📥 Respuesta /crearContexto`, 'color:#16a34a;font-weight:bold;font-size:12px');
      console.log('Status      :', res.status);
      console.log('Respuesta   :', data);
      console.groupEnd();

      // El API contesta 200 también cuando falla ({ error }) y cuando la base ya existía
      // ({ Mensaje: "… ya existe." }), así que el status no basta para saber si se creó.
      if (data?.error) throw new Error(data.error);
      if (typeof data?.Mensaje === 'string' && data.Mensaje.includes('ya existe')) {
        throw new Error(`La base "${nombreCreado}" ya existe. Recarga el listado e intenta de nuevo.`);
      }

      mensajeCrearContexto = `✅ Base "${nombreCreado}" creada. Agrégale documentos desde el listado, con su botón de docs.`;
      nuevoContextoNombre = '';

      // El formulario conserva el embedding y la medida. Se recarga el listado antes de soltar
      // el botón, para que el "Nombre que se generará" ya sea el del siguiente número.
      await cargarContextosVectorizacion();

    } catch (err) {
      console.error('%c❌ Error al crear contexto', 'color:red;font-weight:bold', err);
      mensajeCrearContexto = `❌ ${err.message}`;
    } finally {
      cargandoCrearContexto = false;
    }
  }

  // Deja al chatbot del ambiente con esta base, más el modelo LLM y el historial elegidos, y
  // pone la misma base en el Admin: el widget de documentos administra la base del chatbot.
  // Lanza Error si alguno de los dos POST falla.
  async function asignarBaseAlChatbot(nombreContexto) {
    // Nombre y mensaje inicial vacíos se guardan como los textos por defecto.
    const snap = {
      contexto: nombreContexto,
      modelo: lightbotModelo,
      historial: lightbotHistorial,
      nombre: lightbotNombre.trim() || CHATBOT_NOMBRE_DEFAULT,
      mensaje_inicial: lightbotMensajeInicial.trim() || CHATBOT_SALUDO_DEFAULT,
    };

    console.groupCollapsed('%c✨ Asignar al Chatbot', 'color:#a855f7;font-weight:bold');
    console.log('URL:', `${apiUrl.real}/configLightbot`);
    console.log('Body:', snap);
    console.groupEnd();

    const resCfg = await fetch(`${apiUrl.base}/configLightbot`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(snap),
    });
    if (!resCfg.ok) {
      throw new Error(`No se pudo asignar al Chatbot: HTTP ${resCfg.status}`);
    }
    // El chatbot ya quedó guardado aunque falle el paso del Admin: se refleja desde ahora.
    lightbotGuardado = snap;
    lightbotContexto = nombreContexto;
    lightbotNombre = snap.nombre;
    lightbotMensajeInicial = snap.mensaje_inicial;

    const snapAdmin = { contexto: nombreContexto };

    console.groupCollapsed('%c✨ Asignar al Admin', 'color:#a855f7;font-weight:bold');
    console.log('URL:', `${apiUrl.real}/configContextlight`);
    console.log('Body:', snapAdmin);
    console.groupEnd();

    const resAdmin = await fetch(`${apiUrl.base}/configContextlight`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(snapAdmin),
    });
    if (!resAdmin.ok) {
      throw new Error(`Asignado al Chatbot pero no se pudo asignar al Admin: HTTP ${resAdmin.status}`);
    }
    contextlightGuardado = snapAdmin;
    contextlightContexto = nombreContexto;
  }

  // ─── Chatbot: se crea y se edita aparte de la base (Administración › Chatbot) ──
  // Un mismo formulario sirve para las dos cosas y sus campos son lightbotContexto /
  // lightbotModelo / lightbotHistorial: en modo 'crear' arranca en blanco (chatbot nuevo, que
  // reemplaza al que haya) y en modo 'editar' arranca con lo que el chatbot tiene guardado.
  let formChatbotAbierto = $state(false);
  let chatbotModo = $state('crear');
  let chatbotCargando = $state(false);
  let chatbotMensaje = $state('');
  let chatbotError = $state('');

  // Se está editando el chatbot que ya existe.
  const editandoChatbot = $derived(chatbotModo === 'editar' && !!lightbotGuardado.contexto);

  function ponerFormChatbot({ contexto, modelo, historial, nombre, mensaje_inicial }) {
    lightbotContexto = contexto;
    lightbotNombre = nombre ?? CHATBOT_NOMBRE_DEFAULT;
    lightbotMensajeInicial = mensaje_inicial ?? CHATBOT_SALUDO_DEFAULT;
    lightbotModelo = modelo;
    lightbotHistorial = historial;
    chatbotMensaje = '';
    chatbotError = '';
  }

  // Botón "Crear": abre el formulario en blanco, o lo cierra si ya estaba abierto en crear.
  function alternarCrearChatbot() {
    if (formChatbotAbierto && !editandoChatbot) { cerrarFormChatbot(); return; }
    chatbotModo = 'crear';
    ponerFormChatbot(LIGHTBOT_DEFAULTS_FALLBACK);
    formChatbotAbierto = true;
  }

  // Botón "Editar" del chatbot: abre el formulario con lo guardado, o lo cierra si ya lo editaba.
  function alternarEditarChatbot() {
    if (formChatbotAbierto && editandoChatbot) { cerrarFormChatbot(); return; }
    chatbotModo = 'editar';
    ponerFormChatbot(lightbotGuardado);
    formChatbotAbierto = true;
  }

  // Cerrar descarta lo que no se guardó: los campos vuelven a lo que tiene el chatbot.
  function cerrarFormChatbot() {
    formChatbotAbierto = false;
    chatbotModo = 'crear';
    ponerFormChatbot(lightbotGuardado);
  }

  // Base elegida en el formulario, con los datos que da el listado (null si no existe).
  const chatbotBaseElegida = $derived(vectorizacionContextos.find(c => c.nombre === lightbotContexto) ?? null);

  // El chatbot guardado apunta a una base que ya no está en el listado (la borraron).
  const baseDelChatbotFalta = $derived(
    !!lightbotGuardado.contexto
      && vectorizacionContextosListo
      && !vectorizacionContextos.some(c => c.nombre === lightbotGuardado.contexto)
  );

  // Guarda el chatbot del ambiente con lo que trae el formulario, sobre una base que ya existe
  // (no crea bases). El API guarda un solo chatbot por ambiente: crear reemplaza al que
  // hubiera y editar cambia el que hay; para el API es la misma escritura.
  async function guardarChatbot() {
    chatbotMensaje = '';
    chatbotError = '';
    if (!chatbotBaseElegida) {
      chatbotError = '❌ Selecciona una base de conocimiento';
      return;
    }
    if (!lightbotModelo) {
      chatbotError = '❌ Selecciona un modelo LLM';
      return;
    }

    chatbotCargando = true;
    const editando = editandoChatbot;
    const base = chatbotBaseElegida.nombre;
    const modelo = lightbotModelo;
    try {
      await asignarBaseAlChatbot(base);
      chatbotMensaje = editando
        ? `✅ Chatbot actualizado: base "${base}" y modelo ${modelo}.`
        : `✅ Chatbot creado con la base "${base}" y el modelo ${modelo}.`;
    } catch (err) {
      console.error(`%c❌ Error al ${editando ? 'actualizar' : 'crear'} chatbot`, 'color:red;font-weight:bold', err);
      chatbotError = `❌ ${err.message}`;
    } finally {
      chatbotCargando = false;
    }
  }

  // ─── Receta: crear base + asignar como default del Chatbot en una sola operación ──
  // Es lo que corre "Carga .config" (los formularios de Crear ya van por separado).
  let recetaCargando = $state(false);
  let recetaMensaje = $state('');
  let recetaError = $state('');

  // Si nombreOverride viene definido, salta el paso de crear base y solo reasigna al
  // Chatbot/Admin a esa base existente. Si es null, hace el flujo completo (crear + asignar).
  async function ejecutarReceta(nombreOverride = null) {
    if (!nuevoContextoEmbedding.trim()) {
      recetaError = '❌ Selecciona un modelo de embedding';
      return;
    }
    const chunkSizeNum = parseInt(nuevoContextoChunkSize, 10);
    if (isNaN(chunkSizeNum) || chunkSizeNum < 1) {
      recetaError = '❌ La medida del embedding debe ser un número válido mayor a 0';
      return;
    }
    if (!lightbotModelo) {
      recetaError = '❌ Selecciona un modelo LLM';
      return;
    }

    recetaCargando = true;
    recetaError = '';
    recetaMensaje = '';

    const reusandoExistente = !!nombreOverride;
    const nombreContexto = nombreOverride || nombreContextoGenerado;

    try {
      if (!reusandoExistente) {
        // Paso 1: Crear la base de conocimiento (solo si no estamos reusando)
        const nombre = encodeURIComponent(nombreContexto);
        const modeloEmb = encodeURIComponent(nuevoContextoEmbedding.trim());
        const chunk = encodeURIComponent(chunkSizeNum);
        const urlCrear = `${apiUrl.base}/crearContexto?nombre_contexto=${nombre}&embedding_model=${modeloEmb}&chunk_size=${chunk}`;

        console.groupCollapsed('%c✨ Receta — paso 1/3: crear base', 'color:#a855f7;font-weight:bold');
        console.log('URL:', `${apiUrl.real}/crearContexto`);
        console.log('Params:', { nombre_contexto: nombreContexto, embedding_model: modeloEmb, chunk_size: chunkSizeNum });
        console.groupEnd();

        const resCrear = await fetch(urlCrear, { method: 'POST' });
        if (!resCrear.ok) {
          const txt = await resCrear.text().catch(() => '(sin detalles)');
          let detail = txt;
          try {
            const j = JSON.parse(txt);
            detail = typeof j.detail === 'string' ? j.detail : (j.detail ? JSON.stringify(j.detail) : detail);
          } catch (_) {}
          throw new Error(`No se pudo crear la base: ${detail}`);
        }
        // El API también contesta 200 con { error } cuando no pudo crearla: sin esto la
        // receta seguiría y dejaría al chatbot apuntando a una base que no existe.
        const dataCrear = await resCrear.json().catch(() => null);
        if (dataCrear?.error) {
          throw new Error(`No se pudo crear la base: ${dataCrear.error}`);
        }
      } else {
        console.groupCollapsed(`%c♻ Receta — reusando base existente "${nombreContexto}"`, 'color:#16a34a;font-weight:bold');
        console.log('Saltando /crearContexto. Solo se asignará al Chatbot y al Admin.');
        console.groupEnd();
      }

      // Asignar como default del Chatbot y del Admin
      await asignarBaseAlChatbot(nombreContexto);
      recetaMensaje = reusandoExistente
        ? `♻ Reusando base existente "${nombreContexto}" — documentos preservados. Asignada al Chatbot y al Admin.`
        : `✅ Listo: "${nombreContexto}" creada y asignada al Chatbot y al Admin.`;

      setTimeout(() => {
        cargarContextosVectorizacion();
        cargarLightbotDefaults();
        cargarContextlightDefaults();
      }, 800);
    } catch (err) {
      console.error('%c❌ Error en receta', 'color:red;font-weight:bold', err);
      recetaError = `❌ ${err.message}`;
    } finally {
      recetaCargando = false;
    }
  }

  // Guardar: descarga un archivo JSON con la receta actual del formulario.
  // El archivo se puede cargar después desde Administración › Cargar Receta.
  // Descarga el .config del chatbot que está en el formulario (Administración › Chatbot › Guardar):
  // el modelo LLM y el historial, más el embedding y la medida de la base elegida, que es
  // con lo que "Carga .config" vuelve a armar la base en otro ambiente.
  function guardarReceta() {
    chatbotMensaje = '';
    chatbotError = '';
    if (!chatbotBaseElegida) {
      chatbotError = '❌ Selecciona una base de conocimiento';
      return;
    }
    if (!lightbotModelo) {
      chatbotError = '❌ Selecciona un modelo LLM';
      return;
    }
    const { nombre, info } = chatbotBaseElegida;
    const chunk = parseInt(info.chunk_size, 10);
    if (!info.embedding_model || isNaN(chunk)) {
      chatbotError = `❌ El API no informó el embedding de la base "${nombre}", así que no se puede guardar su configuración.`;
      return;
    }

    const receta = {
      version: 1,
      tipo: 'mide-receta',
      nombre,
      embedding_model: info.embedding_model,
      chunk_size: chunk,
      modelo_llm: lightbotModelo,
      historial: lightbotHistorial,
      nombre_chatbot: lightbotNombre.trim() || CHATBOT_NOMBRE_DEFAULT,
      mensaje_inicial: lightbotMensajeInicial.trim() || CHATBOT_SALUDO_DEFAULT,
      generado: new Date().toISOString(),
    };

    try {
      const blob = new Blob([JSON.stringify(receta, null, 2)], { type: 'application/json' });
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = `chatbot-${nombre}.json`;
      document.body.appendChild(a);
      a.click();
      document.body.removeChild(a);
      URL.revokeObjectURL(url);
      chatbotMensaje = `✅ Configuración descargada: chatbot-${nombre}.json`;
    } catch (err) {
      chatbotError = `❌ No se pudo guardar la configuración: ${err.message}`;
    }
  }

  // ─── Cargar Receta: lee un JSON y pre-llena el formulario de Receta ───
  let cargarRecetaError = $state('');
  let cargarRecetaMensaje = $state('');
  let recetaPendiente = $state(null); // { nombre, advertencias: [] } cuando hay validaciones que confirmar
  let recetaCargadaInfo = $state(null); // { nombre, embedding_model, chunk_size, modelo_llm, historial, generado } después de cargar

  // Verifica que la receta sea ejecutable en el ambiente actual:
  //  · que los modelos (embedding y LLM) estén disponibles
  //  · que el nombre de la base de conocimiento no exista ya
  // Devuelve un array de advertencias (vacío si todo OK).
  async function validarRecetaModelos(data) {
    const advertencias = [];

    // 1) Validar modelos
    try {
      const res = await fetch(`${apiUrl.base}/listarModelos`);
      if (!res.ok) {
        advertencias.push('No se pudo consultar la lista de modelos del API para validar.');
      } else {
        const json = await res.json();
        let lista = [];
        if (Array.isArray(json)) lista = json;
        else if (json.modelos && Array.isArray(json.modelos)) lista = json.modelos;

        const embed = data.embedding_model;
        const llm = data.modelo_llm;

        const embedEnOllama = lista.includes(embed);
        const embedEnOpenAI = MODELOS_EMBEDDING_OPENAI.includes(embed);
        if (!embedEnOllama && !embedEnOpenAI) {
          advertencias.push(`El modelo de embedding "${embed}" no está disponible en este ambiente (ni en Ollama ni en OpenAI).`);
        }

        const llmEnOllama = lista.includes(llm);
        const llmEnOpenAI = MODELOS_OPENAI.includes(llm);
        if (!llmEnOllama && !llmEnOpenAI) {
          advertencias.push(`El modelo LLM "${llm}" no está disponible en este ambiente (ni en Ollama ni en OpenAI).`);
        }
      }
    } catch (err) {
      advertencias.push(`No se pudo validar los modelos contra el API: ${err.message}`);
    }

    // 2) Validar que la base de conocimiento no exista ya
    try {
      const nombre = nombreContextoGenerado || data.nombre;
      if (nombre) {
        const res = await fetch(`${apiUrl.base}/listarContextos`);
        if (!res.ok) {
          advertencias.push('No se pudo consultar la lista de bases de conocimiento para validar.');
        } else {
          const json = await res.json();
          let nombres = [];
          if (json['Contextos existentes para este chatbot']) {
            nombres = Object.keys(json['Contextos existentes para este chatbot']);
          } else if (Array.isArray(json)) {
            nombres = json;
          } else if (json.contextos && typeof json.contextos === 'object') {
            nombres = Array.isArray(json.contextos) ? json.contextos : Object.keys(json.contextos);
          }
          if (nombres.includes(nombre)) {
            advertencias.push(`La base de conocimiento "${nombre}" ya existe en este ambiente. Crearla otra vez fallará.`);
          }
        }
      }
    } catch (err) {
      advertencias.push(`No se pudo validar la base de conocimiento contra el API: ${err.message}`);
    }

    return advertencias;
  }

  // Busca si hay una base existente con el mismo prefijo (mide-<alias>-<chunk>-).
  // Si hay → devuelve la del número más alto (la más reciente).
  // Si no hay → devuelve null y se debe crear una nueva.
  function buscarBaseExistenteParaReusar() {
    const alias = aliasModeloEmbedding(nuevoContextoEmbedding);
    const chunk = nuevoContextoChunkSize || '1500';
    if (!alias) return null;
    const prefix = `mide-${alias}-${chunk}-`;
    const nombres = [
      ...contextos,
      ...vectorizacionContextos.map(c => c.nombre),
    ];
    const matching = nombres
      .filter(n => typeof n === 'string' && n.startsWith(prefix))
      .map(n => ({ nombre: n, num: parseInt(n.slice(prefix.length), 10) }))
      .filter(x => !isNaN(x.num) && x.num >= 1)
      .sort((a, b) => b.num - a.num);
    return matching.length > 0 ? matching[0].nombre : null;
  }

  // Ejecuta ejecutarReceta() y refleja su resultado en el panel de Cargar Receta.
  // Si existe una base con el mismo prefijo, la reusa (preserva documentos).
  async function ejecutarYReflejar() {
    cargarRecetaMensaje = '⟳ Buscando bases existentes...';
    cargarRecetaError = '';
    // Refrescar la lista para asegurar que tenemos data fresca
    await cargarContextosVectorizacion();
    const reusable = buscarBaseExistenteParaReusar();
    cargarRecetaMensaje = reusable
      ? `⟳ Reusando base existente "${reusable}"...`
      : '⟳ Creando base nueva...';
    await ejecutarReceta(reusable);
    if (recetaError) {
      cargarRecetaError = recetaError;
      cargarRecetaMensaje = '';
    } else if (recetaMensaje) {
      cargarRecetaMensaje = recetaMensaje;
      cargarRecetaError = '';
    }
  }

  function cargarRecetaDesdeArchivo(file) {
    cargarRecetaError = '';
    cargarRecetaMensaje = '';
    recetaPendiente = null;
    recetaCargadaInfo = null;
    if (!file) {
      cargarRecetaError = '❌ Selecciona un archivo de configuración';
      return;
    }
    const reader = new FileReader();
    reader.onload = async (e) => {
      try {
        const texto = String(e.target?.result ?? '');
        const data = JSON.parse(texto);
        if (data?.tipo !== 'mide-receta') {
          cargarRecetaError = '❌ El archivo no parece una configuración válida.';
          return;
        }
        // Pre-llenar formulario
        nuevoContextoEmbedding = data.embedding_model ?? '';
        nuevoContextoChunkSize = String(data.chunk_size ?? '1500');
        lightbotModelo = data.modelo_llm ?? 'mistral';
        lightbotHistorial = typeof data.historial === 'number' ? data.historial : 3;
        // Los .config anteriores no traen nombre ni mensaje inicial: van los de por defecto.
        lightbotNombre = typeof data.nombre_chatbot === 'string' && data.nombre_chatbot.trim() ? data.nombre_chatbot : CHATBOT_NOMBRE_DEFAULT;
        lightbotMensajeInicial = typeof data.mensaje_inicial === 'string' && data.mensaje_inicial.trim() ? data.mensaje_inicial : CHATBOT_SALUDO_DEFAULT;

        // Guardar params cargados para mostrarlos en pantalla
        recetaCargadaInfo = {
          nombre: data.nombre ?? 'sin nombre',
          embedding_model: data.embedding_model ?? '—',
          chunk_size: data.chunk_size ?? '—',
          modelo_llm: data.modelo_llm ?? '—',
          historial: typeof data.historial === 'number' ? data.historial : '—',
          generado: data.generado ?? null,
        };

        cargarRecetaMensaje = `⟳ Configuración "${data.nombre ?? 'sin nombre'}" cargada. Verificando modelos...`;

        const advertencias = await validarRecetaModelos(data);
        if (advertencias.length > 0) {
          recetaPendiente = { nombre: data.nombre ?? 'sin nombre', advertencias };
          cargarRecetaMensaje = '';
          return;
        }

        await ejecutarYReflejar();
      } catch (err) {
        cargarRecetaError = `❌ No se pudo leer la configuración: ${err.message}`;
      }
    };
    reader.onerror = () => {
      cargarRecetaError = '❌ No se pudo leer el archivo.';
    };
    reader.readAsText(file);
  }

  async function forzarEjecutarReceta() {
    recetaPendiente = null;
    await ejecutarYReflejar();
  }

  function cancelarRecetaPendiente() {
    recetaPendiente = null;
    cargarRecetaMensaje = '';
    cargarRecetaError = '';
  }

  async function borrarContextoConfirmado() {
    if (!contextoABorrar.trim()) {
      mensajeBorrarContexto = '❌ Selecciona una base de conocimiento para borrar';
      return;
    }

    cargandoBorrarContexto = true;
    mensajeBorrarContexto = '';

    try {
      const nombreContexto = contextoABorrar.trim();
      console.groupCollapsed(`%c📤 DELETE /borrarContexto`, 'color:#ff6b35;font-weight:bold;font-size:12px');
      console.log('URL enviada :', `${apiUrl.real}/borrarContexto?contexto=${encodeURIComponent(nombreContexto)}`);
      console.log('Query param :', { contexto: nombreContexto });
      console.groupEnd();

      const res = await fetch(`${apiUrl.base}/borrarContexto?contexto=${encodeURIComponent(nombreContexto)}`, {
        method: 'DELETE'
      });

      if (!res.ok) {
        const errorBody = await res.text().catch(() => '(sin detalles)');
        throw new Error(`HTTP ${res.status}: ${errorBody}`);
      }

      const data = await res.json();

      console.groupCollapsed(`%c📥 Respuesta /borrarContexto`, 'color:#16a34a;font-weight:bold;font-size:12px');
      console.log('Status      :', res.status);
      console.log('Respuesta   :', data);
      console.groupEnd();

      mensajeBorrarContexto = `✅ ${data.Mensaje ?? `Base de Conocimiento "${contextoABorrar}" borrada exitosamente`}`;
      contextoABorrar = '';
      mostrarConfirmacionBorrar = false;

      // Recarga la lista después de 1 segundo
      setTimeout(() => {
        cargarContextosVectorizacion();
      }, 1000);

    } catch (err) {
      console.error('%c❌ Error al borrar contexto', 'color:red;font-weight:bold', err);
      mensajeBorrarContexto = `❌ Error: ${err.message}`;
    } finally {
      cargandoBorrarContexto = false;
    }
  }

  async function cargarDocumentosVectorizacion(contexto) {
    if (!contexto.trim()) {
      mensajeIntegrarDocumento = '❌ Selecciona una base de conocimiento primero';
      return;
    }

    cargandoVectorizacionDocumentos = true;
    vectorizacionDocumentos = [];

    try {
      const res = await fetch(`${apiUrl.base}/listarDocumentos?contexto=${encodeURIComponent(contexto)}`);
      if (!res.ok) throw new Error(`HTTP ${res.status}`);
      const data = await res.json();
      // La API devuelve { contexto, documentos: [...], conteo }
      vectorizacionDocumentos = Array.isArray(data.documentos) ? data.documentos : [];
      console.log('%c📄 Documentos cargados:', 'color:#0077ff;font-weight:bold', vectorizacionDocumentos);
    } catch (err) {
      console.error('%c❌ Error al cargar documentos', 'color:red;font-weight:bold', err);
    } finally {
      cargandoVectorizacionDocumentos = false;
    }
  }

  async function integrarDocumento() {
    if (!contextoSeleccionadoParaDocumentos.trim()) {
      mensajeIntegrarDocumento = '❌ Selecciona una base de conocimiento';
      return;
    }
    if (!archivoParaIntegrar) {
      mensajeIntegrarDocumento = '❌ Selecciona un archivo';
      return;
    }

    cargandoIntegrarDocumento = true;
    progresoIntegrar = 0;
    mensajeIntegrarDocumento = '';

    // Guardar en localStorage que hay una integración en curso
    const infoIntegracion = {
      archivo: archivoParaIntegrar.name,
      contexto: contextoSeleccionadoParaDocumentos,
      inicio: new Date().toISOString()
    };
    localStorage.setItem('mide_integracion_pendiente', JSON.stringify(infoIntegracion));
    integracionEnCurso = infoIntegracion;

    try {
      const formData = new FormData();
      formData.append('documento', archivoParaIntegrar);

      const fetchUrl = `${apiUrl.base}/integrarDocumento?contexto=${encodeURIComponent(contextoSeleccionadoParaDocumentos)}`;

      console.groupCollapsed(`%c📤 POST /integrarDocumento`, 'color:#0077ff;font-weight:bold;font-size:12px');
      console.log('URL enviada :', `${apiUrl.real}/integrarDocumento`);
      console.log('Contexto   :', contextoSeleccionadoParaDocumentos);
      console.log('Archivo    :', archivoParaIntegrar.name);
      console.groupEnd();

      const nombreArchivo = archivoParaIntegrar.name;

      await new Promise((resolve, reject) => {
        const xhr = new XMLHttpRequest();
        xhr.open('POST', fetchUrl);

        xhr.upload.onprogress = (e) => {
          if (e.lengthComputable) {
            progresoIntegrar = Math.round((e.loaded / e.total) * 100);
          }
        };

        xhr.onload = () => {
          if (xhr.status >= 200 && xhr.status < 300) {
            progresoIntegrar = 100;
            try {
              const data = JSON.parse(xhr.responseText);
              console.groupCollapsed(`%c📥 Respuesta /integrarDocumento`, 'color:#16a34a;font-weight:bold;font-size:12px');
              console.log('Status      :', xhr.status);
              console.log('Respuesta   :', data);
              console.groupEnd();
            } catch (_) {}
            resolve();
          } else {
            reject(new Error(`HTTP ${xhr.status}: ${xhr.responseText || '(sin detalles)'}`))
          }
        };

        xhr.onerror = () => reject(new Error('Error de red al enviar el archivo'));
        xhr.send(formData);
      });

      mensajeIntegrarDocumento = `✅ Documento "${nombreArchivo}" integrado exitosamente`;
      archivoParaIntegrar = null;
      localStorage.removeItem('mide_integracion_pendiente');
      integracionEnCurso = null;

      // Recarga la lista después de 1 segundo
      setTimeout(() => {
        cargarDocumentosVectorizacion(contextoSeleccionadoParaDocumentos);
      }, 1000);

    } catch (err) {
      console.error('%c❌ Error al integrar documento', 'color:red;font-weight:bold', err);
      mensajeIntegrarDocumento = `❌ Error: ${err.message}`;
    } finally {
      cargandoIntegrarDocumento = false;
      localStorage.removeItem('mide_integracion_pendiente');
      integracionEnCurso = null;
    }
  }

  async function borrarDocumentoConfirmado() {
    if (!documentoSeleccionadoParaBorrar.trim()) {
      mensajeBorrarDocumento = '❌ Selecciona un documento para borrar';
      return;
    }

    cargandoBorrarDocumento = true;
    mensajeBorrarDocumento = '';

    try {
      const payload = {
        filename: documentoSeleccionadoParaBorrar.trim(),
        contexto: contextoSeleccionadoParaDocumentos.trim()
      };

      console.groupCollapsed(`%c📤 DELETE /quitarDocumento`, 'color:#ff6b35;font-weight:bold;font-size:12px');
      console.log('URL enviada :', `${apiUrl.real}/quitarDocumento`);
      console.log('Payload     :', payload);
      console.groupEnd();

      const res = await fetch(`${apiUrl.base}/quitarDocumento`, {
        method: 'DELETE',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(payload),
      });

      if (!res.ok) {
        const errorBody = await res.text().catch(() => '(sin detalles)');
        throw new Error(`HTTP ${res.status}: ${errorBody}`);
      }

      const data = await res.json();

      console.groupCollapsed(`%c📥 Respuesta /quitarDocumento`, 'color:#16a34a;font-weight:bold;font-size:12px');
      console.log('Status      :', res.status);
      console.log('Respuesta   :', data);
      console.groupEnd();

      mensajeBorrarDocumento = `✅ Documento "${documentoSeleccionadoParaBorrar}" borrado exitosamente`;
      documentoSeleccionadoParaBorrar = '';
      mostrarConfirmacionBorrarDocumento = false;

      // Recarga la lista después de 1 segundo
      setTimeout(() => {
        cargarDocumentosVectorizacion(contextoSeleccionadoParaDocumentos);
      }, 1000);

    } catch (err) {
      console.error('%c❌ Error al borrar documento', 'color:red;font-weight:bold', err);
      mensajeBorrarDocumento = `❌ Error: ${err.message}`;
    } finally {
      cargandoBorrarDocumento = false;
    }
  }

  let maxTurnos = $state(5);

  // Construye el historial en formato role/content (últimos N turnos)
  function buildHistorial() {
    const historial = [];
    const convo = messages.filter((m) => m.role === 'user' || m.role === 'bot');
    let i = 0;
    while (i < convo.length) {
      if (convo[i]?.role === 'user' && convo[i + 1]?.role === 'bot') {
        historial.push({ role: 'user', content: convo[i].text });
        historial.push({ role: 'assistant', content: convo[i + 1].text });
        i += 2;
      } else {
        i += 1;
      }
    }
    // Cada turno = 2 entradas (user + assistant), conservar últimos N turnos
    return historial.slice(-maxTurnos * 2);
  }

  function formatTime(date) {
    return date.toLocaleTimeString('es-MX', { hour: '2-digit', minute: '2-digit' });
  }

  async function scrollToBottom() {
    await tick();
    if (chatContainer) {
      chatContainer.scrollTo({ top: chatContainer.scrollHeight, behavior: 'smooth' });
    }
  }

  const MENSAJE_INICIAL = {
    id: 1,
    role: 'bot',
    text: '¡Hola! Soy el asistente del MIDE. ¿En qué puedo ayudarte hoy?',
    time: formatTime(new Date()),
  };

  function resetChat() {
    messages = [{ ...MENSAJE_INICIAL, time: formatTime(new Date()) }];
    inputText = '';
  }

  async function sendMessage() {
    const text = inputText.trim();
    if (!text || isLoading) return;

    inputText = '';

    messages = [
      ...messages,
      { id: Date.now(), role: 'user', text, time: formatTime(new Date()) },
    ];
    await scrollToBottom();

    isLoading = true;

    try {
      const payload = {
        contexto: contextoSeleccionado,
        modelo_llm: modelo,
        pregunta: text,
        historial: buildHistorial(),
      };

      console.groupCollapsed(`%c📤 POST /chatbot`, 'color:#c8102e;font-weight:bold;font-size:12px');
      console.log('URL enviada :', `${apiUrl.real}/chatbot`);
      console.log('Ambiente    :', AMBIENTE_LABEL);
      console.log('Payload     :', JSON.parse(JSON.stringify(payload)));
      console.log('Body JSON   :', JSON.stringify(payload, null, 2));
      console.groupEnd();

      const t0 = performance.now();

      const response = await fetch(`${apiUrl.base}/chatbot`, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(payload),
      });

      if (!response.ok) {
        const errorBody = await response.text().catch(() => '(sin body)');
        console.error(`%c❌ HTTP ${response.status}`, 'color:#red;font-weight:bold');
        console.error('Response body:', errorBody);
        throw new Error(`HTTP ${response.status}: ${errorBody}`);
      }

      const data = await response.json();

      const elapsed = Math.round(performance.now() - t0);

      console.groupCollapsed(`%c📥 Respuesta /chatbot (${elapsed}ms)`, 'color:#16a34a;font-weight:bold;font-size:12px');
      console.log('Status      :', response.status);
      console.log('Tiempo      :', `${elapsed}ms`);
      console.log('JSON        :', data);
      console.log('Keys        :', Object.keys(data));
      console.groupEnd();

      // Extraer texto: recorre claves conocidas; si el valor es objeto, lo serializa
      const candidato =
        data.Mensaje ?? data.respuesta ?? data.answer ?? data.response ?? data.message ?? data.content ?? data;
      const botText = typeof candidato === 'string'
        ? candidato
        : JSON.stringify(candidato, null, 2);

      registrarLog({
        pregunta: text,
        historial: payload.historial,
        respuesta: botText,
        ms: elapsed,
      });

      messages = [
        ...messages,
        {
          id: Date.now() + 1,
          role: 'bot',
          text: botText,
          time: `${formatTime(new Date())} · ${elapsed}ms`,
        },
      ];
    } catch (err) {
      console.error('%c❌ Error al llamar /chatbot', 'color:red;font-weight:bold', err);

      registrarLog({
        pregunta: text,
        historial: payload?.historial ?? [],
        respuesta: null,
        ms: null,
        error: err.message,
      });

      messages = [
        ...messages,
        {
          id: Date.now() + 1,
          role: 'bot',
          text: 'Lo siento, ocurrió un error al procesar tu mensaje. Por favor intenta de nuevo.',
          time: formatTime(new Date()),
          isError: true,
        },
      ];
    } finally {
      isLoading = false;
      await scrollToBottom();
    }
  }

  function handleKeydown(e) {
    if (e.key === 'Enter' && !e.shiftKey) {
      e.preventDefault();
      sendMessage();
    }
  }
</script>

<!-- Esc cierra el modal de documentos de una base. -->
<!-- Esc cierra lo que esté encima: primero la confirmación de borrar un documento, luego el modal de documentos. -->
<svelte:window onkeydown={(e) => {
  if (e.key !== 'Escape') return;
  if (docABorrar) { if (!docsBorrando) docABorrar = null; }
  else if (baseDocsAbierta) cerrarDocsDeBase();
}} />

{#if isEmbedFallback404}
  <div class="embed-404">
    <div class="embed-404-card">
      <div class="embed-404-code">404</div>
      <h1>App embebida no disponible</h1>
      <p>La URL solicitada no corresponde a ninguna app embebida desplegada:</p>
      <code class="embed-404-path">{window.location.pathname}{window.location.search}</code>
      <p class="embed-404-hint">Verifica con tu administrador que el archivo HTML de la app embebida esté presente en el servidor.</p>
    </div>
  </div>
{/if}

{#if isGenericFallback404}
  <div class="embed-404">
    <div class="embed-404-card">
      <div class="embed-404-code">404</div>
      <h1>Página no encontrada</h1>
      <p>La URL solicitada no existe en este sitio:</p>
      <code class="embed-404-path">{window.location.pathname}{window.location.search}</code>
      <p class="embed-404-hint">Verifica el enlace o regresa al inicio.</p>
      <a class="embed-404-link" href="/">← Ir al inicio</a>
    </div>
  </div>
{/if}

{#if isAdminRoot}
<div class="app" class:vectorizacion={activeTab === 'vectorizacion'} class:admin={activeTab === 'admin'}>
  <!-- Header -->
  <header class="header">
    <div class="header-left">
      <div class="avatar">
        <span class="material-symbols-outlined avatar-icon">universal_currency_alt</span>
      </div>
      <div class="header-info" style="display:grid; grid-template-columns: max-content max-content; gap: 0.25rem 0.6rem; align-items: center;">
        <h1 class="header-title" style="margin:0;">Asistente Virtual MIDE</h1>
        <span class="host-badge" title="Host del frontend">
          <span class="host-badge-label">FRONT</span>
          <span class="host-badge-value">{typeof window !== 'undefined' ? window.location.host : 'desconocido'}</span>
        </span>
        <span class="header-status" onclick={verificarSalud} onkeydown={(e) => (e.key === 'Enter' || e.key === ' ') && verificarSalud()} title="Click para verificar conexión" role="button" tabindex="0">
          <span class="status-dot" class:online={estadoSalud === 'online'} class:offline={estadoSalud === 'offline'} class:checking={estadoSalud === 'checking'}></span>
          {#if estadoSalud === 'online'}
            API en línea
          {:else if estadoSalud === 'offline'}
            API sin conexión
          {:else}
            Verificando API...
          {/if}
        </span>
        <span class="host-badge" title="Host del API">
          <span class="host-badge-label">API</span>
          <span class="host-badge-value">{(() => { try { return new URL(apiUrl.real).host.replace(/^127\.0\.0\.1\b/, 'localhost'); } catch { return apiUrl.real || 'desconocido'; } })()}</span>
        </span>
      </div>
    </div>

    <div class="tabs-toggle">
      <button
        class="tab-btn admin-gear-btn"
        class:active={activeTab === 'admin'}
        onclick={() => { activeTab = 'admin'; cargarModelos(); cargarModelosEmbedding(); }}
        aria-pressed={activeTab === 'admin'}
        title="Administración"
      ><span class="material-symbols-outlined admin-gear-icon">settings</span> Configuración</button>
      <button
        class="tab-btn"
        class:active={activeTab === 'vectorizacion'}
        onclick={() => { activeTab = 'vectorizacion'; verificarSalud(); }}
        aria-pressed={activeTab === 'vectorizacion'}
      ><span class="material-symbols-outlined tab-icon">widgets</span> Embebidos</button>
    </div>
  </header>

  <!-- Sub-nav de chatbot -->
  {#if activeTab === 'chat'}
  <nav class="chat-subnav">
    <div class="context-select-wrap">
      <label for="ctx-select">Base de Conocimiento</label>
      {#if cargandoContextos}
        <span class="ctx-loading">cargando...</span>
      {:else if contextos.length === 0}
        <span class="ctx-loading">sin contextos</span>
      {:else}
        <select id="ctx-select" bind:value={contextoSeleccionado}>
          {#each contextos as ctx}
            <option value={ctx}>{ctx}</option>
          {/each}
        </select>
      {/if}
    </div>
    <div class="context-select-wrap">
      <label for="historial-select">Historial</label>
      <select id="historial-select" bind:value={maxTurnos}>
        <option value={0}>Sin historial</option>
        <option value={1}>1 turno</option>
        <option value={3}>3 turnos</option>
        <option value={5}>5 turnos</option>
        <option value={10}>10 turnos</option>
        <option value={20}>20 turnos</option>
      </select>
      <button
        class="clear-chat-btn"
        onclick={resetChat}
        disabled={messages.length <= 1}
        title="Limpiar conversación"
        aria-label="Limpiar conversación"
      >&#x1F5D1;</button>
    </div>
    <div class="context-select-wrap model-select-wrap">
      <label for="modelo-select">Modelo</label>
      <select id="modelo-select" bind:value={modelo}>
        <optgroup label="Local">
          {#each MODELOS as m}
            <option value={m}>{m}</option>
          {/each}
        </optgroup>
        <optgroup label="OpenAI">
          {#each MODELOS_OPENAI as m}
            <option value={m}>{m.replace('gpt-', '')}</option>
          {/each}
        </optgroup>
      </select>
    </div>
  </nav>
  {/if}

  <!-- Chat body -->
  {#if activeTab === 'chat'}
    <main class="chat-body" bind:this={chatContainer}>
      <div class="messages">
      {#each messages as msg (msg.id)}
        <div class="message-row {msg.role}" class:error={msg.isError}>
          {#if msg.role === 'bot'}
            <div class="bot-avatar">
              <svg viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
                <path d="M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2zM8 17.5c-1.38 0-2.5-1.12-2.5-2.5s1.12-2.5 2.5-2.5 2.5 1.12 2.5 2.5-1.12 2.5-2.5 2.5zM9.5 8c0-1.38 1.12-2.5 2.5-2.5s2.5 1.12 2.5 2.5-1.12 2.5-2.5 2.5S9.5 9.38 9.5 8zm6.5 9.5c-1.38 0-2.5-1.12-2.5-2.5s1.12-2.5 2.5-2.5 2.5 1.12 2.5 2.5-1.12 2.5-2.5 2.5z" fill="currentColor"/>
              </svg>
            </div>
          {/if}
          <div class="bubble-wrap">
            <div class="bubble">{msg.text}</div>
            <span class="time">{msg.time}</span>
          </div>
        </div>
      {/each}

      {#if isLoading}
        <div class="message-row bot">
          <div class="bot-avatar">
            <svg viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
              <path d="M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2zM8 17.5c-1.38 0-2.5-1.12-2.5-2.5s1.12-2.5 2.5-2.5 2.5 1.12 2.5 2.5-1.12 2.5-2.5 2.5zM9.5 8c0-1.38 1.12-2.5 2.5-2.5s2.5 1.12 2.5 2.5-1.12 2.5-2.5 2.5S9.5 9.38 9.5 8zm6.5 9.5c-1.38 0-2.5-1.12-2.5-2.5s1.12-2.5 2.5-2.5 2.5 1.12 2.5 2.5-1.12 2.5-2.5 2.5z" fill="currentColor"/>
            </svg>
          </div>
          <div class="bubble-wrap">
            <div class="bubble typing">
              <span></span><span></span><span></span>
            </div>
          </div>
        </div>
      {/if}
      </div>
    </main>
  {/if}

  <!-- Input area -->
  {#if activeTab === 'chat'}
  <footer class="input-area">
    <div class="input-container">
      <button
        onclick={resetChat}
        disabled={isLoading || messages.length === 0}
        aria-label="Limpiar chat"
        class="reset-btn"
        title="Limpiar conversación"
      >
        <svg viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
          <path d="M17.65 6.35A7.958 7.958 0 0012 4c-4.42 0-7.99 3.58-7.99 8s3.57 8 7.99 8c3.73 0 6.84-2.55 7.73-6h-2.08A5.99 5.99 0 0112 18c-3.31 0-6-2.69-6-6s2.69-6 6-6c1.66 0 3.14.69 4.22 1.78L13 11h7V4l-2.35 2.35z" fill="currentColor"/>
        </svg>
      </button>
      <textarea
        bind:value={inputText}
        onkeydown={handleKeydown}
        placeholder="Escribe tu mensaje..."
        rows="1"
        disabled={isLoading}
      ></textarea>
      <button
        onclick={sendMessage}
        disabled={!inputText.trim() || isLoading}
        aria-label="Enviar mensaje"
      >
        <svg viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
          <path d="M2.01 21L23 12 2.01 3 2 10l15 2-15 2z" fill="currentColor"/>
        </svg>
      </button>
    </div>
    <p class="disclaimer">MIDE · Museo Interactivo de Economía</p>
  </footer>
  {/if}

  <!-- Vectorización section -->
  {#if activeTab === 'vectorizacion'}
    <main class="vectorizacion-body">
      <div class="vectorizacion-container">

        <!-- Banner de integración en curso -->
        {#if integracionEnCurso && !cargandoIntegrarDocumento}
          <div class="banner-integracion">
            <div class="banner-integracion-icon">⏳</div>
            <div class="banner-integracion-text">
              <strong>Integración en curso</strong>
              <p>El documento <strong>"{integracionEnCurso.archivo}"</strong> se está procesando en la base de conocimiento <strong>"{integracionEnCurso.contexto}"</strong>. La API puede tardar en responder a otras peticiones.</p>
              <button class="banner-dismiss-btn" onclick={() => { localStorage.removeItem('mide_integracion_pendiente'); integracionEnCurso = null; }}>✕ Descartar</button>
            </div>
          </div>
        {/if}

        <!-- Mensaje de Error Global -->
        {#if errorVectorizacionContextos && estadoSalud !== 'online'}
          <div style="margin-bottom: 1.5rem; padding: 1rem; background: rgba(200,40,40,0.9); border-radius: 8px;">
            <p style="color: #fff; font-size: 0.95rem; line-height: 1.5; margin: 0; font-weight: 500;">❌ {errorVectorizacionContextos}</p>
          </div>
        {/if}

        <!-- Sub-tab bar -->
        <div class="vectorizacion-subtabs">
          <button
            class="vectorizacion-subtab-btn"
            class:active={vectorizacionTab === 'lightbotpanel'}
            onclick={() => { vectorizacionTab = 'lightbotpanel'; }}
          >
            <span class="material-symbols-outlined subtab-icon">smart_toy</span> Chatbot
          </button>
          <button
            class="vectorizacion-subtab-btn"
            class:active={vectorizacionTab === 'contextlight'}
            onclick={() => { vectorizacionTab = 'contextlight'; }}
          >
            <span class="material-symbols-outlined subtab-icon">dashboard_2_gear</span> Admin
          </button>
        </div>

        <!-- Dashboard -->
        <!-- Contextos -->
        {#if vectorizacionTab === 'contextos'}
          <div class="crear-contexto-wrap" class:abierto={crearContextoAbierto}>
            <button class="crear-contexto-toggle" onclick={() => crearContextoAbierto = !crearContextoAbierto}>
              <h3>➕ Crear Nueva Base de Conocimiento</h3>
            </button>
            {#if crearContextoAbierto}
            <div class="crear-contexto-form">
              <div class="form-field">
                <label for="contexto-nombre">Nombre de la Base de Conocimiento</label>
                <input
                  id="contexto-nombre"
                  type="text"
                  value={nombreContextoGenerado}
                  disabled
                  class="contexto-input"
                  style="opacity: 0.65; cursor: default;"
                />
              </div>
              <div class="form-field">
                <label for="contexto-embedding">
                  Modelo de Embedding
                  {#if cargandoModelosEmbedding}
                    <span style="font-size:0.75rem; color:#888; margin-left:8px;">(Cargando...)</span>
                  {/if}
                </label>
                {#if modelosEmbedding.length > 0}
                  <select
                    id="contexto-embedding"
                    bind:value={nuevoContextoEmbedding}
                    onchange={() => aplicarChunkSugerido(nuevoContextoEmbedding)}
                    disabled={cargandoCrearContexto}
                    class="contexto-input"
                    style="display: block; width: 100%;"
                  >
                    <option value="">-- Selecciona Modelo --</option>
                    {#each modelosEmbedding as emb (emb)}
                      <option value={emb}>{emb}</option>
                    {/each}
                  </select>
                {:else}
                  <input
                    id="contexto-embedding"
                    type="text"
                    placeholder="ej: nomic-embed-text"
                    bind:value={nuevoContextoEmbedding}
                    disabled={cargandoCrearContexto}
                    class="contexto-input"
                  />
                  {#if !cargandoModelosEmbedding}
                    <p class="field-hint">No se detectaron modelos especificos de embedding, ingresa el nombre manual.</p>
                  {/if}
                {/if}
              </div>
              <div class="form-field">
                <label for="contexto-chunk-size">Medida Embedding</label>
                <input
                  id="contexto-chunk-size"
                  type="number"
                  value={nuevoContextoChunkSize}
                  onchange={(e) => nuevoContextoChunkSize = e.target.value}
                  disabled={cargandoCrearContexto}
                  class="contexto-input"
                  min="1"
                  style="-moz-appearance: textfield;"
                />
              </div>
              <button
                onclick={crearContexto}
                disabled={cargandoCrearContexto || !nombreContextoGenerado || !nuevoContextoEmbedding.trim()}
                class="crear-contexto-btn"
              >
                {cargandoCrearContexto ? '⟳ Creando...' : '✓ Crear'}
              </button>
            </div>
            {#if mensajeCrearContexto}
              <p class="mensaje-contexto" class:success={mensajeCrearContexto.includes('✅')}>
                {#if mensajeCrearContexto.startsWith('✅')}
                  <span class="material-symbols-outlined success-icon">check_circle</span>
                  {mensajeCrearContexto.replace(/^✅\s*/, '')}
                {:else}
                  {mensajeCrearContexto}
                {/if}
              </p>
            {/if}
            {/if}
          </div>

          {#if mensajeBorrarContexto}
            <p class="mensaje-contexto" class:success={mensajeBorrarContexto.includes('✅')} style="margin-top: 0.5rem; margin-bottom: 1.25rem;">
              {#if mensajeBorrarContexto.startsWith('✅')}
                <span class="material-symbols-outlined success-icon">check_circle</span>
                {mensajeBorrarContexto.replace(/^✅\s*/, '')}
              {:else}
                {mensajeBorrarContexto}
              {/if}
            </p>
          {/if}

          <div class="contextos-table-wrap">
            <div class="seccion-header">
              <h3><span class="material-symbols-outlined section-icon-h3">folder</span> Bases de Conocimiento Existentes</h3>
              <button onclick={cargarContextosVectorizacion} class="vectorizacion-action-btn contextos-recargar-btn" disabled={cargandoVectorizacionContextos} aria-label="Recargar bases de conocimiento" title="Recargar bases de conocimiento">
                <span class="material-symbols-outlined row-icon">autorenew</span>
              </button>
            </div>
            {#if cargandoVectorizacionContextos}
              <p style="color: rgba(255,255,255,0.6); font-size: 0.9rem; padding: 1rem 0;">⟳ Cargando contextos...</p>
            {:else if vectorizacionContextos.length === 0}
              <p style="color: rgba(255,255,255,0.6); font-size: 0.9rem; padding: 1rem 0;">No hay bases de conocimiento disponibles</p>
            {:else}
              <div class="contextos-table">
                {#each vectorizacionContextos as contexto (contexto.nombre)}
                  <div class="contexto-row">
                    <span class="contexto-nombre">{contexto.nombre}</span>
                    <button
                      class="contexto-editar-btn"
                      title="Editar base de conocimiento (ir a Documentos)"
                      onclick={() => {
                        contextoSeleccionadoParaDocumentos = contexto.nombre;
                        vinoDeEditarContexto = true;
                        vectorizacionTab = 'documentos';
                        cargarDocumentosVectorizacion(contexto.nombre);
                      }}
                    >
                      <span class="material-symbols-outlined row-icon">edit</span>
                    </button>
                    <button
                      class="contexto-borrar-btn"
                      title="Borrar base de conocimiento"
                      disabled={cargandoBorrarContexto}
                      onclick={() => { contextoABorrar = contexto.nombre; mostrarConfirmacionBorrar = true; }}
                    >
                      <span class="material-symbols-outlined row-icon">delete</span>
                    </button>
                  </div>
                {/each}
              </div>
            {/if}
          </div>
        {/if}

        <!-- Documentos -->
        {#if vectorizacionTab === 'documentos'}
          <div class="documentos-wrap">
            <div class="seccion-header">
              <h3>� {contextoSeleccionadoParaDocumentos || 'Documentos'}</h3>
              <button onclick={() => cargarDocumentosVectorizacion(contextoSeleccionadoParaDocumentos)} class="vectorizacion-action-btn contextos-recargar-btn" disabled={cargandoVectorizacionDocumentos} title="Recargar documentos" aria-label="Recargar documentos">
                ↻
              </button>
            </div>

            <!-- Selector de contexto -->
            <div class="documentos-contexto-select">
              <label for="doc-contexto">Selecciona base de conocimiento:</label>
              <select
                id="doc-contexto"
                bind:value={contextoSeleccionadoParaDocumentos}
                onchange={() => cargarDocumentosVectorizacion(contextoSeleccionadoParaDocumentos)}
                class="contexto-select"
              >
                <option value="">-- Selecciona una base de conocimiento --</option>
                {#each vectorizacionContextos as contexto (contexto.nombre)}
                  <option value={contexto.nombre}>{contexto.nombre}</option>
                {/each}
              </select>
            </div>

            <!-- Lista de documentos -->
            {#if contextoSeleccionadoParaDocumentos}
              <div class="documentos-list-wrap">
                <h4>Documentos de la base de conocimiento: <strong>{contextoSeleccionadoParaDocumentos}</strong></h4>
                {#if cargandoVectorizacionDocumentos}
                  <p style="color: rgba(255,255,255,0.6); font-size: 0.9rem; padding: 1rem 0;">⟳ Cargando documentos...</p>
                {:else if vectorizacionDocumentos.length === 0}
                  <p style="color: rgba(255,255,255,0.6); font-size: 0.9rem; padding: 1rem 0;">No hay documentos en esta base de conocimiento</p>
                {:else}
                  <div class="documentos-table">
                    {#each vectorizacionDocumentos as doc (doc)}
                      <div class="documento-row">
                        <span class="documento-nombre">📋 {doc}</span>
                        <button
                          class="documento-borrar-btn"
                          title="Borrar documento"
                          disabled={cargandoBorrarDocumento}
                          onclick={() => { documentoSeleccionadoParaBorrar = doc; mostrarConfirmacionBorrarDocumento = true; }}
                        >
                          <span class="material-symbols-outlined row-icon">delete</span>
                        </button>
                      </div>
                    {/each}
                  </div>
                {/if}
              </div>
              {#if mensajeBorrarDocumento}
                <p class="mensaje-documento" class:success={mensajeBorrarDocumento.includes('✅')} style="margin-top: 0.5rem;">
                  {#if mensajeBorrarDocumento.startsWith('✅')}
                    <span class="material-symbols-outlined success-icon">check_circle</span>
                    {mensajeBorrarDocumento.replace(/^✅\s*/, '')}
                  {:else}
                    {mensajeBorrarDocumento}
                  {/if}
                </p>
              {/if}
            {/if}
          </div>

          <!-- Integrar Documento -->
          <div class="integrar-documento-wrap">
            <h3>📤 Integrar Nuevo Documento</h3>
            <div class="integrar-documento-form">
              <div class="form-field">
                <label for="doc-contexto-integrar">Base de Conocimiento destino</label>
                <select
                  id="doc-contexto-integrar"
                  bind:value={contextoSeleccionadoParaDocumentos}
                  disabled={cargandoIntegrarDocumento}
                  class="contexto-select"
                >
                  <option value="">-- Selecciona una base de conocimiento --</option>
                  {#each vectorizacionContextos as contexto (contexto.nombre)}
                    <option value={contexto.nombre}>{contexto.nombre}</option>
                  {/each}
                </select>
              </div>
              <div class="form-field">
                <label for="doc-archivo">Selecciona archivo</label>
                <input
                  id="doc-archivo"
                  type="file"
                  onchange={(e) => {
                    const files = e.target.files;
                    archivoParaIntegrar = files && files[0] ? files[0] : null;
                  }}
                  disabled={cargandoIntegrarDocumento}
                  accept=".txt,.pdf,.doc,.docx"
                  class="documento-input"
                />
                {#if archivoParaIntegrar}
                  <small>Archivo: {archivoParaIntegrar.name} ({(archivoParaIntegrar.size / 1024).toFixed(2)} KB)</small>
                {/if}
              </div>
              <button
                onclick={integrarDocumento}
                disabled={cargandoIntegrarDocumento || !contextoSeleccionadoParaDocumentos.trim() || !archivoParaIntegrar}
                class="integrar-documento-btn"
                style="display:inline-flex; align-items:center; gap:0.35rem;"
              >
                {#if cargandoIntegrarDocumento}
                  ⟳ Procesando...
                {:else}
                  <span class="material-symbols-outlined" style="font-size:18px;">upload</span> Integrar
                {/if}
              </button>
            </div>

            {#if cargandoIntegrarDocumento}
              <div class="progreso-wrap">
                <div class="progreso-bar indeterminate"></div>
              </div>
            {:else if progresoIntegrar === 100}
              <div class="progreso-wrap">
                <div class="progreso-bar done"></div>
              </div>
            {/if}

            {#if mensajeIntegrarDocumento}
              <p class="mensaje-documento" class:success={mensajeIntegrarDocumento.includes('✅')}>
                {#if mensajeIntegrarDocumento.startsWith('✅')}
                  <span class="material-symbols-outlined success-icon">check_circle</span>
                  {mensajeIntegrarDocumento.replace(/^✅\s*/, '')}
                {:else}
                  {mensajeIntegrarDocumento}
                {/if}
              </p>
            {/if}
          </div>
        {/if}

        <!-- Confirmación Modal para Borrar Documento (compartido entre Documentos y ContextLight) -->
        {#if mostrarConfirmacionBorrarDocumento}
          <div class="modal-overlay">
            <div class="modal-content">
              <h3>⚠️ Confirmar Borrado de Documento</h3>
              <p>
                ¿Estás seguro de que deseas borrar el documento <strong>"{documentoSeleccionadoParaBorrar}"</strong> de la base de conocimiento <strong>"{contextoSeleccionadoParaDocumentos}"</strong>?
              </p>
              <p style="font-size: 0.85rem; color: rgba(255,255,255,0.6);">
                Esta acción es irreversible.
              </p>
              <div class="modal-buttons">
                <button
                  onclick={() => mostrarConfirmacionBorrarDocumento = false}
                  disabled={cargandoBorrarDocumento}
                  class="modal-btn cancel"
                >
                  Cancelar
                </button>
                <button
                  onclick={borrarDocumentoConfirmado}
                  disabled={cargandoBorrarDocumento}
                  class="modal-btn danger"
                >
                  {cargandoBorrarDocumento ? '⟳ Borrando...' : 'Sí, borrar'}
                </button>
              </div>
            </div>
          </div>
        {/if}

        <!-- Modelos -->
        {#if vectorizacionTab === 'modelos'}
          <div class="modelos-wrap">
            <div class="seccion-header">
              <h3><span class="material-symbols-outlined section-icon-h3">psychology</span> Modelos Disponibles</h3>
              <button onclick={cargarModelos} class="vectorizacion-action-btn" disabled={cargandoModelos}>
                <span class="material-symbols-outlined row-icon">recycling</span> Recargar
              </button>
            </div>

            {#if cargandoModelos}
              <p style="color: rgba(255,255,255,0.6); font-size: 0.9rem; padding: 1rem 0;">⟳ Cargando modelos...</p>
            {:else if errorModelos}
              <p style="color: #fff; font-size: 0.9rem; padding: 1rem; background: rgba(200,40,40,0.9); border-radius: 4px; line-height: 1.5; font-weight: 500;">{errorModelos}</p>
            {:else if modelosDisponibles.length === 0}
              <p style="color: rgba(255,255,255,0.6); font-size: 0.9rem; padding: 1rem 0;">No hay modelos disponibles</p>
            {:else}
              <div class="modelos-grid">
                {#each modelosDisponibles as modelo (modelo)}
                  <button
                    class="modelo-card"
                    class:active={modeloSeleccionado === modelo}
                    onclick={() => { modeloSeleccionado = modelo; cargarInfoModelo(modelo); }}
                  >
                    <span class="modelo-nombre">{modelo}</span>
                  </button>
                {/each}
              </div>
            {/if}

            {#if modeloSeleccionado && infoModeloSeleccionado}
              <div class="modelo-detalle">
                <h4>📋 Detalles de <strong>"{modeloSeleccionado}"</strong></h4>
                {#if cargandoInfoModelo}
                  <p style="color: rgba(255,255,255,0.6); font-size: 0.9rem;">⟳ Cargando información...</p>
                {:else}
                  <div class="modelo-propiedades">
                    {#each Object.entries(infoModeloSeleccionado) as [key, value]}
                      <div class="propiedad-item">
                        <span class="propiedad-key">{key}:</span>
                        <span class="propiedad-value">{typeof value === 'object' ? JSON.stringify(value) : String(value)}</span>
                      </div>
                    {/each}
                  </div>
                {/if}
              </div>
            {/if}
          </div>
        {/if}

        <!-- Lightbot -->
        {#if vectorizacionTab === 'lightbot'}
          <div class="lightbot-wrap">
            <div class="seccion-header">
              <h3>💬 Configuración Chatbot</h3>
            </div>
            <p class="lightbot-desc">Define los valores por defecto del widget embebible. Estos se usarán cuando no se pasen parámetros por URL.</p>

            <div class="lightbot-form">
              <div class="lightbot-field">
                <label for="lb-contexto">Base de Conocimiento</label>
                <select id="lb-contexto" bind:value={lightbotContexto}>
                  <option value="">— Seleccionar —</option>
                  {#each contextos as ctx}
                    <option value={ctx}>{ctx}</option>
                  {/each}
                </select>
              </div>

              <div class="lightbot-field">
                <label for="lb-modelo">Modelo LLM</label>
                <select id="lb-modelo" bind:value={lightbotModelo}>
                  <optgroup label="Ollama">
                    {#each MODELOS as m}
                      <option value={m}>{m}</option>
                    {/each}
                  </optgroup>
                  <optgroup label="OpenAI">
                    {#each MODELOS_OPENAI as m}
                      <option value={m}>{m}</option>
                    {/each}
                  </optgroup>
                </select>
              </div>

              <div class="lightbot-field">
                <label for="lb-historial">Historial (turnos)</label>
                <select id="lb-historial" bind:value={lightbotHistorial}>
                  {#each [0, 1, 2, 3, 5, 10, 15, 20] as n}
                    <option value={n}>{n === 0 ? 'Sin historial' : `${n} turnos`}</option>
                  {/each}
                </select>
              </div>
            </div>

            <div class="lightbot-preview">
              <h4><span class="material-symbols-outlined row-icon">link</span> URL del widget</h4>
              <code class="lightbot-url">{window.location.origin}/embed/index.html</code>
            </div>

            <!-- Default actual + guardar -->
            <div style="display:flex; align-items:center; gap:0.6rem; padding:0.75rem 1rem; background:rgba(255,255,255,0.05); border:1px solid rgba(255,255,255,0.12); border-radius:8px; margin-top:1rem; flex-wrap:wrap;">
              <span style="color:rgba(255,255,255,0.6); font-size:0.85rem;">Default actual ({AMBIENTE_LABEL}):</span>
              {#if lightbotCargando}
                <span style="color:rgba(255,255,255,0.6); font-size:0.9rem;">⟳ Cargando...</span>
              {:else if lightbotGuardado.contexto}
                <span style="color:#fff; font-weight:600; font-size:0.9rem;">⭐ {lightbotGuardado.contexto} · {lightbotGuardado.modelo} · {lightbotGuardado.historial === 0 ? 'sin historial' : `${lightbotGuardado.historial} turnos`}</span>
              {:else}
                <span style="color:rgba(255,255,255,0.5); font-style:italic; font-size:0.9rem;">— Sin definir —</span>
              {/if}
            </div>

            {#if lightbotErrorCargar}
              <p style="color: #fff; font-size: 0.85rem; padding: 0.6rem 0.9rem; background: rgba(200,40,40,0.9); border-radius: 6px; margin-top: 0.6rem; font-weight: 500;">❌ {lightbotErrorCargar}</p>
            {/if}

            <div style="display:flex; align-items:center; gap:0.75rem; margin-top:0.75rem; flex-wrap:wrap;">
              <button
                class="vectorizacion-action-btn"
                onclick={guardarLightbotDefaults}
                disabled={!lightbotContexto || lightbotIgualAlGuardado() || lightbotCargando}
                style="background:#198754; border-color:#198754;"
              >
                {#if lightbotIgualAlGuardado() && lightbotGuardado.contexto}
                  ✓ Ya son los defaults
                {:else}
                  ⭐ Guardar como defaults
                {/if}
              </button>

              {#if lightbotGuardadoFlash}
                <span style="color:#4ade80; font-weight:600; font-size:0.9rem;">✓ Guardado</span>
              {/if}
            </div>

            {#if lightbotErrorGuardar}
              <p style="color: #fff; font-size: 0.85rem; padding: 0.6rem 0.9rem; background: rgba(200,40,40,0.9); border-radius: 6px; margin-top: 0.6rem; font-weight: 500;">❌ {lightbotErrorGuardar}</p>
            {/if}
          </div>
        {/if}

        <!-- LightBot -->
        {#if vectorizacionTab === 'lightbotpanel'}
          <!-- Muestra la configuración guardada (lightbotGuardado), que es la que usa el widget:
               lightbotContexto/Modelo/Historial son los campos del formulario de Crear chatbot
               y pueden traer cambios sin guardar. -->
          <div class="lightbot-wrap">
            {#if !lightbotGuardado.contexto}
              <div class="seccion-header" style="display:flex; align-items:baseline; gap:0.75rem; flex-wrap:wrap; margin-bottom: 0.4rem;">
                <h3 style="margin:0;"><span class="material-symbols-outlined section-icon-h3">smart_toy</span> Chatbot</h3>
                <span class="lightbot-desc" style="margin:0;">Visualizador del widget configurado en Administración.</span>
              </div>
              <p style="color: rgba(255,255,255,0.7); padding: 1rem; background: rgba(255,255,255,0.05); border-radius: 8px;">
                Crea un chatbot o carga su configuración desde Administración para ver el widget.
              </p>
            {:else}
              {@const lightbotEmbedUrl = `${window.location.origin}/embed/index.html`}
              <div style="display:flex; align-items:stretch; gap:1rem; margin-bottom: 1rem; flex-wrap:wrap;">
                <div style="flex:1; min-width:280px; display:flex; flex-direction:column; gap:0.25rem; justify-content:space-between;">
                  <div class="seccion-header" style="display:flex; align-items:baseline; gap:0.75rem; flex-wrap:wrap; margin-bottom: 0;">
                    <h3 style="margin:0;"><span class="material-symbols-outlined section-icon-h3">smart_toy</span> Chatbot</h3>
                    <span class="lightbot-desc" style="margin:0;">Visualizador del widget configurado en Administración.</span>
                  </div>
                  <div style="display:flex; align-items:center; gap:0.6rem; padding:0.6rem 1rem; background:rgba(255,255,255,0.05); border:1px solid rgba(255,255,255,0.12); border-radius:8px; flex-wrap:wrap; font-size:0.85rem; color:rgba(255,255,255,0.75);">
                    <span><strong>Base:</strong> {lightbotGuardado.contexto}</span>
                    <span>·</span>
                    <span><strong>Modelo:</strong> {lightbotGuardado.modelo}</span>
                    <span>·</span>
                    <span><strong>Historial:</strong> {lightbotGuardado.historial}</span>
                  </div>
                </div>

                <div class="lightbot-preview" style="align-self:stretch; flex-shrink:0;">
                  <h4><span class="material-symbols-outlined row-icon">link</span> URL del widget</h4>
                  <code class="lightbot-url">{lightbotEmbedUrl}</code>
                  <button
                    class="copy-url-btn"
                    onclick={() => copiarUrlEmbed(lightbotEmbedUrl, 'chatbot')}
                    title={urlCopiadaFlashId === 'chatbot' ? '¡Copiada!' : 'Copiar URL'}
                    aria-label="Copiar URL"
                  >
                    <span class="material-symbols-outlined row-icon">{urlCopiadaFlashId === 'chatbot' ? 'check' : 'content_copy'}</span>
                    {#if urlCopiadaFlashId === 'chatbot'}
                      <span class="copy-toast">copiado</span>
                    {/if}
                  </button>
                </div>
              </div>

              <div style="width:100%; max-width:420px; height:70vh; min-height:520px; border:1px solid rgba(255,255,255,0.12); border-radius:12px; overflow:hidden; background:#fff; margin: 0 auto;">
                <iframe
                  src={lightbotEmbedUrl}
                  title="LightBot preview"
                  style="width:100%; height:100%; border:0; display:block;"
                ></iframe>
              </div>
            {/if}
          </div>
        {/if}


        <!-- ContextLightEmbedder -->
        {#if vectorizacionTab === 'contextlightembedder'}
          <div class="lightbot-wrap">
            <div class="seccion-header">
              <h3>📦 AdminEmbedder</h3>
            </div>
            <p class="lightbot-desc">Genera la URL embebible de Admin (Gestión de Chatbot). Estos parámetros configuran el widget cuando se incrusta en otra página.</p>

            <div class="lightbot-form">
              <div class="lightbot-field">
                <label for="cle-contexto">Base de Conocimiento</label>
                <select id="cle-contexto" bind:value={contextlightContexto}>
                  <option value="">— Seleccionar —</option>
                  {#each contextos as ctx}
                    <option value={ctx}>{ctx}</option>
                  {/each}
                </select>
              </div>
            </div>

            <div class="lightbot-preview">
              <h4><span class="material-symbols-outlined row-icon">link</span> URL del widget</h4>
              <code class="lightbot-url">{window.location.origin}/embed/contextlight.html</code>
            </div>

            <!-- Default actual + guardar -->
            <div style="display:flex; align-items:center; gap:0.6rem; padding:0.75rem 1rem; background:rgba(255,255,255,0.05); border:1px solid rgba(255,255,255,0.12); border-radius:8px; margin-top:1rem; flex-wrap:wrap;">
              <span style="color:rgba(255,255,255,0.6); font-size:0.85rem;">Default actual ({AMBIENTE_LABEL}):</span>
              {#if contextlightCargando}
                <span style="color:rgba(255,255,255,0.6); font-size:0.9rem;">⟳ Cargando...</span>
              {:else if contextlightGuardado.contexto}
                <span style="color:#fff; font-weight:600; font-size:0.95rem;">⭐ {contextlightGuardado.contexto}</span>
              {:else}
                <span style="color:rgba(255,255,255,0.5); font-style:italic; font-size:0.9rem;">— Sin definir —</span>
              {/if}
            </div>

            {#if contextlightErrorCargar}
              <p style="color: #fff; font-size: 0.85rem; padding: 0.6rem 0.9rem; background: rgba(200,40,40,0.9); border-radius: 6px; margin-top: 0.6rem; font-weight: 500;">❌ {contextlightErrorCargar}</p>
            {/if}

            <div style="display:flex; align-items:center; gap:0.75rem; margin-top:0.75rem; flex-wrap:wrap;">
              <button
                class="vectorizacion-action-btn"
                onclick={guardarContextlightDefaults}
                disabled={!contextlightContexto || contextlightIgualAlGuardado() || contextlightCargando}
                style="background:#198754; border-color:#198754;"
              >
                {#if contextlightIgualAlGuardado() && contextlightGuardado.contexto}
                  ✓ Ya es el default
                {:else}
                  ⭐ Guardar como default
                {/if}
              </button>

              {#if contextlightGuardadoFlash}
                <span style="color:#4ade80; font-weight:600; font-size:0.9rem;">✓ Guardado: <strong>{contextlightGuardado.contexto}</strong></span>
              {/if}
            </div>

            {#if contextlightErrorGuardar}
              <p style="color: #fff; font-size: 0.85rem; padding: 0.6rem 0.9rem; background: rgba(200,40,40,0.9); border-radius: 6px; margin-top: 0.6rem; font-weight: 500;">❌ {contextlightErrorGuardar}</p>
            {/if}
          </div>
        {/if}

        <!-- ContextLight -->
        {#if vectorizacionTab === 'contextlight'}
          <div class="lightbot-wrap">
            {#if !contextlightContexto}
              <div class="seccion-header" style="display:flex; align-items:baseline; gap:0.75rem; flex-wrap:wrap;">
                <h3 style="margin:0;"><span class="material-symbols-outlined section-icon-h3">dashboard_2_gear</span> Gestión de Chatbot</h3>
                <span class="lightbot-desc" style="margin:0;">Visualizador del widget configurado en Administración.</span>
              </div>
              <p style="color: rgba(255,255,255,0.7); padding: 1rem; background: rgba(255,255,255,0.05); border-radius: 8px;">
                Crea un chatbot o carga su configuración desde Administración para ver el widget.
              </p>
            {:else}
              {@const contextlightEmbedUrl = `${window.location.origin}/embed/contextlight.html`}
              <div style="display:flex; align-items:stretch; gap:1rem; margin-bottom: 1rem; flex-wrap:wrap;">
                <div style="flex:1; min-width:280px; display:flex; flex-direction:column; gap:0.25rem; justify-content:space-between;">
                  <div class="seccion-header" style="display:flex; align-items:baseline; gap:0.75rem; flex-wrap:wrap; margin-bottom: 0;">
                    <h3 style="margin:0;"><span class="material-symbols-outlined section-icon-h3">dashboard_2_gear</span> Gestión de Chatbot</h3>
                    <span class="lightbot-desc" style="margin:0;">Visualizador del widget configurado en Administración.</span>
                  </div>
                  <div style="display:flex; align-items:center; gap:0.6rem; padding:0.6rem 1rem; background:rgba(255,255,255,0.05); border:1px solid rgba(255,255,255,0.12); border-radius:8px; flex-wrap:wrap; font-size:0.85rem; color:rgba(255,255,255,0.75);">
                    <span><strong>Base:</strong> {contextlightContexto}</span>
                  </div>
                </div>

                <div class="lightbot-preview" style="align-self:stretch; flex-shrink:0;">
                  <h4><span class="material-symbols-outlined row-icon">link</span> URL del widget</h4>
                  <code class="lightbot-url">{contextlightEmbedUrl}</code>
                  <button
                    class="copy-url-btn"
                    onclick={() => copiarUrlEmbed(contextlightEmbedUrl, 'admin')}
                    title={urlCopiadaFlashId === 'admin' ? '¡Copiada!' : 'Copiar URL'}
                    aria-label="Copiar URL"
                  >
                    <span class="material-symbols-outlined row-icon">{urlCopiadaFlashId === 'admin' ? 'check' : 'content_copy'}</span>
                    {#if urlCopiadaFlashId === 'admin'}
                      <span class="copy-toast">copiado</span>
                    {/if}
                  </button>
                </div>
              </div>

              <div style="width:100%; max-width:580px; height:70vh; min-height:520px; border:1px solid rgba(255,255,255,0.12); border-radius:12px; overflow:hidden; background:#fff; margin: 0 auto;">
                <iframe
                  src={contextlightEmbedUrl}
                  title="Admin preview"
                  style="width:100%; height:100%; border:0; display:block;"
                ></iframe>
              </div>
            {/if}
          </div>
        {/if}

        <!-- Crear base y crear chatbot viven en Administración, cada uno en su pestaña
             (adminTab === 'bases' y adminTab === 'chatbot'). -->

      </div>
      <p class="disclaimer">MIDE · Museo Interactivo de Economía</p>
    </main>
  {/if}

  <!-- Modal de confirmación de borrado de Base de Conocimiento (compartido entre vectorizacion y admin) -->
  {#if mostrarConfirmacionBorrar}
    <div class="modal-overlay">
      <div class="modal-content">
        <h3>⚠️ Confirmar Borrado</h3>
        <p>
          ¿Estás seguro de que deseas borrar la base de conocimiento <strong>"{contextoABorrar}"</strong>?
        </p>
        <p style="font-size: 0.85rem; color: rgba(255,255,255,0.6);">
          Esta acción es irreversible.
        </p>
        <div class="modal-buttons">
          <button
            onclick={() => mostrarConfirmacionBorrar = false}
            disabled={cargandoBorrarContexto}
            class="modal-btn cancel"
          >
            Cancelar
          </button>
          <button
            onclick={borrarContextoConfirmado}
            disabled={cargandoBorrarContexto}
            class="modal-btn danger"
          >
            {cargandoBorrarContexto ? '⟳ Borrando...' : 'Sí, borrar'}
          </button>
        </div>
      </div>
    </div>
  {/if}

  <!-- Modal con los documentos de una base (Administración › Bases): se abren, se agregan
       (PDFs, uno por uno) y se borran. Se cierra con el botón, con Esc o con un clic fuera
       de la tarjeta; si hay una integración en curso, sigue aunque se cierre. -->
  {#if baseDocsAbierta}
    {@const docsDeBase = vectorizacionDocLists[baseDocsAbierta]}
    {@const colaDeEstaBase = docsColaBase === baseDocsAbierta ? docsCola : []}
    {@const enEspera = colaDeEstaBase.filter(i => i.estado === 'espera').length}
    {@const integrandoEnOtra = docsIntegrando && docsColaBase !== baseDocsAbierta}
    <div
      class="modal-overlay"
      role="presentation"
      onclick={(e) => { if (e.target === e.currentTarget) cerrarDocsDeBase(); }}
    >
      <div class="modal-content modal-docs" role="dialog" aria-modal="true" aria-labelledby="modal-docs-titulo">
        <h3 id="modal-docs-titulo" class="modal-docs-titulo">
          <span class="material-symbols-outlined section-icon-h3">folder</span>
          <span class="modal-docs-titulo-nombre" title={baseDocsAbierta}>{baseDocsAbierta}</span>
        </h3>
        {#if docsDeBase === undefined}
          <p>
            {vectorizacionDocCounts[baseDocsAbierta] === 'error' ? 'No se pudieron cargar los documentos de esta base.' : '⟳ Cargando documentos...'}
          </p>
        {:else if docsDeBase.length === 0}
          <p>Esta base no tiene documentos.</p>
        {:else}
          <p>
            {docsDeBase.length} {docsDeBase.length === 1 ? 'documento' : 'documentos'}. Da clic en uno para abrirlo.
          </p>
          <div class="base-docs-list" class:larga={docsDeBase.length > 2}>
            {#each docsDeBase as doc (doc)}
              <div class="base-doc-row">
                <button
                  class="base-doc-item"
                  title="Abrir documento en una pestaña nueva"
                  onclick={() => verDocumentoDeBase(baseDocsAbierta, doc)}
                >
                  <span class="material-symbols-outlined base-doc-item-icon">description</span>
                  <span class="base-doc-item-nombre" title={doc}>{doc}</span>
                  <span class="material-symbols-outlined base-doc-item-icon">visibility</span>
                </button>
                <!-- Mientras se integra no se borra: el API hace una cosa a la vez. -->
                <button
                  class="base-doc-borrar"
                  title={docsIntegrando ? 'Espera a que termine la integración para borrar' : 'Borrar documento'}
                  aria-label={`Borrar ${doc}`}
                  disabled={docsBorrando || docsIntegrando}
                  onclick={() => { docABorrar = doc; }}
                >
                  <span class="material-symbols-outlined">delete</span>
                </button>
              </div>
            {/each}
          </div>
        {/if}

        {#if docsMensaje.startsWith('✅')}
          <div class="mensaje-contexto success docs-mensaje" role="status">
            <span class="material-symbols-outlined success-icon">check_circle</span>
            {docsMensaje.replace(/^✅\s*/, '')}
          </div>
        {:else if docsMensaje}
          <div class="crear-error docs-mensaje" role="alert">{docsMensaje}</div>
        {/if}

        <button
          class="docs-agregar"
          disabled={docsIntegrando}
          title="Elegir uno o varios PDF para integrarlos a esta base"
          onclick={() => inputDocs?.click()}
        >
          <span class="material-symbols-outlined">add</span> Agregar documentos
        </button>
        <span class="crear-ayuda docs-ayuda">Solo archivos PDF; puedes elegir varios a la vez.</span>
        <input
          bind:this={inputDocs}
          id="modal-docs-archivos"
          type="file"
          accept=".pdf,application/pdf"
          multiple
          hidden
          aria-label="Archivos PDF a integrar"
          onchange={elegirDocsParaIntegrar}
        />

        {#if colaDeEstaBase.length > 0}
          <div class="docs-cola" aria-live="polite">
            <ul>
              {#each colaDeEstaBase as item (item.id)}
                <li class="docs-cola-item" data-estado={item.estado}>
                  <span class="docs-cola-nombre" title={item.archivo.name}>{item.archivo.name}</span>
                  <span class="docs-cola-estado" title={item.estado === 'error' ? undefined : (item.detalle || undefined)}>
                    {#if item.estado === 'espera'}
                      {tamanoArchivo(item.archivo.size)}
                    {:else if item.estado === 'subiendo'}
                      <span class="material-symbols-outlined receta-spin">progress_activity</span> Integrando…
                    {:else if item.estado === 'ok'}
                      <span class="material-symbols-outlined">check_circle</span> Integrado
                    {:else if item.estado === 'duplicado'}
                      <span class="material-symbols-outlined">info</span> Ya estaba
                    {:else}
                      <span class="material-symbols-outlined">error</span> Error
                    {/if}
                  </span>
                  {#if item.estado === 'espera' && !docsIntegrando}
                    <button
                      class="docs-cola-quitar"
                      title="Quitar de la lista"
                      aria-label={`Quitar ${item.archivo.name}`}
                      onclick={() => quitarDeColaDocs(item.id)}
                    >
                      <span class="material-symbols-outlined">close</span>
                    </button>
                  {/if}
                  {#if item.estado === 'error' && item.detalle}
                    <span class="docs-cola-detalle">{item.detalle}</span>
                  {/if}
                </li>
              {/each}
            </ul>
            {#if docsIntegrando}
              <div class="progreso-wrap">
                <div class="progreso-bar indeterminate"></div>
              </div>
              <span class="docs-cola-nota">Se integran uno por uno y puede tardar. Puedes cerrar esta ventana: la integración sigue.</span>
            {/if}
          </div>
        {/if}
        {#if integrandoEnOtra}
          <span class="docs-cola-nota">Se están integrando documentos en la base <strong>{docsColaBase}</strong>. Cuando termine podrás agregar aquí.</span>
        {/if}

        <div class="modal-buttons">
          {#if docsIntegrando && docsColaBase === baseDocsAbierta}
            <button class="modal-btn confirm" disabled>⟳ Integrando...</button>
          {:else if enEspera > 0}
            <button class="modal-btn confirm" onclick={() => integrarColaDocs()}>
              Integrar {enEspera === 1 ? '1 documento' : `${enEspera} documentos`}
            </button>
          {/if}
          <button class="modal-btn cancel" onclick={() => cerrarDocsDeBase()}>Cerrar</button>
        </div>
      </div>
    </div>
  {/if}

  <!-- Confirmación de borrar un documento. Va después del modal de documentos para quedar encima. -->
  {#if docABorrar && baseDocsAbierta}
    <div
      class="modal-overlay"
      role="presentation"
      onclick={(e) => { if (e.target === e.currentTarget && !docsBorrando) docABorrar = null; }}
    >
      <div class="modal-content modal-borrar-doc" role="alertdialog" aria-modal="true" aria-labelledby="modal-borrar-doc-titulo">
        <h3 id="modal-borrar-doc-titulo">⚠️ Confirmar Borrado de Documento</h3>
        <p>
          ¿Estás seguro de que deseas borrar el documento <strong>"{docABorrar}"</strong> de la base de conocimiento <strong>"{baseDocsAbierta}"</strong>?
        </p>
        <p style="font-size: 0.85rem; color: rgba(255,255,255,0.6);">
          Esta acción es irreversible.
        </p>
        <div class="modal-buttons">
          <button
            onclick={() => { docABorrar = null; }}
            disabled={docsBorrando}
            class="modal-btn cancel"
          >
            Cancelar
          </button>
          <button
            onclick={() => borrarDocDeBase()}
            disabled={docsBorrando}
            class="modal-btn danger"
          >
            {docsBorrando ? '⟳ Borrando...' : 'Sí, borrar'}
          </button>
        </div>
      </div>
    </div>
  {/if}

  <!-- Administración section -->
  {#if activeTab === 'admin'}
    <main class="vectorizacion-body">
      <div class="vectorizacion-container">
        <h2 style="color: white; margin-bottom: 1.5rem; display:flex; align-items:center; gap:0.5rem;"><span class="material-symbols-outlined" style="font-size:28px; font-variation-settings: 'FILL' 0, 'wght' 500, 'GRAD' 0, 'opsz' 24;">admin_panel_settings</span> Administración</h2>

        <!-- Sub-tab bar -->
        <div class="vectorizacion-subtabs">
          <button
            class="vectorizacion-subtab-btn"
            class:active={adminTab === 'defaultcontext'}
            onclick={() => { adminTab = 'defaultcontext'; if (contextos.length === 0) cargarContextos(); }}
          >
            <span class="material-symbols-outlined subtab-icon">star</span> DefaultContext
          </button>
          <button
            class="vectorizacion-subtab-btn"
            class:active={adminTab === 'bases'}
            onclick={() => { adminTab = 'bases'; cargarModelosEmbedding(); cargarContextosVectorizacion(); }}
          >
            <span class="material-symbols-outlined subtab-icon">folder</span> Bases
          </button>
          <button
            class="vectorizacion-subtab-btn"
            class:active={adminTab === 'chatbot'}
            onclick={() => { adminTab = 'chatbot'; if (!vectorizacionContextosListo && !cargandoVectorizacionContextos) cargarContextosVectorizacion(); }}
          >
            <span class="material-symbols-outlined subtab-icon">smart_toy</span> Chatbot
          </button>
          <button
            class="vectorizacion-subtab-btn"
            class:active={adminTab === 'cargarreceta'}
            onclick={() => { adminTab = 'cargarreceta'; }}
          >
            <span class="material-symbols-outlined subtab-icon">upload_file</span> Carga .config
          </button>
          <button
            class="vectorizacion-subtab-btn"
            class:active={adminTab === 'modelos'}
            onclick={() => { adminTab = 'modelos'; cargarModelos(); }}
            style="margin-left: auto;"
          >
            <span class="material-symbols-outlined subtab-icon">psychology</span> Modelos
          </button>
        </div>

        <!-- Bases: listado de las existentes (izquierda) + formulario para crear una, que se abre
             con el botón Crear (derecha). Solo crea la base; el chatbot se crea en su pestaña. -->
        {#if adminTab === 'bases'}
        <div class="crear-grid" class:con-crear={crearBaseAbierta}>
          <div class="modelos-wrap">
            <div class="seccion-header">
              <h3><span class="material-symbols-outlined section-icon-h3">folder</span> Bases de Conocimiento</h3>
              <button
                class="vectorizacion-action-btn crear-abrir-btn"
                class:activo={crearBaseAbierta}
                aria-expanded={crearBaseAbierta}
                title={crearBaseAbierta ? 'Ocultar el formulario de crear' : 'Crear una base de conocimiento nueva'}
                onclick={() => { crearBaseAbierta = !crearBaseAbierta; }}
              >
                <span class="material-symbols-outlined row-icon">add</span> Crear
              </button>
              <button onclick={cargarContextosVectorizacion} class="vectorizacion-action-btn" disabled={cargandoVectorizacionContextos} aria-label="Recargar bases" title="Recargar bases">
                <span class="material-symbols-outlined row-icon">autorenew</span>
              </button>
            </div>
            <p style="color: rgba(255,255,255,0.7); font-size: 0.9rem; margin: 0.25rem 0 1rem 0; line-height: 1.5;">
              Listado de bases de conocimiento existentes en el ambiente <strong>{AMBIENTE_LABEL}</strong>. Cada base tiene sus propios documentos: da clic en sus <strong>docs</strong> para verlos, agregar o borrar.
            </p>

            {#if cargandoVectorizacionContextos}
              <p style="color: rgba(255,255,255,0.6); font-size: 0.9rem; padding: 1rem 0;">⟳ Cargando bases...</p>
            {:else if vectorizacionContextos.length === 0}
              <p style="color: rgba(255,255,255,0.6); font-size: 0.9rem; padding: 1rem 0;">No hay bases de conocimiento disponibles.</p>
            {:else}
              <div class="contextos-table">
                {#each vectorizacionContextos as ctx (ctx.nombre)}
                  <div class="contexto-row" class:base-default={ctx.nombre === lightbotGuardado.contexto}>
                    <span class="contexto-nombre">
                      {#if ctx.nombre === lightbotGuardado.contexto}
                        <span class="material-symbols-outlined" style="font-size:18px; color:#ffd75e; font-variation-settings: 'FILL' 1, 'wght' 500, 'GRAD' 0, 'opsz' 20; vertical-align:middle; margin-right:4px;" title="Base default actual">star</span>
                      {/if}
                      {ctx.nombre}
                    </span>
                    <!-- La pastilla abre los documentos de la base, también si está vacía:
                         ahí mismo se le agregan. -->
                    {#if typeof vectorizacionDocCounts[ctx.nombre] === 'number'}
                      <button
                        class="base-doc-count base-doc-count-btn"
                        title="Ver, agregar o borrar los documentos de esta base"
                        aria-haspopup="dialog"
                        onclick={() => abrirDocsDeBase(ctx.nombre)}
                      >
                        <span class="material-symbols-outlined" style="font-size:14px; vertical-align:middle; margin-right:3px;">description</span>
                        {vectorizacionDocCounts[ctx.nombre]} {vectorizacionDocCounts[ctx.nombre] === 1 ? 'doc' : 'docs'}
                      </button>
                    {:else}
                      <span class="base-doc-count" title="Documentos en esta base">
                        {#if vectorizacionDocCounts[ctx.nombre] === 'error'}
                          <span style="color:#fca5a5;">— docs ?</span>
                        {:else}
                          <span class="material-symbols-outlined receta-spin" style="font-size:14px; vertical-align:middle;">progress_activity</span>
                        {/if}
                      </span>
                    {/if}
                    <button
                      class="contexto-borrar-btn"
                      title="Borrar base de conocimiento"
                      disabled={cargandoBorrarContexto}
                      onclick={() => { contextoABorrar = ctx.nombre; mostrarConfirmacionBorrar = true; }}
                    >
                      <span class="material-symbols-outlined row-icon">delete</span>
                    </button>
                  </div>
                {/each}
              </div>
              {#if mensajeBorrarContexto}
                <p class="mensaje-contexto" class:success={mensajeBorrarContexto.includes('✅')} style="margin-top: 0.5rem; margin-bottom: 0.5rem;">
                  {#if mensajeBorrarContexto.startsWith('✅')}
                    <span class="material-symbols-outlined success-icon">check_circle</span>
                    {mensajeBorrarContexto.replace(/^✅\s*/, '')}
                  {:else}
                    {mensajeBorrarContexto}
                  {/if}
                </p>
              {/if}
              <p style="color: rgba(255,255,255,0.5); font-size: 0.8rem; margin-top: 0.75rem;">
                Total: {vectorizacionContextos.length}
              </p>
            {/if}
          </div>
          {#if crearBaseAbierta}
          <div class="lightbot-wrap">
            <div class="seccion-header">
              <h3><span class="material-symbols-outlined section-icon-h3">add_circle</span> Crear nueva base de conocimiento</h3>
              <button class="crear-cerrar-btn" aria-label="Cerrar" title="Cerrar" onclick={() => { crearBaseAbierta = false; }}>
                <span class="material-symbols-outlined">close</span>
              </button>
            </div>
            <p class="lightbot-desc">Crea una base de conocimiento vacía. Después agrégale documentos desde el listado, con su botón de <strong>docs</strong>, y elígela al crear un chatbot en la pestaña <strong>Chatbot</strong>.</p>

            <div class="crear-contexto-form" style="margin-top: 1rem; flex-direction: column; align-items: stretch; max-width: 480px;">
              <div class="form-field">
                <label for="crear-base-embedding">
                  Modelo de Embedding
                  {#if cargandoModelosEmbedding}
                    <span style="font-size:0.75rem; color:#888; margin-left:8px;">(Cargando...)</span>
                  {/if}
                </label>
                {#if modelosEmbedding.length > 0}
                  <select
                    id="crear-base-embedding"
                    bind:value={nuevoContextoEmbedding}
                    onchange={() => aplicarChunkSugerido(nuevoContextoEmbedding)}
                    disabled={cargandoCrearContexto || recetaCargando}
                    class="contexto-input"
                    style="display: block; width: 100%;"
                  >
                    <option value="">-- Selecciona Modelo --</option>
                    {#each modelosEmbedding as emb (emb)}
                      <option value={emb}>{emb}</option>
                    {/each}
                  </select>
                {:else}
                  <input
                    id="crear-base-embedding"
                    type="text"
                    placeholder="ej: nomic-embed-text"
                    bind:value={nuevoContextoEmbedding}
                    disabled={cargandoCrearContexto || recetaCargando}
                    class="contexto-input"
                  />
                {/if}
              </div>

              <div class="form-field">
                <label for="crear-base-chunk">Medida Embedding</label>
                <input
                  id="crear-base-chunk"
                  type="number"
                  value={nuevoContextoChunkSize}
                  onchange={(e) => nuevoContextoChunkSize = e.target.value}
                  disabled={cargandoCrearContexto || recetaCargando}
                  class="contexto-input"
                  min="1"
                  style="-moz-appearance: textfield;"
                />
              </div>

              <div class="form-field">
                <label for="crear-base-nombre">Nombre que se generará</label>
                <input
                  id="crear-base-nombre"
                  type="text"
                  value={nombreContextoGenerado}
                  disabled
                  class="contexto-input"
                  style="opacity: 0.65; cursor: default;"
                />
              </div>

              <div style="display:flex; gap:0.6rem; flex-wrap:wrap;">
                <!-- Deshabilitado también mientras carga el listado: el nombre generado sale de ahí. -->
                <button
                  onclick={() => crearContexto()}
                  disabled={cargandoCrearContexto || recetaCargando || cargandoVectorizacionContextos || !nuevoContextoEmbedding.trim()}
                  class="crear-contexto-btn"
                  style="background: linear-gradient(135deg,#7c3aed,#a855f7); border-color:#7c3aed; display:inline-flex; align-items:center; gap:0.4rem;"
                >
                  {#if cargandoCrearContexto}
                    <span class="material-symbols-outlined receta-spin" style="font-size:18px; vertical-align:middle; font-variation-settings: 'FILL' 0, 'wght' 500, 'GRAD' 0, 'opsz' 20;">progress_activity</span>
                    Creando...
                  {:else}
                    <span class="material-symbols-outlined" style="font-size:18px; vertical-align:middle; font-variation-settings: 'FILL' 1, 'wght' 500, 'GRAD' 0, 'opsz' 20;">auto_awesome</span>
                    Crear
                  {/if}
                </button>
              </div>
            </div>

            {#if mensajeCrearContexto.startsWith('✅')}
              <p class="mensaje-contexto success" style="margin-top: 0.75rem;">
                <span class="material-symbols-outlined success-icon">check_circle</span>
                {mensajeCrearContexto.replace(/^✅\s*/, '')}
              </p>
            {:else if mensajeCrearContexto}
              <p class="crear-error">{mensajeCrearContexto}</p>
            {/if}
          </div>
          {/if}
        </div>
        {/if}

        <!-- Chatbot: el chatbot del ambiente (izquierda) + un formulario a la derecha que sirve
             para crearlo (botón Crear, en blanco) o para editarlo (botón Editar, con lo guardado).
             Se crea aparte de la base: aquí solo se elige una que ya exista. -->
        {#if adminTab === 'chatbot'}
        <div class="crear-grid" class:con-crear={formChatbotAbierto}>
          <div class="modelos-wrap">
            <div class="seccion-header">
              <h3><span class="material-symbols-outlined section-icon-h3">smart_toy</span> Chatbot</h3>
              <button
                class="vectorizacion-action-btn crear-abrir-btn"
                class:activo={formChatbotAbierto && !editandoChatbot}
                aria-expanded={formChatbotAbierto && !editandoChatbot}
                title={formChatbotAbierto && !editandoChatbot ? 'Ocultar el formulario de crear' : 'Crear un chatbot nuevo'}
                disabled={chatbotCargando || recetaCargando}
                onclick={() => alternarCrearChatbot()}
              >
                <span class="material-symbols-outlined row-icon">add</span> Crear
              </button>
              <button onclick={() => { cargarLightbotDefaults(); cargarContextosVectorizacion(); }} class="vectorizacion-action-btn" disabled={lightbotCargando || cargandoVectorizacionContextos} aria-label="Recargar chatbot" title="Recargar chatbot">
                <span class="material-symbols-outlined row-icon">autorenew</span>
              </button>
            </div>
            <p style="color: rgba(255,255,255,0.7); font-size: 0.9rem; margin: 0.25rem 0 1rem 0; line-height: 1.5;">
              Chatbot existente en el ambiente <strong>{AMBIENTE_LABEL}</strong>. Hay uno solo por ambiente.
            </p>

            {#if lightbotCargando}
              <p style="color: rgba(255,255,255,0.6); font-size: 0.9rem; padding: 1rem 0;">⟳ Cargando chatbot...</p>
            {:else if lightbotErrorCargar}
              <p class="crear-error">❌ {lightbotErrorCargar}</p>
            {:else if !lightbotGuardado.contexto}
              <p style="color: rgba(255,255,255,0.6); font-size: 0.9rem; padding: 1rem 0;">No hay chatbot creado todavía.</p>
            {:else}
              <div class="chatbot-item">
                <div class="chatbot-ficha">
                  <span class="chatbot-ficha-etiqueta">Nombre</span>
                  <span class="chatbot-ficha-valor chatbot-ficha-base">{lightbotGuardado.nombre}</span>
                  <span class="chatbot-ficha-etiqueta">Base de conocimiento</span>
                  <span class="chatbot-ficha-valor">{lightbotGuardado.contexto}</span>
                  <span class="chatbot-ficha-etiqueta">Modelo LLM</span>
                  <span class="chatbot-ficha-valor">{lightbotGuardado.modelo}</span>
                  <span class="chatbot-ficha-etiqueta">Historial</span>
                  <span class="chatbot-ficha-valor">{lightbotGuardado.historial === 0 ? 'Sin historial' : `${lightbotGuardado.historial} turnos`}</span>
                </div>
                <button
                  class="vectorizacion-action-btn crear-abrir-btn chatbot-editar-btn"
                  class:activo={formChatbotAbierto && editandoChatbot}
                  aria-expanded={formChatbotAbierto && editandoChatbot}
                  title={formChatbotAbierto && editandoChatbot ? 'Ocultar el formulario de editar' : 'Editar este chatbot'}
                  disabled={chatbotCargando || recetaCargando}
                  onclick={() => alternarEditarChatbot()}
                >
                  <span class="material-symbols-outlined row-icon">edit</span> Editar
                </button>
              </div>
              {#if baseDelChatbotFalta}
                <p class="chatbot-aviso">
                  <span class="material-symbols-outlined">warning</span>
                  La base de este chatbot ya no existe. Edítalo y elige otra base.
                </p>
              {/if}
            {/if}
          </div>
          {#if formChatbotAbierto}
          <div class="lightbot-wrap">
            <div class="seccion-header">
              {#if editandoChatbot}
                <h3><span class="material-symbols-outlined section-icon-h3">edit</span> Editar chatbot</h3>
              {:else}
                <h3><span class="material-symbols-outlined section-icon-h3">add_circle</span> Crear nuevo chatbot</h3>
              {/if}
              <button class="crear-cerrar-btn" aria-label="Cerrar" title={editandoChatbot ? 'Cerrar sin guardar' : 'Cerrar'} onclick={() => cerrarFormChatbot()}>
                <span class="material-symbols-outlined">close</span>
              </button>
            </div>
            {#if editandoChatbot}
              <p class="lightbot-desc">Cambia el nombre, la base de conocimiento, el modelo LLM, el historial o el mensaje inicial del chatbot de este ambiente.</p>
            {:else}
              <p class="lightbot-desc">Crea el chatbot de este ambiente con una base de conocimiento que ya exista. Reemplaza al actual.</p>
            {/if}

            <div class="crear-contexto-form" style="margin-top: 1rem; flex-direction: column; align-items: stretch; max-width: 480px;">
              <div class="form-field">
                <label for="crear-chatbot-nombre">Nombre</label>
                <input id="crear-chatbot-nombre" type="text" maxlength="60" placeholder={CHATBOT_NOMBRE_DEFAULT} bind:value={lightbotNombre} disabled={chatbotCargando || recetaCargando} class="contexto-input" />
                <span class="crear-ayuda">Es el título que muestra el widget del chat.</span>
              </div>

              <div class="form-field">
                <label for="crear-chatbot-base">
                  Base de Conocimiento
                  {#if cargandoVectorizacionContextos}
                    <span style="font-size:0.75rem; color:#888; margin-left:8px;">(Cargando...)</span>
                  {/if}
                </label>
                <select
                  id="crear-chatbot-base"
                  bind:value={lightbotContexto}
                  disabled={chatbotCargando || recetaCargando}
                  class="contexto-input"
                  style="display: block; width: 100%;"
                >
                  <option value="">-- Selecciona Base --</option>
                  {#each vectorizacionContextos as ctx (ctx.nombre)}
                    <option value={ctx.nombre}>{ctx.nombre}{etiquetaDocsDeBase(ctx)}</option>
                  {/each}
                </select>
                {#if vectorizacionContextosListo && vectorizacionContextos.length === 0}
                  <span class="crear-ayuda">No hay bases de conocimiento. Crea una en la pestaña <strong>Bases</strong>.</span>
                {/if}
              </div>

              <div class="form-field">
                <label for="crear-chatbot-llm">Modelo LLM</label>
                <select id="crear-chatbot-llm" bind:value={lightbotModelo} disabled={chatbotCargando || recetaCargando} class="contexto-input" style="display:block; width:100%;">
                  <optgroup label="Ollama">
                    {#each MODELOS as m}
                      <option value={m}>{m}</option>
                    {/each}
                  </optgroup>
                  <optgroup label="OpenAI">
                    {#each MODELOS_OPENAI as m}
                      <option value={m}>{m.replace('gpt-', '')}</option>
                    {/each}
                  </optgroup>
                </select>
              </div>

              <div class="form-field">
                <label for="crear-chatbot-historial">Historial (Turnos)</label>
                <select id="crear-chatbot-historial" bind:value={lightbotHistorial} disabled={chatbotCargando || recetaCargando} class="contexto-input" style="display:block; width:100%;">
                  {#each [0, 1, 2, 3, 5, 10, 15, 20] as n}
                    <option value={n}>{n === 0 ? 'Sin historial' : `${n} turnos`}</option>
                  {/each}
                </select>
              </div>

              <div class="form-field">
                <label for="crear-chatbot-saludo">Mensaje inicial</label>
                <textarea id="crear-chatbot-saludo" rows="3" maxlength="400" placeholder={CHATBOT_SALUDO_DEFAULT} bind:value={lightbotMensajeInicial} disabled={chatbotCargando || recetaCargando} class="contexto-input" style="resize: vertical; font-family: inherit; line-height: 1.4;"></textarea>
                <span class="crear-ayuda">Lo primero que dice el chatbot al abrirse.</span>
              </div>

              <div style="display:flex; gap:0.6rem; flex-wrap:wrap;">
                <button
                  onclick={() => guardarChatbot()}
                  disabled={chatbotCargando || recetaCargando || !chatbotBaseElegida || !lightbotModelo}
                  class="crear-contexto-btn"
                  title={editandoChatbot ? 'Guarda estos cambios en el chatbot' : 'Crea el chatbot con esta configuración'}
                  style="background: linear-gradient(135deg,#7c3aed,#a855f7); border-color:#7c3aed; display:inline-flex; align-items:center; gap:0.4rem;"
                >
                  {#if chatbotCargando}
                    <span class="material-symbols-outlined receta-spin" style="font-size:18px; vertical-align:middle; font-variation-settings: 'FILL' 0, 'wght' 500, 'GRAD' 0, 'opsz' 20;">progress_activity</span>
                    {editandoChatbot ? 'Actualizando...' : 'Creando...'}
                  {:else if editandoChatbot}
                    <span class="material-symbols-outlined" style="font-size:18px; vertical-align:middle; font-variation-settings: 'FILL' 0, 'wght' 600, 'GRAD' 0, 'opsz' 20;">check</span>
                    Actualizar
                  {:else}
                    <span class="material-symbols-outlined" style="font-size:18px; vertical-align:middle; font-variation-settings: 'FILL' 1, 'wght' 500, 'GRAD' 0, 'opsz' 20;">auto_awesome</span>
                    Crear
                  {/if}
                </button>

                <!-- Con "Actualizar" al lado, un "Guardar" a secas se confundiría con guardar los
                     cambios: este botón solo descarga el archivo .config. -->
                <button
                  onclick={() => guardarReceta()}
                  disabled={chatbotCargando || recetaCargando || !chatbotBaseElegida || !lightbotModelo}
                  class="crear-contexto-btn"
                  title="Descarga esta configuración como archivo .config (no cambia el chatbot)"
                  style="background:#198754; border-color:#198754; display:inline-flex; align-items:center; gap:0.4rem;"
                >
                  <span class="material-symbols-outlined" style="font-size:18px; vertical-align:middle; font-variation-settings: 'FILL' 0, 'wght' 500, 'GRAD' 0, 'opsz' 20;">save</span>
                  Guardar .config
                </button>
              </div>
            </div>

            {#if chatbotMensaje}
              <p class="mensaje-contexto success" style="margin-top: 0.75rem;">
                <span class="material-symbols-outlined success-icon">check_circle</span>
                {chatbotMensaje.replace(/^✅\s*/, '')}
              </p>
            {/if}
            {#if chatbotError}
              <p class="crear-error">{chatbotError}</p>
            {/if}
          </div>
          {/if}
        </div>
        {/if}

        <!-- Modelos -->
        {#if adminTab === 'modelos'}
        <div class="modelos-wrap">
          <div class="seccion-header">
            <h3><span class="material-symbols-outlined section-icon-h3">psychology</span> Modelos Disponibles</h3>
            <button onclick={cargarModelos} class="vectorizacion-action-btn" disabled={cargandoModelos}>
              <span class="material-symbols-outlined row-icon">recycling</span> Recargar
            </button>
          </div>

          {#if cargandoModelos}
            <p style="color: rgba(255,255,255,0.6); font-size: 0.9rem; padding: 1rem 0;">⏳ Cargando modelos...</p>
          {:else if errorModelos}
            <p style="color: #fff; font-size: 0.9rem; padding: 1rem; background: rgba(200,40,40,0.9); border-radius: 4px; line-height: 1.5; font-weight: 500;">{errorModelos}</p>
          {:else if modelosDisponibles.length === 0}
            <p style="color: rgba(255,255,255,0.6); font-size: 0.9rem; padding: 1rem 0;">No hay modelos disponibles</p>
          {:else}
            <div class="modelos-grid">
              {#each modelosDisponibles as modelo (modelo)}
                <button
                  class="modelo-card"
                  class:active={modeloSeleccionado === modelo}
                  onclick={() => { modeloSeleccionado = modelo; cargarInfoModelo(modelo); }}
                >
                  <span class="modelo-nombre">{modelo}</span>
                </button>
              {/each}
            </div>
          {/if}

          {#if modeloSeleccionado && infoModeloSeleccionado}
            <div class="modelo-detalle">
              <h4>📋 Detalles de <strong>"{modeloSeleccionado}"</strong></h4>
              {#if cargandoInfoModelo}
                <p style="color: rgba(255,255,255,0.6); font-size: 0.9rem;">⏳ Cargando información...</p>
              {:else}
                <div class="modelo-propiedades">
                  {#each Object.entries(infoModeloSeleccionado) as [key, value]}
                    <div class="propiedad-item">
                      <span class="propiedad-key">{key}:</span>
                      <span class="propiedad-value">{typeof value === 'object' ? JSON.stringify(value) : String(value)}</span>
                    </div>
                  {/each}
                </div>
              {/if}
            </div>
          {/if}
        </div>
        {/if}

        <!-- Alias de modelos de embedding -->
        {#if adminTab === 'alias'}
        <div class="modelos-wrap" style="margin-top: 2rem;">
          <div class="seccion-header">
            <h3>🏷️ Alias de Modelos de Embedding</h3>
            <button onclick={cargarModelosEmbedding} class="vectorizacion-action-btn" disabled={cargandoModelosEmbedding}>
              <span class="material-symbols-outlined row-icon">recycling</span> Recargar
            </button>
          </div>
          <p style="color: rgba(255,255,255,0.7); font-size: 0.9rem; margin: 0.25rem 0 1rem 0; line-height: 1.5;">
            Cada contexto se nombra como <code style="background:rgba(0,0,0,0.25); padding:2px 6px; border-radius:4px;">mide-&lt;alias&gt;-&lt;chunk&gt;</code>.
            Si dejas el alias vacío se usa la regla por defecto (texto antes del primer <code>-</code>, <code>_</code> o <code>:</code>),
            lo cual puede causar colisiones entre modelos parecidos. Edita el alias para evitarlas.
          </p>

          {#if cargandoModelosEmbedding}
            <p style="color: rgba(255,255,255,0.6); font-size: 0.9rem; padding: 1rem 0;">⏳ Cargando modelos de embedding...</p>
          {/if}

          {#snippet filaAlias(modelo, origen)}
            <div class="alias-row">
              <div class="alias-modelo">
                <span class="alias-modelo-nombre">{modelo}</span>
                <span class="alias-modelo-origen" data-origen={origen}>{origen}</span>
              </div>
              <input
                type="text"
                class="alias-input"
                placeholder={modelo.split(/[-:_\s]/)[0].toLowerCase()}
                value={MODELO_ALIAS[modelo] ?? ''}
                oninput={(e) => { MODELO_ALIAS[modelo] = e.currentTarget.value; guardarAlias(); }}
              />
              <span class="alias-preview">→ mide-<strong>{aliasModeloEmbedding(modelo)}</strong>-1500</span>
            </div>
          {/snippet}

          <div class="alias-grid">
            {#if modelosEmbedding.length > 0}
              <div class="alias-grupo">
                <h4 class="alias-grupo-titulo">🦙 Ollama (locales)</h4>
                {#each modelosEmbedding as modelo (modelo)}
                  {@render filaAlias(modelo, 'ollama')}
                {/each}
              </div>
            {/if}

            <div class="alias-grupo">
              <h4 class="alias-grupo-titulo">☁️ OpenAI</h4>
              {#each MODELOS_EMBEDDING_OPENAI as modelo (modelo)}
                {@render filaAlias(modelo, 'openai')}
              {/each}
            </div>

            {#if Object.keys(MODELO_ALIAS).filter(m => !modelosEmbedding.includes(m) && !MODELOS_EMBEDDING_OPENAI.includes(m)).length > 0}
              <div class="alias-grupo">
                <h4 class="alias-grupo-titulo">📌 Otros (configurados manualmente)</h4>
                {#each Object.keys(MODELO_ALIAS).filter(m => !modelosEmbedding.includes(m) && !MODELOS_EMBEDDING_OPENAI.includes(m)) as modelo (modelo)}
                  {@render filaAlias(modelo, 'manual')}
                {/each}
              </div>
            {/if}
          </div>

          <p style="color: rgba(255,255,255,0.5); font-size: 0.8rem; margin-top: 1rem;">
            💾 Los cambios se guardan automáticamente en este navegador (localStorage).
          </p>
        </div>
        {/if}

        <!-- DefaultContext -->
        {#if adminTab === 'defaultcontext'}
        <div class="modelos-wrap">
          <div class="seccion-header">
            <h3><span class="material-symbols-outlined section-icon-h3">star</span> DefaultContext</h3>
            <button onclick={() => { cargarLightbotDefaults(); cargarContextlightDefaults(); }} class="vectorizacion-action-btn" disabled={lightbotCargando || contextlightCargando}>
              <span class="material-symbols-outlined row-icon">recycling</span> Recargar
            </button>
          </div>
          <p style="color: rgba(255,255,255,0.7); font-size: 0.9rem; margin: 0.25rem 0 1rem 0; line-height: 1.5;">
            Configuración activa en este ambiente para los embebidos. Se actualiza al crear o editar el chatbot, o al cargar una configuración desde <strong>.config</strong>.
          </p>

          <!-- Card: Chatbot -->
          <div style="padding:0.85rem 1rem; background:rgba(255,255,255,0.05); border:1px solid rgba(255,255,255,0.12); border-radius:8px; margin-bottom:0.75rem;">
            <p style="margin:0 0 0.55rem 0; display:flex; align-items:center; gap:0.4rem; color:rgba(255,255,255,0.7); font-size:0.78rem; font-weight:600; letter-spacing:0.05em; text-transform:uppercase;">
              <span class="material-symbols-outlined" style="font-size:18px; color:rgba(255,255,255,0.7); font-variation-settings: 'FILL' 0, 'wght' 500, 'GRAD' 0, 'opsz' 20;">smart_toy</span>
              Chatbot
            </p>
            {#if lightbotCargando}
              <p style="margin:0; color:rgba(255,255,255,0.6); font-size:0.85rem;">⟳ Cargando...</p>
            {:else if lightbotGuardado.contexto}
              <div style="display:grid; grid-template-columns: max-content 1fr; gap: 0.25rem 0.75rem; font-size: 0.88rem; color: rgba(255,255,255,0.9);">
                <span style="color: rgba(255,255,255,0.6);">Base:</span>
                <span style="font-weight: 600;">{lightbotGuardado.contexto}</span>
                <span style="color: rgba(255,255,255,0.6);">Modelo LLM:</span>
                <span>{lightbotGuardado.modelo}</span>
                <span style="color: rgba(255,255,255,0.6);">Historial:</span>
                <span>{lightbotGuardado.historial === 0 ? 'Sin historial' : `${lightbotGuardado.historial} turnos`}</span>
              </div>
            {:else}
              <p style="margin:0; color:rgba(255,255,255,0.5); font-style:italic; font-size:0.9rem;">— Sin configurar — crea un chatbot o carga una configuración desde <strong>.config</strong>.</p>
            {/if}
          </div>

          <!-- Card: Admin -->
          <div style="padding:0.85rem 1rem; background:rgba(255,255,255,0.05); border:1px solid rgba(255,255,255,0.12); border-radius:8px;">
            <p style="margin:0 0 0.55rem 0; display:flex; align-items:center; gap:0.4rem; color:rgba(255,255,255,0.7); font-size:0.78rem; font-weight:600; letter-spacing:0.05em; text-transform:uppercase;">
              <span class="material-symbols-outlined" style="font-size:18px; color:rgba(255,255,255,0.7); font-variation-settings: 'FILL' 0, 'wght' 500, 'GRAD' 0, 'opsz' 20;">dashboard_2_gear</span>
              Admin
            </p>
            {#if contextlightCargando}
              <p style="margin:0; color:rgba(255,255,255,0.6); font-size:0.85rem;">⟳ Cargando...</p>
            {:else if contextlightGuardado.contexto}
              <div style="display:grid; grid-template-columns: max-content 1fr; gap: 0.25rem 0.75rem; font-size: 0.88rem; color: rgba(255,255,255,0.9);">
                <span style="color: rgba(255,255,255,0.6);">Base:</span>
                <span style="font-weight: 600;">{contextlightGuardado.contexto}</span>
              </div>
            {:else}
              <p style="margin:0; color:rgba(255,255,255,0.5); font-style:italic; font-size:0.9rem;">— Sin configurar — crea un chatbot o carga una configuración desde <strong>.config</strong>.</p>
            {/if}
          </div>

          {#if lightbotErrorCargar || contextlightErrorCargar}
            <p style="color: #fff; font-size: 0.85rem; padding: 0.6rem 0.9rem; background: rgba(200,40,40,0.9); border-radius: 6px; margin-top: 0.75rem; font-weight: 500;">
              ❌ {lightbotErrorCargar || contextlightErrorCargar}
            </p>
          {/if}
        </div>
        {/if}

        <!-- Cargar Receta -->
        {#if adminTab === 'cargarreceta'}
        <div class="modelos-wrap">
          <div class="seccion-header">
            <h3><span class="material-symbols-outlined section-icon-h3">upload_file</span> .config.</h3>
          </div>

          <div class="lightbot-field" style="max-width: 480px; margin-top: 1rem;">
            <input
              id="cargar-receta-archivo"
              type="file"
              accept="application/json,.json"
              disabled={recetaCargando}
              onchange={(e) => { cargarRecetaDesdeArchivo(e.target.files?.[0]); e.target.value = ''; }}
              style="color: rgba(255,255,255,0.85); font-size: 0.9rem;"
            />
          </div>

          {#if recetaCargadaInfo}
            <div style="margin-top: 1rem; padding: 0.85rem 1rem; background: rgba(0,0,0,0.25); border: 1px solid rgba(255,255,255,0.12); border-radius: 8px; max-width: 560px;">
              <p style="margin: 0 0 0.5rem 0; color: rgba(255,255,255,0.7); font-size: 0.78rem; font-weight: 600; letter-spacing: 0.05em; text-transform: uppercase;">Configuración cargada</p>
              <div style="display:grid; grid-template-columns: max-content 1fr; gap: 0.3rem 0.75rem; font-size: 0.85rem; color: rgba(255,255,255,0.9);">
                <span style="color: rgba(255,255,255,0.6);">Nombre:</span>
                <span style="font-weight: 600;">{recetaCargadaInfo.nombre}</span>
                <span style="color: rgba(255,255,255,0.6);">Embedding:</span>
                <span>{recetaCargadaInfo.embedding_model}</span>
                <span style="color: rgba(255,255,255,0.6);">Chunk size:</span>
                <span>{recetaCargadaInfo.chunk_size}</span>
                <span style="color: rgba(255,255,255,0.6);">Modelo LLM:</span>
                <span>{recetaCargadaInfo.modelo_llm}</span>
                <span style="color: rgba(255,255,255,0.6);">Historial:</span>
                <span>{recetaCargadaInfo.historial === 0 ? 'Sin historial' : `${recetaCargadaInfo.historial} turnos`}</span>
                {#if recetaCargadaInfo.generado}
                  <span style="color: rgba(255,255,255,0.6);">Generada:</span>
                  <span style="font-size: 0.78rem; color: rgba(255,255,255,0.65);">{new Date(recetaCargadaInfo.generado).toLocaleString('es-MX')}</span>
                {/if}
              </div>
            </div>
          {/if}

          {#if recetaCargando}
            <p style="color: rgba(255,255,255,0.85); font-size: 0.9rem; margin-top: 0.75rem; display:flex; align-items:center; gap:0.5rem;">
              <span class="material-symbols-outlined receta-spin" style="font-size:18px; vertical-align:middle; font-variation-settings: 'FILL' 0, 'wght' 500, 'GRAD' 0, 'opsz' 20;">progress_activity</span>
              Ejecutando configuración...
            </p>
          {/if}

          {#if recetaPendiente}
            <div style="margin-top: 0.75rem; padding: 0.9rem 1rem; background: rgba(245, 158, 11, 0.12); border: 1px solid rgba(245, 158, 11, 0.5); border-radius: 8px;">
              <p style="color: #fbbf24; font-weight: 600; margin: 0 0 0.5rem 0; display:flex; align-items:center; gap:0.4rem;">
                <span class="material-symbols-outlined" style="font-size:20px; color:#fbbf24; font-variation-settings: 'FILL' 1, 'wght' 500, 'GRAD' 0, 'opsz' 20;">warning</span>
                Advertencias en la configuración "{recetaPendiente.nombre}"
              </p>
              <ul style="color: rgba(255,255,255,0.85); font-size: 0.88rem; margin: 0 0 0.75rem 1.25rem; padding: 0; line-height: 1.5;">
                {#each recetaPendiente.advertencias as adv}
                  <li>{adv}</li>
                {/each}
              </ul>
              <p style="color: rgba(255,255,255,0.7); font-size: 0.82rem; margin: 0 0 0.75rem 0;">
                Si continúas, el API podría rechazar la operación con un error en runtime.
              </p>
              <div style="display:flex; gap:0.5rem; flex-wrap:wrap;">
                <button class="vectorizacion-action-btn" style="background:#6b7280; border-color:#6b7280;" onclick={cancelarRecetaPendiente}>Cancelar</button>
                <button class="vectorizacion-action-btn" style="background:#dc2626; border-color:#dc2626;" onclick={forzarEjecutarReceta} disabled={recetaCargando}>Ejecutar de todos modos</button>
              </div>
            </div>
          {/if}

          {#if cargarRecetaError}
            <p style="color: #fff; font-size: 0.9rem; padding: 0.6rem 0.9rem; background: rgba(200,40,40,0.9); border-radius: 6px; margin-top: 0.75rem; font-weight: 500;">{cargarRecetaError}</p>
          {/if}

          {#if cargarRecetaMensaje && !recetaCargando}
            <p style="color: #4ade80; font-size: 0.9rem; font-weight: 500; margin-top: 0.75rem; display:flex; align-items:center; gap:0.4rem;">
              {#if cargarRecetaMensaje.startsWith('✅')}
                <span class="material-symbols-outlined success-icon" style="color:#4ade80;">check_circle</span>
                {cargarRecetaMensaje.replace(/^✅\s*/, '')}
              {:else}
                {cargarRecetaMensaje}
              {/if}
            </p>
          {/if}
        </div>
        {/if}
      </div>
    </main>
  {/if}
</div>
{/if}

<style>
  /* ── 404 de fallback de embeds ──────── */
  .embed-404 {
    min-height: 100dvh;
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 1.5rem;
    background: #f0f2f5;
    font-family: 'Inter', system-ui, -apple-system, sans-serif;
  }
  .embed-404-card {
    max-width: 480px;
    width: 100%;
    background: #fff;
    border: 1px solid #e0e0e0;
    border-radius: 12px;
    padding: 2rem 1.75rem;
    box-shadow: 0 4px 18px rgba(0,0,0,0.06);
    text-align: center;
    color: #1a1a2e;
  }
  .embed-404-code {
    font-size: 3.5rem;
    font-weight: 700;
    color: #c8102e;
    line-height: 1;
    margin-bottom: 0.75rem;
  }
  .embed-404-card h1 {
    font-size: 1.15rem;
    margin-bottom: 0.75rem;
  }
  .embed-404-card p {
    font-size: 0.9rem;
    color: #4b5563;
    line-height: 1.5;
    margin: 0.5rem 0;
  }
  .embed-404-path {
    display: inline-block;
    background: #f0f2f5;
    border: 1px solid #e0e0e0;
    border-radius: 6px;
    padding: 0.4rem 0.7rem;
    margin: 0.6rem 0;
    font-size: 0.8rem;
    color: #1a1a2e;
    word-break: break-all;
  }
  .embed-404-hint {
    color: #6b7280 !important;
    font-size: 0.8rem !important;
    margin-top: 1rem !important;
  }
  .embed-404-link {
    display: inline-block;
    margin-top: 1rem;
    padding: 0.45rem 1rem;
    background: #5b6abf;
    color: #fff;
    text-decoration: none;
    border-radius: 18px;
    font-size: 0.85rem;
    font-weight: 500;
    box-shadow: 0 2px 8px rgba(91, 106, 191, 0.35);
    transition: background 0.15s, transform 0.15s;
  }
  .embed-404-link:hover {
    background: #4a59a8;
    transform: scale(1.02);
  }

  :global(*, *::before, *::after) {
    box-sizing: border-box;
    margin: 0;
    padding: 0;
  }

  :global(body) {
    font-family: 'Inter', system-ui, -apple-system, sans-serif;
    height: 100dvh;
    overflow: hidden;
  }

  :global(#app) {
    height: 100dvh;
    display: flex;
    flex-direction: column;
  }

  .app {
    display: flex;
    flex-direction: column;
    height: 100dvh;
    background: linear-gradient(160deg, #6b0016 0%, #a80028 30%, #c8102e 60%, #e0154a 100%);
    transition: background 0.5s ease;
  }

  .app.vectorizacion {
    background: linear-gradient(160deg, #ffaa00 0%, #ffc040 40%, #ffe8a0 75%, #ffffff 100%);
  }

  /* Textos del contenido en modo Construcción → azul marino */
  .app.vectorizacion .seccion-header h3,
  .app.vectorizacion .contextos-table-wrap h3,
  .app.vectorizacion .crear-contexto-wrap h3 {
    color: #0a1a3a;
  }

  .app.vectorizacion .contexto-nombre {
    color: #0a1a3a;
  }

  .app.vectorizacion .contexto-row {
    background: rgba(10, 26, 58, 0.08);
    border-left-color: rgba(10, 26, 58, 0.4);
  }

  .app.vectorizacion .contexto-row:hover {
    background: rgba(10, 26, 58, 0.15);
    border-left-color: rgba(10, 26, 58, 0.7);
  }

  .app.vectorizacion .form-field label {
    color: rgba(10, 26, 58, 0.7);
  }

  .app.vectorizacion .field-hint {
    color: rgba(10, 26, 58, 0.55);
  }

  .app.vectorizacion .contexto-input {
    color: #0a1a3a;
    background: rgba(10, 26, 58, 0.15);
    border-color: #0b1f4a;
    border-width: 2px;
  }

  .app.vectorizacion .contexto-input::placeholder {
    color: rgba(10, 26, 58, 0.5);
  }

  .app.vectorizacion .contexto-input:focus {
    border-color: #0a1a3a;
    background: rgba(10, 26, 58, 0.2);
    box-shadow: 0 0 0 3px rgba(10, 26, 58, 0.1);
  }

  .app.vectorizacion .contexto-select {
    color: #0a1a3a;
    background: rgba(10, 26, 58, 0.15);
    border-color: #0b1f4a;
    border-width: 2px;
  }

  .app.vectorizacion .contexto-select:focus {
    outline: none;
    border-color: #0a1a3a;
    background: rgba(10, 26, 58, 0.2);
    box-shadow: 0 0 0 3px rgba(10, 26, 58, 0.1);
  }

  .app.vectorizacion .contexto-select option {
    background: #0b1f4a;
    color: #fff;
  }

  .app.vectorizacion .contextos-table-wrap,
  .app.vectorizacion .crear-contexto-wrap {
    background: rgba(255, 255, 255, 0.35);
    border-color: #0b1f4a;
  }

  .app.vectorizacion .crear-contexto-btn {
    background: rgba(10, 50, 160, 0.75);
    border-color: rgba(10, 50, 160, 0.9);
    color: #fff;
  }

  .app.vectorizacion .crear-contexto-btn:hover:not(:disabled) {
    background: rgba(10, 50, 160, 0.95);
    border-color: #0a32a0;
  }

  .app.vectorizacion .vectorizacion-subtabs {
    background: #0b1f4a;
    border-color: rgba(255, 255, 255, 0.1);
  }

  .app.vectorizacion .vectorizacion-subtab-btn {
    color: rgba(255, 255, 255, 0.9);
  }

  .app.vectorizacion .vectorizacion-subtab-btn:hover:not(.active) {
    color: rgba(255, 255, 255, 0.85);
    background: rgba(255, 255, 255, 0.1);
  }

  .app.vectorizacion .subtab-arrow-indicator {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    color: #ffd75e;
    font-size: 1.6rem;
    font-weight: 900;
    line-height: 1;
    padding: 0 0.4rem;
    text-shadow: 0 0 8px rgba(255, 215, 94, 0.7);
    animation: subtab-arrow-pulse 1.2s ease-in-out infinite;
    user-select: none;
  }

  @keyframes subtab-arrow-pulse {
    0%, 100% { transform: translateX(0); opacity: 0.85; }
    50% { transform: translateX(4px); opacity: 1; }
  }

  .app.vectorizacion .vectorizacion-subtab-btn.active {
    background: #2952cc;
    color: #fff;
    box-shadow: 0 1px 6px rgba(10, 26, 80, 0.4);
  }

  .app.vectorizacion .vectorizacion-subtab-btn:disabled:not(.active) {
    opacity: 0.45;
    cursor: default;
  }

  .app.vectorizacion .vectorizacion-subtab-btn:disabled.active {
    opacity: 1;
    cursor: default;
  }

  .app.vectorizacion .header {
    background: #c8960a;
    backdrop-filter: none;
    -webkit-backdrop-filter: none;
    border-bottom-color: rgba(0, 0, 0, 0.15);
  }

  .app.vectorizacion .tab-btn {
    color: #0b1f4a;
  }

  .app.vectorizacion .tab-btn:hover:not(:disabled) {
    color: #0b1f4a;
    opacity: 0.75;
  }

  .app.vectorizacion .tab-btn.active {
    color: #0b1f4a;
    border-bottom-color: #0b1f4a;
  }

/* Construcción tab - navy blue text throughout */
  .app.vectorizacion {
    color: #0a1a3a;
  }

  .app.vectorizacion h2,
  .app.vectorizacion h3,
  .app.vectorizacion h4,
  .app.vectorizacion p,
  .app.vectorizacion label,
  .app.vectorizacion span {
    color: #0a1a3a;
  }

  .app.vectorizacion .context-select-wrap label {
    color: rgba(10, 26, 58, 0.7);
  }

  .app.vectorizacion .context-select-wrap select {
    color: #0a1a3a;
  }

  .app.vectorizacion .ctx-loading {
    color: rgba(10, 26, 58, 0.55);
  }

  /* Documentos subtab - same color scheme as Contextos */
  .app.vectorizacion .documentos-wrap,
  .app.vectorizacion .integrar-documento-wrap {
    background: rgba(255, 255, 255, 0.35);
    border-color: #0b1f4a;
  }

  .app.vectorizacion .documentos-wrap h3,
  .app.vectorizacion .integrar-documento-wrap h3,
  .app.vectorizacion .documentos-list-wrap h4 {
    color: #0a1a3a;
  }

  .app.vectorizacion .documentos-contexto-select {
    background: rgba(10, 26, 58, 0.08);
    border-color: rgba(10, 26, 58, 0.2);
  }

  .app.vectorizacion .documentos-contexto-select label {
    color: rgba(10, 26, 58, 0.7);
  }

  .app.vectorizacion .documentos-table {
    background: rgba(10, 26, 58, 0.08);
    border-color: rgba(10, 26, 58, 0.15);
  }

  .app.vectorizacion .documento-row {
    background: rgba(10, 26, 58, 0.08);
    border-left-color: rgba(10, 26, 58, 0.4);
  }

  .app.vectorizacion .documento-row:hover {
    background: rgba(10, 26, 58, 0.15);
  }

  .app.vectorizacion .documento-nombre {
    color: #0a1a3a;
  }

  .app.vectorizacion .documento-borrar-btn:hover:not(:disabled) {
    filter: brightness(1) drop-shadow(0 0 6px rgba(255, 200, 50, 0.9)) drop-shadow(0 0 12px rgba(255, 170, 0, 0.6));
    background: rgba(255, 80, 80, 0.18);
  }

  .app.vectorizacion .documento-input {
    color: #0a1a3a;
    background: rgba(10, 26, 58, 0.08);
    border-color: #0b1f4a;
  }

  .app.vectorizacion .documento-input::file-selector-button {
    background: rgba(10, 50, 160, 0.75);
    border-color: rgba(10, 50, 160, 0.9);
  }

  .app.vectorizacion .documento-input::file-selector-button:hover {
    background: rgba(10, 50, 160, 0.95);
  }

  .app.vectorizacion .integrar-documento-form small {
    color: rgba(10, 26, 58, 0.65);
  }

  .app.vectorizacion .integrar-documento-btn {
    background: rgba(10, 50, 160, 0.75);
    border-color: rgba(10, 50, 160, 0.9);
    color: #fff;
  }

  .app.vectorizacion .integrar-documento-btn:hover:not(:disabled) {
    background: rgba(10, 50, 160, 0.95);
    border-color: #0a32a0;
  }

  .app.vectorizacion .vectorizacion-action-btn {
    background: rgba(10, 26, 58, 0.12);
    border: 1px solid #0b1f4a;
    color: #0a1a3a;
  }

  .app.vectorizacion .vectorizacion-action-btn:hover:not(:disabled) {
    background: rgba(10, 26, 58, 0.22);
    border-color: #0b1f4a;
  }

  .app.admin {
    background: linear-gradient(160deg, #001a4d 0%, #003d99 30%, #0055cc 60%, #0077ff 100%);
  }

  /* ── Header ─────────────────────────────────────── */
  .header {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 1.5rem;
    padding: 1rem 1.5rem;
    background: rgba(0, 0, 0, 0.25);
    backdrop-filter: blur(12px);
    -webkit-backdrop-filter: blur(12px);
    border-bottom: 1px solid rgba(255, 255, 255, 0.12);
    flex-shrink: 0;
  }

  .header-left {
    display: flex;
    align-items: center;
    gap: 0.75rem;
  }

  .avatar {
    width: 44px;
    height: 44px;
    border-radius: 50%;
    background: rgba(255, 255, 255, 0.2);
    border: 2px solid rgba(255, 255, 255, 0.4);
    display: flex;
    align-items: center;
    justify-content: center;
    flex-shrink: 0;
  }

  .avatar-icon {
    font-size: 26px;
    color: #fff;
    font-variation-settings: 'FILL' 0, 'wght' 500, 'GRAD' 0, 'opsz' 24;
    line-height: 1;
  }

  .header-info {
    display: flex;
    flex-direction: column;
    gap: 2px;
  }

  .header-title {
    font-size: 1rem;
    font-weight: 700;
    color: #fff;
    letter-spacing: 0.01em;
  }

  .header-status {
    display: flex;
    align-items: center;
    gap: 5px;
    font-size: 0.75rem;
    color: rgba(255, 255, 255, 0.75);
    cursor: pointer;
    border-radius: 6px;
    padding: 2px 6px;
    transition: background 0.2s ease;
  }

  .header-status:hover {
    background: rgba(255, 255, 255, 0.12);
  }

  .status-dot {
    width: 7px;
    height: 7px;
    border-radius: 50%;
    background: #4ade80;
    box-shadow: 0 0 6px #4ade80;
    animation: pulse 2s ease-in-out infinite;
  }

  .status-dot.online {
    background: #4ade80;
    box-shadow: 0 0 6px #4ade80;
  }

  .status-dot.offline {
    background: #ef4444;
    box-shadow: 0 0 6px #ef4444;
    animation: none;
  }

  .status-dot.checking {
    background: #facc15;
    box-shadow: 0 0 6px #facc15;
    animation: pulse 1s ease-in-out infinite;
  }

  @keyframes pulse {
    0%, 100% { opacity: 1; }
    50% { opacity: 0.5; }
  }

  .header-logo {
    font-size: 1.25rem;
    font-weight: 800;
    color: rgba(255, 255, 255, 0.9);
    letter-spacing: 0.06em;
  }

  .header-center {
    flex: 1;
    display: flex;
    justify-content: center;
  }

  /* ── Chat body ───────────────────────────────────── */
  .chat-body {
    flex: 1;
    overflow-y: auto;
    padding: 1.5rem 1rem;
    scroll-behavior: smooth;
  }

  .chat-body::-webkit-scrollbar {
    width: 5px;
  }

  .chat-body::-webkit-scrollbar-thumb {
    background: rgba(255, 255, 255, 0.25);
    border-radius: 10px;
  }

  .messages {
    display: flex;
    flex-direction: column;
    gap: 1rem;
    max-width: 780px;
    margin: 0 auto;
  }

  /* ── Message rows ────────────────────────────────── */
  .message-row {
    display: flex;
    align-items: flex-end;
    gap: 0.5rem;
    animation: fadeUp 0.3s ease;
  }

  @keyframes fadeUp {
    from { opacity: 0; transform: translateY(10px); }
    to   { opacity: 1; transform: translateY(0); }
  }

  .message-row.user {
    flex-direction: row-reverse;
  }

  .bot-avatar {
    width: 34px;
    height: 34px;
    border-radius: 50%;
    background: rgba(255, 255, 255, 0.15);
    border: 1.5px solid rgba(255, 255, 255, 0.3);
    display: flex;
    align-items: center;
    justify-content: center;
    flex-shrink: 0;
    color: rgba(255, 255, 255, 0.85);
  }

  .bot-avatar svg {
    width: 18px;
    height: 18px;
  }

  .bubble-wrap {
    display: flex;
    flex-direction: column;
    gap: 3px;
    max-width: 72%;
  }

  .message-row.user .bubble-wrap {
    align-items: flex-end;
  }

  .bubble {
    padding: 0.75rem 1rem;
    border-radius: 18px;
    font-size: 0.9375rem;
    line-height: 1.55;
    word-break: break-word;
    white-space: pre-wrap;
  }

  /* Bot bubble */
  .message-row.bot .bubble {
    background: rgba(255, 255, 255, 0.15);
    backdrop-filter: blur(8px);
    -webkit-backdrop-filter: blur(8px);
    color: #fff;
    border-bottom-left-radius: 4px;
    border: 1px solid rgba(255, 255, 255, 0.18);
  }

  /* User bubble */
  .message-row.user .bubble {
    background: #fff;
    color: #a80028;
    font-weight: 500;
    border-bottom-right-radius: 4px;
    box-shadow: 0 2px 12px rgba(0, 0, 0, 0.15);
  }

  .message-row.error .bubble {
    background: rgba(0, 0, 0, 0.3);
    border-color: rgba(255, 100, 100, 0.4);
    color: rgba(255, 200, 200, 0.9);
  }

  .time {
    font-size: 0.7rem;
    color: rgba(255, 255, 255, 0.5);
    padding: 0 4px;
  }

  /* ── Typing indicator ─────────────────────────────── */
  .bubble.typing {
    display: flex;
    align-items: center;
    gap: 5px;
    padding: 0.9rem 1.1rem;
    min-width: 60px;
  }

  .bubble.typing span {
    display: block;
    width: 7px;
    height: 7px;
    border-radius: 50%;
    background: rgba(255, 255, 255, 0.7);
    animation: bounce 1.2s ease-in-out infinite;
  }

  .bubble.typing span:nth-child(1) { animation-delay: 0s; }
  .bubble.typing span:nth-child(2) { animation-delay: 0.2s; }
  .bubble.typing span:nth-child(3) { animation-delay: 0.4s; }

  @keyframes bounce {
    0%, 60%, 100% { transform: translateY(0); }
    30%            { transform: translateY(-6px); }
  }

  /* ── Input area ──────────────────────────────────── */
  .input-container button {
    width: 38px;
    height: 38px;
    border-radius: 50%;
    border: none;
    background: rgba(255, 255, 255, 0.2);
    color: #fff;
    cursor: pointer;
    display: flex;
    align-items: center;
    justify-content: center;
    flex-shrink: 0;
    transition: background 0.2s ease, opacity 0.2s;
  }

  .input-container button:disabled {
    opacity: 0.35;
    cursor: not-allowed;
  }

  .input-container button:not(:disabled):hover {
    background: rgba(255, 255, 255, 0.35);
  }

  .reset-btn {
    background: rgba(255, 255, 255, 0.08) !important;
  }

  .reset-btn:not(:disabled):hover {
    background: rgba(255, 100, 100, 0.3) !important;
  }

  .input-area {
    padding: 1rem 1rem 1.25rem;
    background: rgba(0, 0, 0, 0.2);
    backdrop-filter: blur(12px);
    -webkit-backdrop-filter: blur(12px);
    border-top: 1px solid rgba(255, 255, 255, 0.1);
    flex-shrink: 0;
  }

  .input-container {
    display: flex;
    align-items: flex-end;
    gap: 0.625rem;
    max-width: 780px;
    margin: 0 auto;
    background: rgba(255, 255, 255, 0.12);
    border: 1.5px solid rgba(255, 255, 255, 0.22);
    border-radius: 24px;
    padding: 0.5rem 0.5rem 0.5rem 1.25rem;
    transition: border-color 0.2s, background 0.2s;
  }

  .input-container:focus-within {
    border-color: rgba(255, 255, 255, 0.55);
    background: rgba(255, 255, 255, 0.18);
  }

  textarea {
    flex: 1;
    background: none;
    border: none;
    outline: none;
    font-family: inherit;
    font-size: 0.9375rem;
    color: #fff;
    resize: none;
    line-height: 1.5;
    max-height: 120px;
    overflow-y: auto;
    padding: 4px 0;
  }

  textarea::placeholder {
    color: rgba(255, 255, 255, 0.5);
  }

  textarea::-webkit-scrollbar { width: 3px; }
  textarea::-webkit-scrollbar-thumb { background: rgba(255,255,255,0.25); border-radius: 10px; }

  textarea:disabled {
    opacity: 0.6;
    cursor: not-allowed;
  }

  .input-container button {
    width: 42px;
    height: 42px;
    border-radius: 50%;
    border: none;
    background: #fff;
    color: #c8102e;
    cursor: pointer;
    display: flex;
    align-items: center;
    justify-content: center;
    flex-shrink: 0;
    transition: transform 0.15s, opacity 0.15s, background 0.15s;
    box-shadow: 0 2px 8px rgba(0,0,0,0.2);
  }

  .input-container button svg {
    width: 20px;
    height: 20px;
  }

  .input-container button:hover:not(:disabled) {
    transform: scale(1.08);
    background: #f0f0f0;
  }

  .input-container button:active:not(:disabled) {
    transform: scale(0.95);
  }

  button:disabled {
    opacity: 0.4;
    cursor: not-allowed;
  }

  .disclaimer {
    text-align: center;
    font-size: 0.7rem;
    color: rgba(255, 255, 255, 0.35);
    margin-top: 0.6rem;
    letter-spacing: 0.04em;
  }

  /* ── Footer controls (contexto + disclaimer) ─────── */
  .context-select-wrap {
    display: flex;
    align-items: center;
    gap: 0.5rem;
  }

  .context-select-wrap label {
    font-size: 0.65rem;
    font-weight: 700;
    color: rgba(255, 255, 255, 0.45);
    letter-spacing: 0.05em;
    white-space: nowrap;
    text-transform: uppercase;
  }

  .context-select-wrap select {
    background: rgba(0, 0, 0, 0.2);
    border: 1px solid rgba(255, 255, 255, 0.15);
    border-radius: 14px;
    color: #fff;
    font-family: inherit;
    font-size: 0.75rem;
    font-weight: 500;
    padding: 4px 24px 4px 10px;
    cursor: pointer;
    outline: none;
    appearance: none;
    -webkit-appearance: none;
    background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='10' height='10' viewBox='0 0 24 24' fill='none'%3E%3Cpath d='M6 9l6 6 6-6' stroke='rgba(255,255,255,0.5)' stroke-width='2' stroke-linecap='round' stroke-linejoin='round'/%3E%3C/svg%3E");
    background-repeat: no-repeat;
    background-position: right 8px center;
    transition: border-color 0.2s, background 0.2s;
    max-width: 180px;
  }

  .context-select-wrap select:hover {
    background-color: rgba(255, 255, 255, 0.12);
    border-color: rgba(255, 255, 255, 0.25);
  }

  .context-select-wrap select:focus {
    border-color: rgba(255, 255, 255, 0.4);
    background-color: rgba(255, 255, 255, 0.18);
  }

  .context-select-wrap select option {
    background: #a80028;
    color: #fff;
  }

  .ctx-loading {
    font-size: 0.75rem;
    color: rgba(255, 255, 255, 0.35);
    font-style: italic;
  }

  .clear-chat-btn {
    background: none;
    border: none;
    cursor: pointer;
    font-size: 0.9rem;
    line-height: 1;
    padding: 2px 4px;
    border-radius: 6px;
    opacity: 0.5;
    transition: opacity 0.2s, background 0.2s;
    color: #fff;
  }

  .clear-chat-btn:not(:disabled):hover {
    opacity: 1;
    background: rgba(255, 80, 80, 0.25);
  }

  .clear-chat-btn:disabled {
    opacity: 0.2;
    cursor: not-allowed;
  }

  /* ── HOST badge ──────────────────────────────────── */
  .host-badge {
    display: inline-flex;
    align-items: center;
    gap: 0.4rem;
    padding: 0.3rem 0.65rem;
    background: #0b1f4a;
    border: 1px solid rgba(255, 255, 255, 0.18);
    border-radius: 6px;
    font-family: 'Monaco', 'Courier New', monospace;
    font-size: 0.72rem;
    color: #fff;
    user-select: all;
  }
  .host-badge .host-badge-label,
  .host-badge span.host-badge-label {
    color: #fff !important;
    font-weight: 600;
    letter-spacing: 0.05em;
  }
  .host-badge .host-badge-value,
  .host-badge span.host-badge-value {
    color: #fff !important;
    font-weight: 600;
  }

  /* ── Tabs toggle ────────────────────────────────── */
  .tabs-toggle {
    display: flex;
    gap: 0;
    background: transparent;
    padding: 0;
    border-radius: 0;
    border: none;
    margin-left: auto;
    border-bottom: 2px solid rgba(255, 255, 255, 0.2);
    align-items: center;
  }

  .admin-gear-btn {
    font-size: 1.4rem;
    padding: 0.5rem 0.75rem;
    opacity: 0.7;
    line-height: 1;
    border-bottom: none !important;
    bottom: 0;
    transition: opacity 0.2s ease, transform 0.2s ease;
  }

  .admin-gear-btn:hover:not(:disabled) {
    opacity: 1;
  }
  .admin-gear-btn:hover:not(:disabled) .admin-gear-icon {
    transform: rotate(30deg);
  }

  .admin-gear-icon {
    font-size: 20px;
    color: inherit;
    font-variation-settings: 'FILL' 0, 'wght' 500, 'GRAD' 0, 'opsz' 24;
    line-height: 1;
    vertical-align: middle;
    margin-right: 0.25rem;
    transition: transform 0.2s ease;
    display: inline-block;
  }

  .tab-icon {
    font-size: 20px;
    color: inherit;
    font-variation-settings: 'FILL' 0, 'wght' 500, 'GRAD' 0, 'opsz' 24;
    vertical-align: middle;
    margin-right: 0.25rem;
  }

  .admin-gear-btn,
  .admin-gear-btn.active,
  .admin-gear-btn:hover:not(:disabled) {
    border-bottom: none !important;
    bottom: 0;
  }

  .tab-btn {
    width: auto;
    height: auto;
    border-radius: 0;
    border: none;
    background: transparent;
    color: rgba(255, 255, 255, 0.6);
    font-family: inherit;
    font-size: 0.95rem;
    font-weight: 600;
    padding: 0.75rem 1.5rem;
    cursor: pointer;
    transition: color 0.25s ease;
    box-shadow: none;
    letter-spacing: 0.01em;
    white-space: nowrap;
    border-bottom: 3px solid transparent;
    position: relative;
    bottom: -2px;
  }

  .tab-btn:hover:not(:disabled) {
    color: rgba(255, 255, 255, 0.85);
  }

  .tab-btn.active:not(.admin-gear-btn) {
    color: #fff;
    border-bottom-color: #fff;
    background: transparent;
    box-shadow: none;
  }

  /* ── Chat sub-nav ───────────────────────────────── */
  .chat-subnav {
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 1.25rem;
    flex-wrap: wrap;
    padding: 0.5rem 1.5rem;
    background: rgba(0, 0, 0, 0.18);
    border-bottom: 1px solid rgba(255, 255, 255, 0.1);
    backdrop-filter: blur(8px);
  }

  /* ── Admin Body ──────────────────────────────────── */
  .vectorizacion-body {
    flex: 1;
    overflow-y: auto;
    padding: 2rem 1.5rem;
    width: 100%;
    min-width: 0;
  }

  .vectorizacion-container {
    max-width: 1200px;
    width: 100%;
    margin: 0 auto;
  }

  /* ── Banner Integración En Curso ─────────────────── */
  .banner-integracion {
    display: flex;
    gap: 1rem;
    align-items: flex-start;
    padding: 1rem 1.25rem;
    background: rgba(255, 170, 0, 0.15);
    border: 1px solid rgba(255, 170, 0, 0.4);
    border-left: 4px solid rgba(255, 170, 0, 0.8);
    border-radius: 10px;
    margin-bottom: 1.5rem;
    animation: slideUp 0.3s ease;
  }

  .banner-integracion-icon {
    font-size: 1.5rem;
    flex-shrink: 0;
    animation: pulse 1.5s ease-in-out infinite;
  }

  .banner-integracion-text {
    flex: 1;
  }

  .banner-integracion-text strong {
    color: #ffcc00;
    font-size: 0.95rem;
  }

  .banner-integracion-text p {
    color: rgba(255, 255, 255, 0.8);
    font-size: 0.85rem;
    line-height: 1.5;
    margin-top: 0.25rem;
  }

  .banner-dismiss-btn {
    background: rgba(255, 255, 255, 0.1);
    border: 1px solid rgba(255, 255, 255, 0.2);
    color: rgba(255, 255, 255, 0.7);
    padding: 0.3rem 0.75rem;
    border-radius: 6px;
    font-size: 0.8rem;
    cursor: pointer;
    margin-top: 0.5rem;
    transition: background 0.2s ease;
    white-space: nowrap;
    min-width: max-content;
  }

  .banner-dismiss-btn:hover {
    background: rgba(255, 255, 255, 0.2);
    color: #fff;
  }

  /* ── Admin Sub-tabs ──────────────────────────────── */
  .vectorizacion-subtabs {
    display: inline-flex;
    gap: 0.5rem;
    margin-bottom: 2rem;
    background: rgba(0, 0, 0, 0.2);
    padding: 0.4rem;
    border-radius: 14px;
    border: 1px solid rgba(255, 255, 255, 0.12);
  }

  .vectorizacion-subtab-btn {
    display: inline-flex;
    align-items: center;
    gap: 0.35rem;
    padding: 0.5rem 1.25rem;
    border-radius: 10px;
    border: none;
    background: transparent;
    color: rgba(255, 255, 255, 0.55);
    font-family: inherit;
    font-size: 0.85rem;
    font-weight: 600;
    cursor: pointer;
    transition: background 0.2s ease, color 0.2s ease;
    white-space: nowrap;
    flex-shrink: 0;
    min-width: max-content;
  }
  .vectorizacion-subtab-btn .subtab-icon,
  .subtab-icon {
    font-size: 18px;
    color: #fff !important;
    font-variation-settings: 'FILL' 1, 'wght' 500, 'GRAD' 0, 'opsz' 20;
    line-height: 1;
  }
  .success-icon {
    font-size: 18px;
    color: #15803d;
    font-variation-settings: 'FILL' 1, 'wght' 500, 'GRAD' 0, 'opsz' 20;
    vertical-align: middle;
    margin-right: 4px;
  }
  .section-icon-h3 {
    font-size: 22px;
    color: inherit;
    font-variation-settings: 'FILL' 0, 'wght' 400, 'GRAD' 0, 'opsz' 24;
    vertical-align: middle;
  }
  .row-icon {
    font-size: 18px;
    color: inherit;
    font-variation-settings: 'FILL' 0, 'wght' 400, 'GRAD' 0, 'opsz' 20;
    vertical-align: middle;
  }
  @keyframes receta-spin-anim {
    to { transform: rotate(360deg); }
  }
  .receta-spin {
    display: inline-block;
    animation: receta-spin-anim 0.9s linear infinite;
    transform-origin: center;
  }

  .vectorizacion-subtab-btn:hover:not(.active) {
    color: rgba(255, 255, 255, 0.8);
    background: rgba(255, 255, 255, 0.08);
  }

  .vectorizacion-subtab-btn.active {
    background: rgba(255, 255, 255, 0.18);
    color: #fff;
    box-shadow: 0 1px 4px rgba(0, 0, 0, 0.3);
  }

  .seccion-placeholder {
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 4rem 2rem;
    color: rgba(255, 255, 255, 0.4);
    font-size: 1.1rem;
    border: 2px dashed rgba(255, 255, 255, 0.15);
    border-radius: 12px;
  }

  .vectorizacion-action-btn {
    background: rgba(255, 255, 255, 0.2);
    border: 1px solid rgba(255, 255, 255, 0.3);
    color: #fff;
    padding: 0.5rem 1rem;
    border-radius: 8px;
    font-size: 0.8rem;
    font-weight: 600;
    cursor: pointer;
    transition: background 0.2s, border-color 0.2s;
    font-family: inherit;
    white-space: nowrap;
    flex-shrink: 0;
    min-width: max-content;
  }

  .vectorizacion-action-btn:hover {
    background: rgba(255, 255, 255, 0.3);
    border-color: rgba(255, 255, 255, 0.5);
  }

  .contextos-recargar-btn {
    padding: 0.4rem 0.6rem;
    min-width: 0;
    line-height: 1;
    font-size: 1.35rem;
  }

  .logs-table {
    display: flex;
    flex-direction: column;
    gap: 0.5rem;
    max-height: 400px;
    overflow-y: auto;
  }

  .log-row {
    display: grid;
    grid-template-columns: 80px 1fr 60px 40px;
    gap: 1rem;
    padding: 0.75rem;
    background: rgba(0, 0, 0, 0.2);
    border-radius: 8px;
    font-size: 0.8rem;
    align-items: center;
    border-left: 3px solid transparent;
  }

  .log-row.has-error {
    border-left-color: #ff6b6b;
  }

  .log-fecha {
    color: rgba(255, 255, 255, 0.6);
    font-weight: 600;
    font-family: 'Courier New', monospace;
  }

  .log-pregunta {
    color: rgba(255, 255, 255, 0.85);
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
  }

  .log-ms {
    color: #4ade80;
    text-align: right;
    font-weight: 600;
  }

  .log-error {
    color: #4ade80;
    text-align: center;
    font-weight: 600;
  }

  .log-error.has-error {
    color: #ff6b6b;
  }

  /* ── Contextos Table ────────────────────────────── */
  .contextos-table-wrap {
    background: rgba(255, 255, 255, 0.08);
    border: 1px solid rgba(255, 255, 255, 0.15);
    border-radius: 12px;
    padding: 1.5rem;
    backdrop-filter: blur(8px);
    margin-bottom: 2rem;
  }

  .contextos-table-wrap h3 {
    color: #fff;
    font-size: 1rem;
    margin-bottom: 1rem;
    font-weight: 600;
  }

  .contextos-table {
    display: flex;
    flex-direction: column;
    gap: 0.5rem;
    max-height: 500px;
    overflow-y: auto;
  }

  .contexto-row {
    display: flex;
    align-items: center;
    padding: 0.75rem;
    background: rgba(0, 0, 0, 0.2);
    border-radius: 8px;
    font-size: 0.85rem;
    border-left: 3px solid rgba(0, 200, 255, 0.5);
    transition: background 0.2s ease;
  }

  .contexto-row:hover {
    background: rgba(0, 0, 0, 0.3);
    border-left-color: rgba(0, 200, 255, 0.8);
  }

  .contexto-nombre {
    color: rgba(255, 255, 255, 0.9);
    font-weight: 600;
    flex: 1;
  }

  .contexto-borrar-btn {
    background: none;
    border: none;
    cursor: pointer;
    font-size: 1.15rem;
    padding: 0.25rem 0.4rem;
    border-radius: 6px;
    opacity: 1;
    transition: opacity 0.15s, background 0.15s;
    line-height: 1;
    flex-shrink: 0;
    filter: drop-shadow(0 1px 4px rgba(0,0,0,0.55)) brightness(0.6);
  }

  .contexto-editar-btn {
    background: none;
    border: none;
    cursor: pointer;
    font-size: 1.05rem;
    padding: 0.25rem 0.4rem;
    border-radius: 6px;
    opacity: 1;
    transition: opacity 0.15s, background 0.15s;
    line-height: 1;
    flex-shrink: 0;
    filter: drop-shadow(0 1px 4px rgba(0,0,0,0.55)) brightness(0.6);
  }

  .contexto-editar-btn:hover:not(:disabled) {
    opacity: 1;
    filter: brightness(1) drop-shadow(0 0 6px rgba(255, 200, 50, 0.9)) drop-shadow(0 0 12px rgba(255, 170, 0, 0.6));
    background: rgba(80, 130, 255, 0.18);
  }

  .contexto-borrar-btn:hover:not(:disabled) {
    opacity: 1;
    filter: brightness(1) drop-shadow(0 0 6px rgba(255, 200, 50, 0.9)) drop-shadow(0 0 12px rgba(255, 170, 0, 0.6));
    background: rgba(255, 80, 80, 0.18);
  }

  .contexto-borrar-btn:disabled {
    cursor: not-allowed;
    opacity: 0.2;
  }

  .recargar-btn {
    align-self: flex-start;
    margin-top: 0.5rem;
  }

  .seccion-header {
    display: flex;
    align-items: center;
    gap: 1rem;
    margin-bottom: 1rem;
  }

  .seccion-header h3 {
    margin: 0;
    flex-shrink: 0;
    white-space: nowrap;
    color: white;
  }

  /* ── Crear Contexto Form ────────────────────────── */
  .crear-contexto-wrap {
    background: rgba(255, 255, 255, 0.08);
    border: 1px solid rgba(255, 255, 255, 0.15);
    border-radius: 12px;
    padding: 1.25rem 1.5rem;
    backdrop-filter: blur(8px);
    margin-bottom: 2rem;
  }

  .crear-contexto-toggle {
    display: flex;
    align-items: center;
    gap: 0.5rem;
    background: none;
    border: none;
    cursor: pointer;
    padding: 0;
    width: 100%;
    text-align: left;
  }

  .crear-contexto-toggle h3 {
    color: #fff;
    font-size: 1rem;
    font-weight: 600;
    margin: 0;
  }

  .crear-contexto-toggle-icon {
    color: #fff;
    font-size: 0.85rem;
    line-height: 1;
    transition: transform 0.2s ease;
  }

  .crear-contexto-wrap h3 {
    color: #fff;
    font-size: 1rem;
    margin-bottom: 1rem;
    font-weight: 600;
  }

  .crear-contexto-wrap.abierto .crear-contexto-form,
  .crear-contexto-wrap.abierto .mensaje-contexto {
    margin-top: 1.25rem;
  }

  .crear-contexto-form {
    display: flex;
    gap: 1rem;
    margin-bottom: 1.75rem;
    flex-wrap: wrap;
    align-items: flex-end;
  }

  .form-field {
    display: flex;
    flex-direction: column;
    gap: 0.5rem;
    flex: 1;
    min-width: 150px;
    position: relative;
  }

  .field-hint {
    position: absolute;
    left: 0;
    right: 0;
    top: 100%;
    margin-top: 2px;
    font-size: 0.75rem;
    color: rgba(255, 255, 255, 0.65);
    line-height: 1.2;
  }

  .form-field label {
    font-size: 0.8rem;
    font-weight: 600;
    color: rgba(255, 255, 255, 0.7);
    text-transform: uppercase;
    letter-spacing: 0.01em;
  }

  .contexto-input {
    flex: 1;
    padding: 0.75rem;
    border: 1px solid rgba(255, 255, 255, 0.2);
    border-radius: 8px;
    background: rgba(0, 0, 0, 0.2);
    color: #fff;
    font-family: inherit;
    font-size: 0.9rem;
    transition: border-color 0.2s ease, background 0.2s ease;
  }

  /* Ocultar flechitas del input type=number */
  .contexto-input::-webkit-outer-spin-button,
  .contexto-input::-webkit-inner-spin-button {
    -webkit-appearance: none;
    margin: 0;
  }

  .contexto-input::placeholder {
    color: rgba(255, 255, 255, 0.5);
  }

  .contexto-input:focus {
    outline: none;
    border-color: rgba(0, 200, 255, 0.8);
    background: rgba(0, 0, 0, 0.3);
  }

  .contexto-input:disabled {
    opacity: 0.5;
    cursor: not-allowed;
  }

  .crear-contexto-btn {
    padding: 0.75rem 1.5rem;
    background: rgba(0, 200, 255, 0.3);
    border: 1px solid rgba(0, 200, 255, 0.5);
    border-radius: 8px;
    color: #fff;
    font-family: inherit;
    font-size: 0.9rem;
    font-weight: 600;
    cursor: pointer;
    transition: background 0.2s ease, border-color 0.2s ease;
    white-space: nowrap;
    flex-shrink: 0;
    min-width: max-content;
    align-self: flex-end;
  }

  .crear-contexto-btn:hover:not(:disabled) {
    background: rgba(0, 200, 255, 0.5);
    border-color: rgba(0, 200, 255, 0.8);
  }

  .crear-contexto-btn:disabled {
    opacity: 0.5;
    cursor: not-allowed;
  }

  .mensaje-contexto {
    font-size: 0.9rem;
    padding: 0.75rem;
    border-radius: 8px;
    background: rgba(255, 0, 0, 0.2);
    border: 1px solid rgba(255, 0, 0, 0.4);
    color: rgba(255, 100, 100, 1);
    margin: 0;
  }

  .mensaje-contexto.success {
    background: rgba(0, 200, 0, 0.2);
    border-color: rgba(0, 200, 0, 0.4);
    color: rgba(100, 255, 100, 1);
  }

  /* ── Modal Confirmación ───────────────────────────── */
  .modal-overlay {
    position: fixed;
    top: 0;
    left: 0;
    right: 0;
    bottom: 0;
    background: rgba(0, 0, 0, 0.7);
    display: flex;
    align-items: center;
    justify-content: center;
    z-index: 1000;
  }

  .modal-content {
    background: linear-gradient(160deg, #001a4d 0%, #003d99 30%, #0055cc 60%, #0077ff 100%);
    border: 1px solid rgba(255, 255, 255, 0.2);
    border-radius: 16px;
    padding: 2rem;
    max-width: 400px;
    box-shadow: 0 20px 60px rgba(0, 0, 0, 0.5);
    backdrop-filter: blur(12px);
    animation: slideUp 0.3s ease;
  }

  @keyframes slideUp {
    from {
      opacity: 0;
      transform: translateY(20px);
    }
    to {
      opacity: 1;
      transform: translateY(0);
    }
  }

  .modal-content h3 {
    color: #fff;
    font-size: 1.2rem;
    margin-bottom: 1rem;
    font-weight: 700;
  }

  .modal-content p {
    color: rgba(255, 255, 255, 0.85);
    font-size: 0.95rem;
    line-height: 1.5;
    margin-bottom: 0.75rem;
  }

  .modal-buttons {
    display: flex;
    gap: 1rem;
    margin-top: 1.5rem;
  }

  .modal-btn {
    flex: 1;
    padding: 0.75rem 1rem;
    border-radius: 8px;
    border: none;
    font-family: inherit;
    font-size: 0.9rem;
    font-weight: 600;
    cursor: pointer;
    transition: background 0.2s ease, transform 0.1s ease;
  }

  .modal-btn:active:not(:disabled) {
    transform: scale(0.98);
  }

  .modal-btn.cancel {
    background: rgba(255, 255, 255, 0.2);
    color: #fff;
    border: 1px solid rgba(255, 255, 255, 0.3);
  }

  .modal-btn.cancel:hover:not(:disabled) {
    background: rgba(255, 255, 255, 0.3);
  }

  .modal-btn.danger {
    background: rgba(255, 50, 50, 0.8);
    color: #fff;
    border: 1px solid rgba(255, 100, 100, 0.8);
  }

  .modal-btn.danger:hover:not(:disabled) {
    background: rgba(255, 50, 50, 1);
  }

  .modal-btn:disabled {
    opacity: 0.5;
    cursor: not-allowed;
  }

  /* ── Documentos Section ──────────────────────────── */
  .documentos-wrap {
    background: rgba(255, 255, 255, 0.08);
    border: 1px solid rgba(255, 255, 255, 0.15);
    border-radius: 12px;
    padding: 1.5rem;
    backdrop-filter: blur(8px);
    margin-bottom: 2rem;
  }

  .documentos-contexto-select {
    display: flex;
    gap: 1rem;
    align-items: center;
    margin-bottom: 1.5rem;
    background: rgba(255, 255, 255, 0.08);
    padding: 1rem;
    border-radius: 8px;
    border: 1px solid rgba(255, 255, 255, 0.15);
  }

  .documentos-contexto-select label {
    color: rgba(255, 255, 255, 0.85);
    font-size: 0.9rem;
    font-weight: 600;
    white-space: nowrap;
  }

  .documentos-contexto-select select {
    flex: 1;
    min-width: 200px;
  }

  .contexto-select {
    padding: 0.75rem;
    border: 1px solid rgba(255, 255, 255, 0.2);
    border-radius: 8px;
    background: rgba(0, 0, 0, 0.2);
    color: #fff;
    font-family: inherit;
    font-size: 0.9rem;
    cursor: pointer;
    transition: border-color 0.2s ease, background 0.2s ease;
    width: 100%;
  }

  .contexto-select:focus {
    outline: none;
    border-color: rgba(0, 200, 255, 0.6);
    background: rgba(0, 0, 0, 0.3);
  }

  .contexto-select:disabled {
    opacity: 0.5;
    cursor: not-allowed;
  }

  .contexto-select option {
    background: #1a1a1a;
    color: #fff;
  }

  .documentos-list-wrap {
    margin-bottom: 1.5rem;
  }

  .documentos-list-wrap h4 {
    color: #fff;
    font-size: 0.95rem;
    margin-bottom: 1rem;
    font-weight: 600;
  }

  .documentos-table {
    display: flex;
    flex-direction: column;
    gap: 0.75rem;
    background: rgba(0, 0, 0, 0.2);
    padding: 1rem;
    border-radius: 8px;
    border: 1px solid rgba(255, 255, 255, 0.1);
  }

  .documento-row {
    display: flex;
    align-items: center;
    padding: 0.75rem 1rem;
    background: rgba(255, 255, 255, 0.05);
    border-radius: 6px;
    border-left: 3px solid rgba(0, 119, 255, 0.5);
    transition: background 0.2s ease;
  }

  .documento-row:hover {
    background: rgba(255, 255, 255, 0.08);
  }

  .documento-nombre {
    color: rgba(255, 255, 255, 0.9);
    font-size: 0.9rem;
    word-break: break-word;
    flex: 1;
  }

  .documento-borrar-btn {
    background: none;
    border: none;
    cursor: pointer;
    font-size: 1.1rem;
    padding: 0.2rem 0.4rem;
    border-radius: 6px;
    flex-shrink: 0;
    filter: drop-shadow(0 1px 4px rgba(0,0,0,0.55)) brightness(0.6);
    transition: filter 0.15s, background 0.15s;
    line-height: 1;
  }

  .documento-borrar-btn:hover:not(:disabled) {
    filter: brightness(1) drop-shadow(0 0 6px rgba(255, 200, 50, 0.9)) drop-shadow(0 0 12px rgba(255, 170, 0, 0.6));
    background: rgba(255, 80, 80, 0.18);
  }

  .documento-borrar-btn:disabled {
    opacity: 0.2;
    cursor: not-allowed;
  }

  /* ── Integrar Documento Form ─────────────────────── */
  .integrar-documento-wrap {
    background: rgba(255, 255, 255, 0.08);
    border: 1px solid rgba(255, 255, 255, 0.15);
    border-radius: 12px;
    padding: 1.5rem;
    backdrop-filter: blur(8px);
    margin-bottom: 2rem;
  }

  .integrar-documento-wrap h3 {
    color: #fff;
    font-size: 1rem;
    margin-bottom: 1rem;
    font-weight: 600;
  }

  .integrar-documento-form {
    display: flex;
    flex-direction: column;
    gap: 1rem;
    margin-bottom: 1rem;
  }

  .documento-input {
    padding: 0.75rem;
    border: 2px solid rgba(255, 255, 255, 0.2);
    border-radius: 8px;
    background: rgba(0, 0, 0, 0.2);
    color: #fff;
    font-family: inherit;
    font-size: 0.9rem;
    cursor: pointer;
    transition: border-color 0.2s ease;
    width: 100%;
  }

  .documento-input::file-selector-button {
    background: rgba(0, 119, 255, 0.3);
    border: 1px solid rgba(0, 119, 255, 0.5);
    color: #fff;
    padding: 0.5rem 1rem;
    border-radius: 6px;
    cursor: pointer;
    margin-right: 1rem;
    font-weight: 600;
    transition: background 0.2s ease;
  }

  .documento-input::file-selector-button:hover {
    background: rgba(0, 119, 255, 0.6);
  }

  .documento-input:focus {
    outline: none;
    border-color: rgba(0, 119, 255, 0.8);
  }

  .documento-input:disabled {
    opacity: 0.5;
    cursor: not-allowed;
  }

  .integrar-documento-form small {
    color: rgba(255, 255, 255, 0.7);
    font-size: 0.8rem;
  }

  .integrar-documento-btn {
    padding: 0.75rem 1.5rem;
    background: rgba(0, 119, 255, 0.3);
    border: 1px solid rgba(0, 119, 255, 0.5);
    border-radius: 8px;
    color: #fff;
    font-family: inherit;
    font-size: 0.9rem;
    font-weight: 600;
    cursor: pointer;
    transition: background 0.2s ease, border-color 0.2s ease;
    white-space: nowrap;
    min-width: max-content;
    align-self: flex-start;
  }

  .integrar-documento-btn:hover:not(:disabled) {
    background: rgba(0, 119, 255, 0.5);
    border-color: rgba(0, 119, 255, 0.8);
  }

  .integrar-documento-btn:disabled {
    opacity: 0.5;
    cursor: not-allowed;
  }

  /* ── Barra de Progreso ───────────────────────────── */
  .progreso-wrap {
    height: 6px;
    background: rgba(255, 255, 255, 0.15);
    border-radius: 99px;
    overflow: hidden;
    margin-top: 0.75rem;
    position: relative;
  }

  .progreso-bar {
    height: 100%;
    border-radius: 99px;
  }

  .progreso-bar.indeterminate {
    position: absolute;
    width: 45%;
    background: linear-gradient(90deg, transparent, #0077ff, #00c8ff, transparent);
    animation: sweep 1.4s ease-in-out infinite;
  }

  @keyframes sweep {
    0%   { left: -50%; }
    100% { left: 110%; }
  }

  .progreso-bar.done {
    width: 100%;
    background: linear-gradient(90deg, #16a34a, #4ade80);
    box-shadow: 0 0 8px rgba(74, 222, 128, 0.6);
    transition: width 0.3s ease;
  }

  /* ── Borrar Documento Form ───────────────────────── */
  /* (removed — trash button now inline per document row) */

  .borrar-documento-form {
    display: flex;
    gap: 1rem;
    margin-bottom: 1rem;
    align-items: flex-end;
  }

  .borrar-documento-btn {
    padding: 0.75rem 1.5rem;
    background: rgba(200, 50, 50, 0.3);
    border: 1px solid rgba(200, 50, 50, 0.5);
    border-radius: 8px;
    color: #fff;
    font-family: inherit;
    font-size: 0.9rem;
    font-weight: 600;
    cursor: pointer;
    transition: background 0.2s ease, border-color 0.2s ease;
    white-space: nowrap;
    flex-shrink: 0;
    min-width: max-content;
    align-self: flex-end;
  }

  .borrar-documento-btn:hover:not(:disabled) {
    background: rgba(200, 50, 50, 0.5);
    border-color: rgba(200, 50, 50, 0.8);
  }

  .borrar-documento-btn:disabled {
    opacity: 0.5;
    cursor: not-allowed;
  }

  /* ── Mensajes Documento ──────────────────────────── */
  .mensaje-documento {
    color: rgba(200, 50, 50, 0.9);
    font-size: 0.9rem;
    padding: 0.75rem 1rem;
    background: rgba(200, 50, 50, 0.15);
    border-left: 3px solid rgba(200, 50, 50, 0.8);
    border-radius: 4px;
    margin-top: 0.75rem;
    animation: slideUp 0.3s ease;
  }

  .mensaje-documento.success {
    color: rgba(74, 222, 128, 0.9);
    background: rgba(74, 222, 128, 0.15);
    border-left-color: rgba(74, 222, 128, 0.8);
  }

  /* ── Modelos Section ───────────────────────────── */
  .modelos-wrap {
    background: rgba(255, 255, 255, 0.08);
    border: 1px solid rgba(255, 255, 255, 0.15);
    border-radius: 12px;
    padding: 1.5rem;
    backdrop-filter: blur(8px);
    margin-bottom: 2rem;
  }

  .modelos-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
    gap: 1rem;
    margin-bottom: 1.5rem;
  }

  .modelo-card {
    padding: 1rem;
    background: rgba(0, 119, 255, 0.15);
    border: 2px solid rgba(0, 119, 255, 0.3);
    border-radius: 8px;
    color: rgba(255, 255, 255, 0.8);
    cursor: pointer;
    transition: all 0.2s ease;
    text-align: center;
    font-family: inherit;
    font-size: 0.9rem;
    font-weight: 600;
  }

  .modelo-card:hover:not(:disabled) {
    background: rgba(0, 119, 255, 0.25);
    border-color: rgba(0, 119, 255, 0.6);
  }

  .modelo-card.active {
    background: rgba(0, 119, 255, 0.4);
    border-color: rgba(0, 119, 255, 0.8);
    color: #fff;
    box-shadow: 0 0 12px rgba(0, 119, 255, 0.5);
  }

  .modelo-nombre {
    display: block;
    word-break: break-word;
  }

  .modelo-detalle {
    background: rgba(255, 255, 255, 0.06);
    border: 1px solid rgba(255, 255, 255, 0.12);
    border-radius: 10px;
    padding: 1.5rem;
    margin-top: 1.5rem;
  }

  .modelo-detalle h4 {
    color: #fff;
    font-size: 0.95rem;
    margin-bottom: 1rem;
    font-weight: 600;
  }

  .modelo-propiedades {
    display: flex;
    flex-direction: column;
    gap: 0.75rem;
  }

  .propiedad-item {
    display: flex;
    gap: 1rem;
    padding: 0.75rem 1rem;
    background: rgba(0, 0, 0, 0.2);
    border-left: 3px solid rgba(0, 119, 255, 0.5);
    border-radius: 4px;
    align-items: flex-start;
  }

  .propiedad-key {
    color: rgba(0, 200, 255, 0.8);
    font-weight: 600;
    font-size: 0.85rem;
    min-width: fit-content;
    text-transform: capitalize;
  }

  .propiedad-value {
    color: rgba(255, 255, 255, 0.75);
    font-size: 0.85rem;
    word-break: break-word;
    font-family: 'Monaco', 'Courier New', monospace;
  }

  /* ── Alias de Modelos de Embedding ─────────────── */
  .alias-grid {
    display: flex;
    flex-direction: column;
    gap: 1.25rem;
  }

  .alias-grupo-titulo {
    color: rgba(255, 255, 255, 0.85);
    font-size: 0.95rem;
    margin: 0 0 0.5rem 0;
    padding-bottom: 0.4rem;
    border-bottom: 1px solid rgba(255, 255, 255, 0.1);
  }

  .alias-row {
    display: grid;
    grid-template-columns: minmax(220px, 1fr) 180px minmax(180px, 1fr);
    gap: 0.75rem;
    align-items: center;
    padding: 0.5rem 0;
  }

  .alias-modelo {
    display: flex;
    flex-direction: column;
    gap: 0.15rem;
    min-width: 0;
  }

  .alias-modelo-nombre {
    color: rgba(255, 255, 255, 0.95);
    font-size: 0.9rem;
    font-family: 'Monaco', 'Courier New', monospace;
    word-break: break-all;
  }

  .alias-modelo-origen {
    font-size: 0.7rem;
    color: rgba(255, 255, 255, 0.5);
    text-transform: uppercase;
    letter-spacing: 0.05em;
  }

  .alias-modelo-origen[data-origen="ollama"] { color: rgba(120, 220, 120, 0.8); }
  .alias-modelo-origen[data-origen="openai"] { color: rgba(120, 200, 255, 0.8); }
  .alias-modelo-origen[data-origen="manual"] { color: rgba(255, 200, 120, 0.8); }

  .alias-input {
    background: rgba(0, 0, 0, 0.3);
    border: 1px solid rgba(255, 255, 255, 0.2);
    color: white;
    border-radius: 6px;
    padding: 0.5rem 0.75rem;
    font-size: 0.9rem;
    font-family: 'Monaco', 'Courier New', monospace;
    transition: border-color 0.15s;
  }

  .alias-input:focus {
    outline: none;
    border-color: rgba(120, 200, 255, 0.6);
    background: rgba(0, 0, 0, 0.4);
  }

  .alias-input::placeholder {
    color: rgba(255, 255, 255, 0.3);
    font-style: italic;
  }

  .alias-preview {
    color: rgba(255, 255, 255, 0.6);
    font-size: 0.85rem;
    font-family: 'Monaco', 'Courier New', monospace;
    word-break: break-all;
  }

  .alias-preview strong {
    color: rgba(120, 220, 180, 0.95);
    font-weight: 600;
  }

  @media (max-width: 720px) {
    .alias-row {
      grid-template-columns: 1fr;
      gap: 0.4rem;
      padding: 0.75rem 0;
      border-bottom: 1px solid rgba(255, 255, 255, 0.08);
    }
  }

  /* ── Lightbot Section ──────────────────────────── */
  .lightbot-wrap {
    background: rgba(255, 255, 255, 0.08);
    border: 1px solid rgba(255, 255, 255, 0.15);
    border-radius: 12px;
    padding: 1.5rem;
    backdrop-filter: blur(8px);
    margin-bottom: 2rem;
  }

  .lightbot-desc {
    color: rgba(255, 255, 255, 0.6);
    font-size: 0.85rem;
    margin-bottom: 1.5rem;
    line-height: 1.5;
  }

  .lightbot-form {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(220px, 1fr));
    gap: 1.25rem;
    margin-bottom: 1.5rem;
  }

  .lightbot-field {
    display: flex;
    flex-direction: column;
    gap: 0.4rem;
  }

  .lightbot-field label {
    font-size: 0.75rem;
    font-weight: 600;
    color: rgba(255, 255, 255, 0.7);
    text-transform: uppercase;
    letter-spacing: 0.05em;
  }

  .lightbot-field select {
    padding: 0.6rem 0.75rem;
    border-radius: 8px;
    border: 1.5px solid rgba(255, 255, 255, 0.2);
    background: rgba(0, 0, 0, 0.25);
    color: #fff;
    font-family: inherit;
    font-size: 0.875rem;
    outline: none;
    cursor: pointer;
    transition: border-color 0.2s;
  }

  .lightbot-field select:focus {
    border-color: rgba(0, 150, 255, 0.6);
  }

  .lightbot-field select option,
  .lightbot-field select optgroup {
    background: #1a1a2e;
    color: #fff;
  }

  .lightbot-preview {
    background: rgba(0, 0, 0, 0.2);
    border: 1px solid rgba(255, 255, 255, 0.1);
    border-radius: 8px;
    padding: 0.55rem 0.85rem;
    display: flex;
    align-items: center;
    gap: 0.65rem;
    flex-wrap: wrap;
  }

  .copy-url-btn {
    position: relative;
    background: #0b1f4a;
    border: 1px solid rgba(255, 255, 255, 0.15);
    border-radius: 6px;
    padding: 0.45rem 0.55rem;
    cursor: pointer;
    color: #fff;
    display: inline-flex;
    align-items: center;
    justify-content: center;
    transition: background 0.15s, transform 0.1s;
    flex-shrink: 0;
  }

  .base-doc-count {
    font-size: 0.78rem;
    color: rgba(255, 255, 255, 0.7);
    background: rgba(0, 0, 0, 0.25);
    padding: 0.2rem 0.55rem;
    border-radius: 12px;
    margin-left: auto;
    margin-right: 0.5rem;
    white-space: nowrap;
    display: inline-flex;
    align-items: center;
  }

  /* Administración › Bases y › Chatbot: lo existente ocupa todo el ancho. Al picar "Crear"
     se abre el formulario a la derecha y lo existente se encoge. En pantallas angostas se
     apilan, con el formulario arriba para que quede a la vista al abrirlo. */
  .crear-grid {
    display: grid;
    grid-template-columns: minmax(0, 1fr);
    gap: 1.5rem;
    align-items: start;
    margin-bottom: 2rem;
  }
  .crear-grid.con-crear {
    grid-template-columns: minmax(0, 1fr) minmax(0, 460px);
  }
  .crear-grid > .lightbot-wrap,
  .crear-grid > .modelos-wrap {
    margin-bottom: 0;
  }
  .crear-grid > .lightbot-wrap {
    animation: slideUp 0.25s ease;
  }
  /* Misma altura de encabezado en las dos tarjetas, para que los títulos queden alineados. */
  .crear-grid .seccion-header {
    min-height: 2.25rem;
  }
  @media (max-width: 960px) {
    .crear-grid.con-crear {
      grid-template-columns: minmax(0, 1fr);
    }
    .crear-grid > .lightbot-wrap {
      order: -1;
    }
  }

  /* Botón "Crear" del encabezado del listado: resaltado mientras el formulario está abierto. */
  .crear-abrir-btn {
    display: inline-flex;
    align-items: center;
    gap: 0.3rem;
  }
  .crear-abrir-btn.activo {
    background: rgba(0, 200, 255, 0.3);
    border-color: rgba(0, 200, 255, 0.6);
  }
  /* Tache para cerrar el formulario de crear. */
  .crear-cerrar-btn {
    margin-left: auto;
    display: inline-flex;
    align-items: center;
    justify-content: center;
    width: 2rem;
    height: 2rem;
    flex-shrink: 0;
    background: none;
    border: none;
    border-radius: 8px;
    color: rgba(255, 255, 255, 0.75);
    cursor: pointer;
    transition: background 0.15s ease, color 0.15s ease;
  }
  .crear-cerrar-btn:hover {
    background: rgba(255, 255, 255, 0.15);
    color: #fff;
  }
  .crear-cerrar-btn .material-symbols-outlined {
    font-size: 20px;
  }
  /* Mensaje de error y texto de ayuda de los formularios de crear. */
  .crear-error {
    margin: 0.75rem 0 0;
    padding: 0.6rem 0.9rem;
    border-radius: 6px;
    background: rgba(200, 40, 40, 0.9);
    color: #fff;
    font-size: 0.85rem;
    font-weight: 500;
  }
  .crear-ayuda {
    font-size: 0.78rem;
    line-height: 1.4;
    color: rgba(255, 255, 255, 0.65);
  }

  /* Administración › Chatbot: ficha del chatbot del ambiente (base, modelo e historial). */
  /* El chatbot existente: sus datos y, a la derecha, el botón para editarlo (si no cabe, baja). */
  .chatbot-item {
    display: flex;
    flex-wrap: wrap;
    align-items: flex-start;
    gap: 0.75rem 1rem;
    padding: 0.9rem 1rem;
    background: rgba(255, 255, 255, 0.05);
    border: 1px solid rgba(255, 255, 255, 0.12);
    border-radius: 8px;
  }
  .chatbot-ficha {
    flex: 1 1 15rem;
    min-width: 0;
    display: grid;
    grid-template-columns: max-content minmax(0, 1fr);
    gap: 0.5rem 1.25rem;
    font-size: 0.9rem;
    color: rgba(255, 255, 255, 0.9);
  }
  /* Los botones que abren el formulario (Crear, Editar) se apagan mientras se guarda. */
  .crear-abrir-btn:disabled {
    opacity: 0.5;
    cursor: not-allowed;
  }
  .chatbot-ficha-etiqueta {
    color: rgba(255, 255, 255, 0.6);
  }
  .chatbot-ficha-valor {
    overflow-wrap: anywhere;
  }
  .chatbot-ficha-base {
    font-weight: 600;
  }
  .chatbot-aviso {
    display: flex;
    align-items: center;
    gap: 0.4rem;
    margin: 0.75rem 0 0;
    font-size: 0.85rem;
    color: #fbbf24;
  }
  .chatbot-aviso .material-symbols-outlined {
    font-size: 18px;
    flex-shrink: 0;
  }

  /* La pastilla de docs como botón: abre el modal con los documentos de la base. */
  .base-doc-count-btn {
    border: 1px solid transparent;
    font-family: inherit;
    cursor: pointer;
    transition: background 0.15s ease, border-color 0.15s ease, color 0.15s ease;
  }
  .base-doc-count-btn:hover {
    background: rgba(0, 200, 255, 0.18);
    border-color: rgba(0, 200, 255, 0.55);
    color: #fff;
  }

  /* Modal de documentos de una base: misma tarjeta que el de confirmación, más ancha.
     Es una columna que no pasa del alto de la pantalla: si no cabe, primero se encoge el
     listado (que tiene su propio scroll) y, si aun así no alcanza, se desplaza la tarjeta. */
  .modal-content.modal-docs {
    width: min(520px, 92vw);
    max-width: none;
    max-height: 92vh;
    display: flex;
    flex-direction: column;
    overflow-y: auto;
    scrollbar-width: thin;
    scrollbar-color: rgba(255, 255, 255, 0.35) transparent;
  }
  .modal-content.modal-docs > * {
    flex-shrink: 0;
  }
  /* Solo un listado largo se encoge (hasta dejar unos renglones); uno corto mide lo que mide. */
  .modal-content.modal-docs > .base-docs-list.larga {
    flex-shrink: 1;
    min-height: 5.5rem;
  }
  .modal-docs-titulo {
    display: flex;
    align-items: center;
    gap: 0.5rem;
  }
  .modal-docs-titulo-nombre {
    min-width: 0;
    overflow: hidden;
    text-overflow: ellipsis;
    white-space: nowrap;
  }
  .base-docs-list {
    display: flex;
    flex-direction: column;
    gap: 0.2rem;
    max-height: 50vh;
    overflow-y: auto;
    padding: 0.4rem;
    background: rgba(0, 0, 0, 0.2);
    border: 1px solid rgba(255, 255, 255, 0.12);
    border-radius: 10px;
    scrollbar-width: thin;
    scrollbar-color: rgba(255, 255, 255, 0.35) transparent;
  }
  .base-doc-item {
    display: flex;
    align-items: center;
    gap: 0.5rem;
    width: 100%;
    flex-shrink: 0;
    padding: 0.4rem 0.55rem;
    background: none;
    border: none;
    border-radius: 6px;
    font-family: inherit;
    font-size: 0.83rem;
    color: rgba(255, 255, 255, 0.88);
    text-align: left;
    cursor: pointer;
    transition: background 0.15s ease;
  }
  .base-doc-item:hover {
    background: rgba(255, 255, 255, 0.1);
  }
  .base-doc-item-nombre {
    flex: 1;
    min-width: 0;
    overflow: hidden;
    text-overflow: ellipsis;
    white-space: nowrap;
  }
  .base-doc-item-icon {
    font-size: 17px;
    flex-shrink: 0;
    color: rgba(255, 255, 255, 0.65);
  }
  /* Cada documento: el nombre lo abre y el bote lo borra. */
  .base-doc-row {
    display: flex;
    align-items: center;
    gap: 0.15rem;
    flex-shrink: 0;
  }
  .base-doc-row .base-doc-item {
    flex: 1;
    min-width: 0;
    width: auto;
  }
  .base-doc-borrar {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    width: 1.9rem;
    height: 1.9rem;
    flex-shrink: 0;
    background: none;
    border: none;
    border-radius: 6px;
    color: rgba(255, 255, 255, 0.65);
    cursor: pointer;
    transition: background 0.15s ease, color 0.15s ease;
  }
  .base-doc-borrar:hover:not(:disabled) {
    background: rgba(255, 80, 80, 0.28);
    color: #fecaca;
  }
  .base-doc-borrar:disabled {
    opacity: 0.35;
    cursor: not-allowed;
  }
  .base-doc-borrar .material-symbols-outlined {
    font-size: 18px;
  }

  /* Resultado del último borrado, dentro del modal. */
  .docs-mensaje {
    margin-top: 0.75rem;
    overflow-wrap: anywhere;
  }

  /* Botón para elegir PDFs: a todo lo ancho y punteado, como zona de carga. */
  .docs-agregar {
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 0.35rem;
    width: 100%;
    margin-top: 0.75rem;
    padding: 0.6rem 0.9rem;
    background: rgba(255, 255, 255, 0.06);
    border: 1px dashed rgba(255, 255, 255, 0.45);
    border-radius: 10px;
    font-family: inherit;
    font-size: 0.88rem;
    font-weight: 600;
    color: #fff;
    cursor: pointer;
    transition: background 0.15s ease, border-color 0.15s ease;
  }
  .docs-agregar:hover:not(:disabled) {
    background: rgba(0, 200, 255, 0.18);
    border-color: rgba(0, 200, 255, 0.7);
  }
  .docs-agregar:disabled {
    opacity: 0.5;
    cursor: not-allowed;
  }
  .docs-agregar .material-symbols-outlined {
    font-size: 18px;
  }
  .docs-ayuda {
    display: block;
    margin-top: 0.35rem;
    text-align: center;
  }

  /* Cola de PDFs por integrar, con el estado de cada uno. */
  .docs-cola {
    margin-top: 0.75rem;
  }
  .docs-cola ul {
    list-style: none;
    margin: 0;
    padding: 0;
    display: flex;
    flex-direction: column;
    gap: 0.3rem;
    max-height: 34vh;
    overflow-y: auto;
    scrollbar-width: thin;
    scrollbar-color: rgba(255, 255, 255, 0.35) transparent;
  }
  .docs-cola-item {
    display: grid;
    grid-template-columns: minmax(0, 1fr) auto auto;
    align-items: center;
    column-gap: 0.5rem;
    flex-shrink: 0;
    padding: 0.4rem 0.6rem;
    background: rgba(0, 0, 0, 0.2);
    border: 1px solid rgba(255, 255, 255, 0.12);
    border-radius: 8px;
    font-size: 0.83rem;
    color: rgba(255, 255, 255, 0.9);
  }
  .docs-cola-item[data-estado='error'] {
    border-color: rgba(252, 165, 165, 0.5);
  }
  .docs-cola-nombre {
    min-width: 0;
    overflow: hidden;
    text-overflow: ellipsis;
    white-space: nowrap;
  }
  .docs-cola-estado {
    display: inline-flex;
    align-items: center;
    gap: 0.25rem;
    font-size: 0.78rem;
    white-space: nowrap;
    color: rgba(255, 255, 255, 0.65);
  }
  .docs-cola-estado .material-symbols-outlined {
    font-size: 16px;
  }
  .docs-cola-item[data-estado='subiendo'] .docs-cola-estado { color: #7dd3fc; }
  .docs-cola-item[data-estado='ok'] .docs-cola-estado { color: #86efac; }
  .docs-cola-item[data-estado='duplicado'] .docs-cola-estado { color: #fcd34d; }
  .docs-cola-item[data-estado='error'] .docs-cola-estado { color: #fca5a5; }
  .docs-cola-detalle {
    grid-column: 1 / -1;
    margin-top: 0.2rem;
    font-size: 0.76rem;
    line-height: 1.35;
    color: #fecaca;
    overflow-wrap: anywhere;
  }
  .docs-cola-quitar {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    width: 1.5rem;
    height: 1.5rem;
    background: none;
    border: none;
    border-radius: 6px;
    color: rgba(255, 255, 255, 0.7);
    cursor: pointer;
    transition: background 0.15s ease, color 0.15s ease;
  }
  .docs-cola-quitar:hover {
    background: rgba(255, 255, 255, 0.15);
    color: #fff;
  }
  .docs-cola-quitar .material-symbols-outlined {
    font-size: 16px;
  }
  .docs-cola-nota {
    display: block;
    margin-top: 0.5rem;
    font-size: 0.78rem;
    line-height: 1.4;
    color: rgba(255, 255, 255, 0.72);
  }

  /* Botón de acción principal de un modal: el morado de los botones "Crear". */
  .modal-btn.confirm {
    background: linear-gradient(135deg, #7c3aed, #a855f7);
    color: #fff;
    border: 1px solid #7c3aed;
  }
  .modal-btn.confirm:hover:not(:disabled) {
    filter: brightness(1.12);
  }

  .contexto-row.base-default {
    border: 1px solid rgba(255, 215, 94, 0.5);
    box-shadow: 0 0 0 1px rgba(255, 215, 94, 0.15) inset;
  }

  .copy-toast {
    position: absolute;
    bottom: 100%;
    left: 50%;
    transform: translateX(-50%);
    margin-bottom: 4px;
    background: #0b1f4a;
    color: #ffd75e;
    font-size: 0.7rem;
    font-weight: 600;
    padding: 0.25rem 0.55rem;
    border-radius: 4px;
    white-space: nowrap;
    pointer-events: none;
    box-shadow: 0 2px 6px rgba(0, 0, 0, 0.3);
    animation: copy-toast-fly 1.5s ease-out forwards;
  }

  @keyframes copy-toast-fly {
    0%   { opacity: 0; transform: translate(-50%, 4px); }
    15%  { opacity: 1; transform: translate(-50%, 0); }
    70%  { opacity: 1; transform: translate(-50%, -12px); }
    100% { opacity: 0; transform: translate(-50%, -28px); }
  }
  .copy-url-btn .material-symbols-outlined {
    color: #fff !important;
  }
  .copy-url-btn:hover {
    background: #1a3470;
  }
  .copy-url-btn:active {
    transform: scale(0.94);
  }

  .lightbot-preview h4 {
    font-size: 0.8rem;
    color: rgba(255, 255, 255, 0.7);
    margin-bottom: 0;
    flex-shrink: 0;
    display: inline-flex;
    align-items: center;
    gap: 0.3rem;
  }

  .lightbot-url {
    display: inline-block;
    flex: 1;
    min-width: 0;
    background: #0b1f4a;
    border: 1px solid rgba(255, 255, 255, 0.15);
    border-radius: 6px;
    padding: 0.6rem 0.75rem;
    font-size: 0.78rem;
    font-weight: 600;
    color: #fff;
    word-break: break-all;
    font-family: 'Monaco', 'Courier New', monospace;
    line-height: 1.5;
    user-select: all;
  }

  /* ── Responsive ──────────────────────────────────── */
  @media (max-width: 480px) {
    .header { padding: 0.875rem 1rem; }
    .chat-body { padding: 1rem 0.75rem; }
    .bubble-wrap { max-width: 85%; }
    .header-logo { display: none; }
  }
</style>